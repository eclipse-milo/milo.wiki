<a id="client-recovery-and-limits"></a>

Keep recovery separate from deciding whether an application operation is safe to retry. Size each request for the current server, Session, and payload.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Recover connections, Sessions, and subscriptions

The transport reconnect loop reestablishes transport and SecureChannel connectivity. The client attempts to reactivate its existing Session on the new channel; if that is not possible it creates a Session and attempts subscription transfer. These are distinct stages. A new TCP connection does not prove authentication, Session activation, or notification delivery has recovered.

Observe Session changes with `addSessionActivityListener(...)` and `onSessionActive`/`onSessionInactive`; these do not prove notification continuity. `setKeepAliveInterval(...)`, `setKeepAliveTimeout(...)`, and `setKeepAliveFailuresAllowed(...)` control loss detection (defaults 5,000 ms, 5,000 ms, and 1). Retain desired subscriptions and observe their listeners. `onTransferFailed` and a `Bad_Timeout` from `onStatusChanged` reset the Subscription's server state; the application recreates it and synchronizes desired items. Rebuild triggering links that depend on server-assigned IDs. A notification-data-loss callback means Republish could not recover all missing data. Decide whether to reconcile from current values, backfill history, or mark an explicit gap.

Do not assume every in-flight request is replayed, or that a lost response means the server did not execute an operation. Retries of writes and methods require an application-specific decision about side effects and duplicate execution. Serialize recovery work with application shutdown; a background reconnect handler must not recreate subscriptions after the application decided to stop.

## Refresh an endpoint after certificate rotation

The URL/discovery factory installs an `EndpointResolver`; manually assembled client configuration can supply one with `setEndpointResolver(...)`. A resolver rediscovers and reselects an endpoint after a qualifying SecureChannel establishment failure on a secured endpoint. Plain TCP connection and Hello/Acknowledge failures do not trigger certificate rediscovery.

A refreshed endpoint must preserve selected URL, server application URI, transport, policy, mode, and user-token policies. Keep the original unmodified discovery list alongside the selected endpoint. Apply any host override inside the endpoint selection function so every refresh selects the same overridden URL; see [address configuration](Client-Connecting#configure-addresses-and-timeouts). Only a newly advertised server certificate is expected to change. Discovery is unauthenticated, so a refresh cannot downgrade the endpoint or grant trust to a new certificate.

Resolution is bounded by timeout and cooldown, with at most one in flight. Custom resolvers must return promptly, support cancellation, and release their resources. Disconnect cancels outstanding resolution and ignores late results. Existing SecureChannels and Sessions retain their established certificate bindings; a new channel alone does not rewrite them. Trust-list updates and certificate rollout are application/provisioning responsibilities.

## Timeouts and operation-limit overrides

Configure request deadlines, transport connect/handshake timeouts, and application wait budgets according to the operation and failure response you need. An application deadline is not server-side cancellation. Record the stage and OPC UA status before retrying.

`client.getOperationLimits()` reads and caches limits per Session activation. `setOperationLimitOverrides(Map<OperationLimit, UInteger>)` lets configuration clamp an advertised limit or supply a missing one. A zero override leaves the advertised value unchanged. With two nonzero values, the smaller wins; a server value of zero means no advertised limit. SDK consumers that partition operations, such as type discovery and MonitoredItem batching, use these effective limits.

The bulk service methods on `OpcUaClient` do not partition arbitrary input lists. Applications must partition their own Read, Write, Call, and other batches and preserve per-operation results. Overrides change local request sizing, not the server's capacity or advertised limits.

## Partition application reads

This helper bounds a Read by both an application-selected cap and a nonzero effective `MaxNodesPerRead`. It retains bad per-node `DataValue` results in order rather than aborting a partially successful batch. Its caller must inspect their status. An empty input sends no Read for the requested nodes. The preceding limits lookup can still read the server's OperationLimits on first use after Session activation or a cache reset, and that lookup can fail.

```java
static List<DataValue> readInBatches(
    OpcUaClient client, List<NodeId> nodeIds, int applicationBatchSize) throws UaException {
  if (applicationBatchSize < 1) throw new IllegalArgumentException("Batch size must be positive");
  long limit = client.getOperationLimits().maxNodesPerRead().map(UInteger::longValue).orElse(0L);
  int size = limit > 0 ? (int) Math.min(limit, applicationBatchSize) : applicationBatchSize;
  List<DataValue> values = new ArrayList<>();
  for (int start = 0; start < nodeIds.size(); ) {
    int end = start + Math.min(size, nodeIds.size() - start);
    List<DataValue> batch =
        client.readValues(0.0, TimestampsToReturn.Both, nodeIds.subList(start, end));
    if (batch.size() != end - start) throw new IllegalStateException("Missing read results");
    values.addAll(batch);
    start = end;
  }
  return values;
}
```

The local fixtures use one-node batches and verify the original order across a Good value, an unknown node, and a DateTime value. A server advertising MaxNodesPerRead=1 constrains a caller cap of 10; an unpartitioned three-node Read fails with `Bad_TooManyOperations`. The helper rejects a nonpositive application cap. A service failure throws and does not return a partial list; a production importer that must retain already completed batches should process each completed batch durably before continuing.

Node-count limits do not cover every resource. Large arrays, structures, diagnostics, and event fields can exceed message size or memory budgets even in a one-node request. Bound bytes, outstanding futures, continuation points, and queued notifications separately. Reducing a request after `Bad_TooManyOperations` or encoding-size errors can help, but retries of writes/methods must still account for unknown execution outcomes.

## Stop deliberately

A failed initial `connect()` or `connectAsync()` still starts background recovery. Call `disconnect()` or `disconnectAsync()` even after that failure to stop retrying. Delete subscriptions where reachable, then disconnect the client. Cancel application retry tasks, close custom resolver resources, and stop application-owned executors and stores after their users have stopped. Keep evidence of partial failures and dropped data; reconnection does not establish historical completeness or external device state.

## Examples and reference

- [Runnable fixture: WikiClientGuideTest](https://github.com/eclipse-milo/milo/blob/b18c5cf44fa07a691fce724f23948ff6bf3e13ad/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiClientGuideTest.java)

- [Client recovery and operation-limit contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/package-info.java)
- [EndpointResolver](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/EndpointResolver.java)
- [OperationLimits override semantics](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OperationLimits.java)
- [Configuration builder](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClientConfigBuilder.java)

## Related pages

[Client SDK](Client) · [Connecting](Client-Connecting) · [Subscriptions](Client-Subscriptions) · [Troubleshooting](Troubleshooting)
