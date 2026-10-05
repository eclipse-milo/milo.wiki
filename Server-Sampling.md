<a id="server-sampling"></a>

Collect monitored values at supported intervals and deliver them with current read permissions.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Sampling and publishing

A sampling interval controls when the server obtains a MonitoredItem's value. A subscription's publishing interval controls when queued notifications are sent. Queue size, monitoring mode, deadband, and data-change filters also affect what the client sees. A short requested interval is not a promise about device latency or end-to-end delivery. Clients must use the revised intervals and operation results.

Every `ManagedAddressSpace` owns a `SamplingManager`. `ManagedNamespaceWithLifecycle`, `ManagedAddressSpaceWithLifecycle`, and `ManagedAddressSpaceFragmentWithLifecycle` start the manager after their own startup tasks and stop it first at shutdown. A subclass of plain `ManagedNamespace` or `ManagedAddressSpace` must call `getSamplingManager().startup()` and `shutdown()` itself. Otherwise its MonitoredItems can be created with Good status and never sampled.

Leave the inherited data-item callbacks in place for ordinary Variables. The default `AddressSpaceSamplingGroup` reads through the address space and filters, groups work by Session, splits reads at `MaxNodesPerRead`, and honors requested timestamps.

## Configure one manager

Override `samplingManagerConfig()` in a managed namespace. Import `SamplingManagerConfig` and `ReadAccessPolicy` from `org.eclipse.milo.opcua.sdk.server.sampling`. This example sets a 100 ms floor and cached authorization, which requires application invalidation as described below.

```java
@Override
protected SamplingManagerConfig samplingManagerConfig() {
  return SamplingManagerConfig.defaults()
      .withMinimumIntervalMillis(100)
      .withReadAccessPolicy(ReadAccessPolicy.cached());
}
```

The manager rounds a requested interval up to a whole millisecond, raises it to the minimum, and then rounds it up to the next bucket. The default bucket size is 25 ms, and a bucket size of zero disables bucketing. With this configuration, the fixture's 50 ms request is revised to 100 ms. With unmodified defaults the minimum is 1 ms, but bucketing normally makes the fastest periodic group 25 ms.

The client must be told the revised interval. Do not create a second manager beside the inherited one. A Variable's `MinimumSamplingInterval` and the server limits apply before the namespace revision hook. With the Variable default of -1, a zero request can be revised to the publishing interval first. Set a Variable's minimum deliberately when testing fastest-rate behavior.

New items get a debounced initial sample. The default delay is 100 ms, and the maximum collection window is 500 ms. These values bound batching, not total first-value latency. Slow I/O or a busy worker can delay delivery. An overrun warning is a diagnostic, not cancellation or a deadline guarantee.

## Custom groups and device batching

When one device request can supply many items, override `samplingGroupFactory()` to return a factory that creates your `SamplingGroup` subclass. `onItemsChanged(List<DataItem>)` receives full membership and is where to rebuild a register plan. `sample(List<DataItem>)` receives the permitted items for this turn, which may be only newly added items. Permission changes do not call `onItemsChanged()`.

This minimal group calls a synchronous `readBatch` adapter once per turn with the distinct NodeIds. The adapter supplies scalar Values and must complete within a bounded time. It must return a non-null map with no null values and preserve source quality and timestamps.

A missing entry becomes `Bad_NoData`. An adapter failure produces `Bad_CommunicationError` for each item. In a production driver, choose a status that describes the device condition. The larger `DeviceSamplingGroup` example uses `Bad_CommunicationError` for a missing register value.

