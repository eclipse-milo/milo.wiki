<a id="client-recovery-and-limits"></a>

Keep recovery separate from deciding whether an application operation is safe to retry. Size each request for the current server, Session, and payload.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Recover connections, Sessions, and subscriptions

Recovery has distinct stages:

1. The transport reconnect loop reestablishes the transport and SecureChannel.
2. The client tries to reactivate its existing Session on the new channel.
3. If that fails, the client creates a Session and tries to transfer subscriptions.

A new TCP connection does not prove authentication, Session activation, or notification delivery has recovered.

Observe Session changes with `addSessionActivityListener(...)` (`onSessionActive` and `onSessionInactive`). They do not prove notification continuity. These settings control connection-loss detection:

- `setKeepAliveInterval(...)`, default 5,000 ms
- `setKeepAliveTimeout(...)`, default 5,000 ms
- `setKeepAliveFailuresAllowed(...)`, default 1

Retain desired subscriptions and observe their listeners. `onTransferFailed` and a `Bad_Timeout` from `onStatusChanged` reset the Subscription's server state. The application then recreates it, synchronizes desired items, and rebuilds triggering links that depend on server-assigned IDs. A notification-data-loss callback means Republish could not recover all missing data. Decide whether to reconcile from current values, backfill history, or mark an explicit gap.

Do not assume every in-flight request is replayed. A lost response does not mean the server skipped the operation. Retrying a write or method call needs an application-specific decision about side effects and duplicate execution. Serialize recovery with shutdown so a background reconnect handler cannot recreate subscriptions after the application decides to stop.

## Refresh an endpoint after certificate rotation

The URL-based discovery factory installs an `EndpointResolver`. A manually assembled configuration can supply one with `setEndpointResolver(...)`. After a qualifying SecureChannel establishment failure on a secured endpoint, the resolver rediscovers and reselects an endpoint. Plain TCP connection and Hello/Acknowledge failures do not trigger certificate rediscovery.

A refreshed endpoint must keep the selected URL, server application URI, transport, security policy and mode, and user-token policies. Only a newly advertised server certificate is expected to change. Keep the unmodified discovery list alongside the selected endpoint. Apply any host override inside the endpoint selection function, so every refresh selects the same overridden URL. See [address configuration](Client-Connecting#configure-addresses-and-timeouts).

Discovery is unauthenticated, so a refresh cannot downgrade the endpoint or grant trust to a new certificate.

A timeout and a cooldown bound resolution, and at most one resolution runs at a time. Custom resolvers must return promptly, support cancellation, and release their resources. Disconnect cancels an outstanding resolution and ignores late results.

Existing SecureChannels and Sessions keep their established certificate bindings. A new channel alone does not rewrite them. The application and its provisioning process own trust-list updates and certificate rollout.

## Timeouts and operation-limit overrides

Choose request deadlines, transport connect and handshake timeouts, and application wait budgets to fit each operation and its failure handling. An application deadline does not cancel server-side work. Record the stage and OPC UA status before retrying.

`client.getOperationLimits()` reads and caches limits per Session activation. `setOperationLimitOverrides(Map<OperationLimit, UInteger>)` lets configuration clamp an advertised limit or supply a missing one. The effective limit follows these rules:

- A zero override leaves the advertised value unchanged.
- A server value of zero means no advertised limit.
- With two nonzero values, the smaller wins.

SDK consumers that partition operations, such as type discovery and MonitoredItem batching, use these effective limits.

The bulk service methods on `OpcUaClient` do not partition arbitrary input lists. Applications must partition their own Read, Write, Call, and other batches and keep each operation's result. Overrides change local request sizing, not the server's capacity or advertised limits.

## Partition application reads

This helper caps each Read at the smaller of an application-selected size and a nonzero effective `MaxNodesPerRead`. It keeps bad per-node `DataValue` results in order instead of aborting a partially successful batch, so the caller must inspect each status. An empty input sends no Read for the requested nodes. The limits lookup before the loop can still read the server's OperationLimits on first use after Session activation or a cache reset, and can fail.

<!-- snippet: snippets/ClientSnippets.java#partition -->
```java
static List<DataValue> readInBatches(OpcUaClient client, List<NodeId> nodeIds, int maxBatchSize)
    throws UaException {
  if (maxBatchSize < 1) {
    throw new IllegalArgumentException("maxBatchSize must be positive");
  }

  // A server limit of 0 means the server advertises no limit.
  long serverLimit =
      client.getOperationLimits().maxNodesPerRead().map(UInteger::longValue).orElse(0L);

  int batchSize = maxBatchSize;
  if (serverLimit > 0 && serverLimit < batchSize) {
    batchSize = (int) serverLimit;
  }

  List<DataValue> values = new ArrayList<>();
  for (int start = 0; start < nodeIds.size(); start += batchSize) {
    int end = Math.min(start + batchSize, nodeIds.size());
    List<NodeId> batch = nodeIds.subList(start, end);
    values.addAll(client.readValues(0.0, TimestampsToReturn.Both, batch));
  }
  return values;
}
```

Against a server that advertises MaxNodesPerRead=1, a caller cap of 10 still produces one-node batches, while an unpartitioned three-node Read fails with `Bad_TooManyOperations`.

The helper rejects a nonpositive cap. A service failure throws and returns no partial list. A production importer that must keep completed batches should process each one durably before continuing.

Node-count limits do not cover every resource. Large arrays, structures, diagnostics, and event fields can exceed message size or memory budgets even in a one-node request. Bound bytes, outstanding futures, continuation points, and queued notifications separately. Shrinking a request after `Bad_TooManyOperations` or an encoding-size error can help.

## Stop deliberately

A failed initial `connect()` or `connectAsync()` still starts background recovery. Call `disconnect()` or `disconnectAsync()` even after that failure to stop retrying.

Delete subscriptions where reachable, then disconnect the client. Cancel application retry tasks and close custom resolver resources. Stop application-owned executors and stores only after their users have stopped.

Record partial failures and dropped data. Reconnection does not establish historical completeness or external device state.

## Examples and reference

- [Sample source: ClientSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ClientSnippets.java)

- [Client recovery and operation-limit contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/package-info.java)
- [EndpointResolver](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/EndpointResolver.java)
- [OperationLimits override semantics](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OperationLimits.java)
- [Configuration builder](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClientConfigBuilder.java)

## Related pages

[Client SDK](Client) · [Connecting](Client-Connecting) · [Subscriptions](Client-Subscriptions) · [Troubleshooting](Troubleshooting)
