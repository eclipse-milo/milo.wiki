<a id="subscriptions"></a>

Use `OpcUaSubscription` and `OpcUaMonitoredItem` for data-change and event delivery. Start with a connected client and a node the Session user may monitor.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Create a subscription and receive data

A Subscription controls publishing cadence, keep-alives, lifetime, priority, and notification limits. A MonitoredItem controls sampling, queueing, filtering, and monitoring mode for one attribute. Sampling produces observations. Publishing delivers queued notifications. The server can revise requested intervals and queue sizes.

This example installs its listener before synchronizing the item, waits a bounded time for one notification, checks its status, and deletes the Subscription in `finally`. It returns only the first notification, normally the initial value, which a server sends without waiting for a change.

<!-- snippet: snippets/ClientSnippets.java#data_subscription -->
```java
static DataValue firstNotification(OpcUaClient client, NodeId nodeId) throws Exception {
  var subscription = new OpcUaSubscription(client);
  subscription.setPublishingInterval(100.0);
  var firstValue = new CompletableFuture<DataValue>();
  var item = OpcUaMonitoredItem.newDataItem(nodeId);
  item.setSamplingInterval(100.0);
  item.setDataValueListener((ignored, value) -> firstValue.complete(value));
  subscription.addMonitoredItem(item);
  try {
    subscription.create();
    subscription.synchronizeMonitoredItems();
    DataValue value = firstValue.get(10, TimeUnit.SECONDS);
    if (!value.statusCode().isGood()) {
      throw new UaException(value.statusCode());
    }
    return value;
  } finally {
    subscription.delete();
  }
}
```

`create()` allocates the server Subscription. Its async form returns a `CompletionStage`. Use asynchronous continuations when a blocking lifecycle call would stall a callback. After a successful create, inspect the Subscription's `getRevisedPublishingInterval()` and revised lifetime and keep-alive counts, and the item's `getRevisedSamplingInterval()` and `getRevisedQueueSize()`. Requesting 100 ms does not guarantee a 100 ms physical device acquisition or delivery deadline.

## Maintain desired MonitoredItems

`addMonitoredItem` and `removeMonitoredItem` change the desired local set. Changes to sampling interval, queue size, discard-oldest behavior, or filter are also local until synchronized. Call `synchronizeMonitoredItems()` to delete removed items, modify changed items, and create new items. The operation can partially succeed.

On `MonitoredItemSynchronizationException`, inspect its create, modify, and delete result lists. Each result identifies the item and separates the service result from the operation result. Keep successfully created items instead of recreating the whole set.

A successful create does not guarantee Good data later, because the node can become unreadable or its source can fail. Inspect every delivered `DataValue.statusCode()`.

After changing Subscription parameters, call `modify()`. `setPublishingMode(...)` enables or disables publishing. `setMonitoringMode(...)` changes item monitoring modes and returns per-item results to inspect. Disabling publishing and disabling sampling are different operations.

## Receive events with a filter

An event item monitors a node's EventNotifier attribute with an `EventFilter`. The node is usually the Server Object or an application notifier. The filter's select clauses define the returned fields in order. Its where clause can restrict matching events. The node must route the relevant event sources and permit the user to receive them.

This example selects `EventId` followed by `Message` and returns the first event's fields.

<!-- snippet: snippets/ClientSnippets.java#event_subscription -->
```java
static Variant[] firstEvent(OpcUaClient client, NodeId notifierId) throws Exception {
  var subscription = new OpcUaSubscription(client);
  subscription.setPublishingInterval(100.0);
  EventFilter filter =
      new EventFilterBuilder()
          .select(NodeIds.BaseEventType, new QualifiedName(0, "EventId"))
          .select(NodeIds.BaseEventType, new QualifiedName(0, "Message"))
          .build();
  var item = OpcUaMonitoredItem.newEventItem(notifierId, filter);
  var firstFields = new CompletableFuture<Variant[]>();
  item.setEventValueListener((ignored, fields) -> firstFields.complete(fields));
  subscription.addMonitoredItem(item);
  try {
    subscription.create();
    subscription.synchronizeMonitoredItems();
    return firstFields.get(10, TimeUnit.SECONDS);
  } finally {
    subscription.delete();
  }
}
```

`Variant[]` positions match select-clause positions, not Java property names. A field can be null or unavailable for an event type, so validate each before casting. When a server rejects a clause, inspect the event-filter create or modify diagnostics. EventId identifies an event but does not guarantee durable replay. Condition handling also needs the model-specific acknowledgement and refresh protocol. See [Alarms and Conditions](Server-Alarms-and-Conditions).

## Delivery, recovery, and triggering

Use item listeners for individual streams. Use a Subscription listener for batched data changes, events, and lifecycle notifications. Its item and value lists are paired by index. Keep listeners short, because blocked delivery can delay later notifications and the Publish pipeline. Hand expensive work to bounded application queues with defined overflow behavior.

Monitor `onStatusChanged`, `onNotificationDataLost`, `onWatchdogTimerElapsed`, and `onTransferFailed`. Session recovery tries to preserve or transfer subscriptions. A failed transfer resets the Subscription's local server state. A `Bad_Timeout` StatusChangeNotification means the server deleted the Subscription, and Milo unregisters and resets it. In either case, the application must recreate the Subscription and synchronize its retained desired items.

Schedule that recovery outside delivery callbacks, and serialize it with shutdown and configuration changes. Republish can recover only messages the server still retains, so it cannot guarantee lossless history.

For triggering, create a reporting item and one or more sampling-only items in the same Subscription and synchronize them. Then call `client.setTriggering` with their server IDs and inspect the add and remove results. When the triggering item reports, linked items report their queued samples, but not as an atomic device snapshot. Reestablish the links when recreation changes the server IDs.

## Delete and release resources

Removing an item locally does not delete its server MonitoredItem until the next synchronization.

`delete()` blocks and must not run on a transport executor thread. A Good response or `Bad_SubscriptionIdInvalid` resets the tracked local state. A timeout or connection failure throws and leaves the local registration intact. Retry after reconnect, or call `reset()` and let the remote lifetime expire. `reset()` only discards local knowledge and does not replace remote deletion. A normal client disconnect closes the Session with `deleteSubscriptions=true`.

Delete subscriptions before disconnecting when possible, and stop application consumers and executors you own. If the server is unavailable, record the cleanup failure and reconcile on recovery. Local shutdown does not mean immediate remote deletion.

## Examples and reference

- [SubscriptionDataExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/SubscriptionDataExample.java): Receive data changes and inspect subscription delivery.
- [SubscriptionEventExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/SubscriptionEventExample.java): Select and receive event fields.

- [Sample source: ClientSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ClientSnippets.java)

- [OpcUaSubscription lifecycle and listeners](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/subscriptions/OpcUaSubscription.java)
- [OpcUaMonitoredItem configuration and state](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/subscriptions/OpcUaMonitoredItem.java)
- [EventFilterBuilder](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/subscriptions/EventFilterBuilder.java)
- [Triggering service example](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/TriggeringExample.java)

## Related pages

[Client SDK](Client) · [Recovery and limits](Client-Recovery-and-Limits) · [Server sampling](Server-Sampling) · [Server events](Server-Events)