The inherited manager sends the group data items for every monitored attribute. This fragment does not check the attribute, so it wrongly answers a non-Value item, such as DisplayName, with the device value for that NodeId. Where clients can monitor other attributes, partition the items inside `sample()` as [DeviceSamplingGroup does](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/sampling/DeviceSamplingGroup.java#L90-L98). Deliver device results only to Value items, and read the other attributes through the address space for each Session.

```java
static final class BatchGroup extends SamplingGroup {
  private final Function<List<NodeId>, Map<NodeId, DataValue>> readBatch;

  BatchGroup(
      OpcUaServer server,
      long intervalMillis,
      Function<List<NodeId>, Map<NodeId, DataValue>> readBatch) {
    super(server, intervalMillis);
    this.readBatch = readBatch;
    setRequestCount(1);
  }

  @Override
  protected @Nullable CompletionStage<@Nullable Void> sample(List<DataItem> items) {
    List<NodeId> nodeIds =
        items.stream().map(item -> item.getReadValueId().getNodeId()).distinct().toList();

    Map<NodeId, DataValue> values;
    try {
      values = readBatch.apply(nodeIds);
    } catch (RuntimeException e) {
      for (DataItem item : items) {
        deliver(item, new DataValue(StatusCodes.Bad_CommunicationError));
      }
      return null;
    }

    for (DataItem item : items) {
      NodeId nodeId = item.getReadValueId().getNodeId();
      DataValue value = values.getOrDefault(nodeId, new DataValue(StatusCodes.Bad_NoData));
      deliver(item, value);
    }
    return null;
  }
}
```

In the owning namespace, install the group through the factory. `readBatch` is the application-owned adapter used above.

```java
@Override
protected SamplingGroupFactory samplingGroupFactory() {
  return (server, intervalMillis) -> new BatchGroup(server, intervalMillis, readBatch);
}
```

The group and factory need these imports:

- `SamplingGroup` and `SamplingGroupFactory` from `org.eclipse.milo.opcua.sdk.server.sampling`
- `OpcUaServer` from `org.eclipse.milo.opcua.sdk.server`
- `DataItem` from `org.eclipse.milo.opcua.sdk.server.items`
- `StatusCodes` from `org.eclipse.milo.opcua.stack.core`
- `NodeId` and `DataValue` from `org.eclipse.milo.opcua.stack.core.types.builtin`
- `java.util.List`, `java.util.Map`, `java.util.function.Function`, and `java.util.concurrent.CompletionStage`
- `org.jspecify.annotations.Nullable`

In the local fixture, three monitored Values share one group, and one adapter call reads all three NodeIds. Deleting the subscription removes the group.

The `DeviceSamplingGroup` source example is a larger implementation backed by an in-memory example device. A real driver must map NodeIds and attributes to device addresses, bound its requests, and return a `CompletionStage` that completes only after delivery or failure for the turn. Call `deliver(item, value)` to apply timestamp selection and deliver to the item. For non-Value items, the source example groups reads by Session and calls `AddressSpace.read(...)` with that Session's `ReadContext`.

The group serializes `sample()` and `onItemsChanged()`, but the item-added and item-removed hooks can overlap a sample. Several groups can access the same device at once, so the driver owns device-level serialization. A stage that never completes stalls its group. Exceptions are logged and later cycles can continue, but an exception alone does not publish bad quality. Deliver a bad `DataValue` explicitly for a communication failure. The driver owns timeouts and cancellation, including at shutdown.

Direct device sampling bypasses a Variable's Value filter. Apply equivalent per-Session value transformations, or use the default group where those transformations matter.

This fragment and `DeviceSamplingGroup` also ignore each Value item's IndexRange. The default group applies the range through the full `ReadValueId`. A driver serving these requests must apply it with `NumericRange.parse(...)` and `NumericRange.readFromValueAtRange(...)` from `org.eclipse.milo.opcua.sdk.core`, and deliver the resulting status on failure. For a `Matrix`, apply the range to `matrix.nestedArrayValue()` and wrap a multidimensional result in a new `Matrix`, as `AttributeReader` does. Without this, an IndexRange such as `"0"` on a Double can wrongly return the whole value as Good instead of `Bad_IndexRangeNoData`.

When IndexRange is absent, Milo's default read path still applies a requested DataEncoding to structure values, although [OPC 10000-4 §7.28](https://reference.opcfoundation.org/specs/OPC-10000-4/7.28) says servers ignore this unused parameter. This fragment and `DeviceSamplingGroup` do not reproduce that behavior. Use the address-space read path when clients rely on it.

## Authorization and external producers

The default `ReadAccessPolicy.perCycle()` refreshes each Session's access before collection. The cached policy stores grants and denials with no expiry and needs `invalidateReadAccess(...)` whenever application permissions change. A direct Read reflects a permission change at once, but a MonitoredItem keeps its cached grant or denial until invalidation and the next refresh. Invalidation does not wake the sampler or replace its stored answer immediately. Missing answers, exceptions, and `AccessResult.NODE_UNKNOWN` keep the prior decision. See [Access control](Server-Access-Control) for queue and revocation semantics.

A push-based source can own items outside the framework. Override the inherited callbacks so each item has exactly one producer. Override `reviseSamplingInterval(ReadValueId, double)` when the source's supported intervals differ from the manager's. A zero interval can describe report-by-exception delivery, but the periodic `SamplingManager` does not implement that mode. Configure Variable and server minimum rates consistently.

When an item moves from push to periodic delivery, add it with `onDataItemsCreated()`. Modifying an item the manager never owned does not add it. When an item moves the other way, remove it with `onDataItemsDeleted()`.

An external producer must refresh stored permissions even when no device value changes. Track item creation, deletion, monitoring-mode changes, transfers, and application invalidations. SDK data-item and access-invalidation listeners are synchronous, so keep them short. Session listeners are asynchronous.

To refresh an item, snapshot its current Session and `getAccessEpoch()`, get a decision through the controller or the managed cache, then call `setReadAccessResult(result, session, accessEpoch)`. Serialize or version application refresh tasks so an old task cannot overwrite a newer application decision. Refresh before re-enabled items resume delivery. Do not run a competing refresher beside framework sampling for the same items.

## Migration and cleanup

`SubscriptionModel` is a deprecated adapter over `SamplingManager` with an unbucketed legacy configuration. In an ordinary managed namespace, remove its field, lifecycle registration, and four forwarding callbacks. The inherited manager takes over. Keep unrelated callback work and call `super` where needed. After migration, requests may be revised to bucket boundaries. A direct `AddressSpace` must own a manager explicitly, forward callbacks to it, start and stop it, and report the same interval revision the manager uses.

A sampling manager's lifecycle is one-shot. Before releasing a device, stop new work, stop the manager through its owner, and cancel or settle driver requests. The framework cannot cancel an arbitrary external transport.

If samples arrive twice, look for an inherited producer running alongside a legacy or custom one. If samples stop, check these causes before changing thread counts:

- a manager that was never started
- stages that never complete
- monitoring mode set to Disabled
- denied access
- blocked filters

## Examples and reference

- [Device batching fixture](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/server/WikiServerBatchingTest.java)

- [Runnable fixture: WikiServerGuidesTest](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/server/WikiServerGuidesTest.java)

- [Sampling framework source guide](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/docs/features/sampling.md)
- [Device namespace](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/sampling/DeviceNamespace.java)
- [Device group](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/sampling/DeviceSamplingGroup.java)
- [Sampling lifecycle and contracts](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/sampling/package-info.java)

## Related pages

[Server SDK](Server) · [Data access](Server-Data-Access) · [Access control](Server-Access-Control)
