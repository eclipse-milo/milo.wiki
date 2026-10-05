<a id="client-historical-access"></a>

Read history only from a server that implements the requested historical mode and grants the Session user access. Ordinary Read and a live subscription do not provide stored history.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Choose a request mode

`client.historyRead(details, timestamps, releaseContinuationPoints, nodes)` sends HistoryRead. The details object selects the operation:

- `ReadRawModifiedDetails` requests raw or modified data.
- `ReadProcessedDetails` requests aggregates.
- `ReadAtTimeDetails` requests values at selected instants.
- Event-history details request event fields.

Support is server-specific, and a generated request class does not imply it. Check the server's historical capabilities, node metadata, access permissions, and actual operation results.

For raw data, choose the time interval, maximum values per node, and whether you need bounding values. The `isReadModified` flag changes both the request semantics and the result decoding. A zero result limit does not guarantee that everything arrives in one response, so continuation points can still occur. Direction and boundary semantics matter when stitching adjacent intervals. Deduplicate using the server's documented identity or timestamp policy instead of blindly dropping equal values.

## Read pages and preserve sample quality

This helper requests unmodified raw data with Both timestamps, two values per node, and no bounding values. It rejects a nonpositive `maxPages`, stops after that many pages, and releases any remaining continuation point when it exits early. `sendHistoryRead` builds and sends the one-node request for both page reads and the release. The caller supplies a connected client, a history-enabled NodeId, and explicit start and end times.

```java
static List<DataValue> readRawHistory(
    OpcUaClient client, NodeId nodeId, DateTime start, DateTime end, int maxPages)
    throws UaException {
  if (maxPages < 1) {
    throw new IllegalArgumentException("maxPages must be positive");
  }

  var details = new ReadRawModifiedDetails(false, start, end, uint(2), false);
  List<DataValue> values = new ArrayList<>();
  ByteString continuationPoint = ByteString.NULL_VALUE;

  try {
    for (int page = 0; page < maxPages; page++) {
      HistoryReadResult result =
          sendHistoryRead(client, details, nodeId, continuationPoint, false);
      continuationPoint = result.getContinuationPoint();

      if (!result.getStatusCode().isGood()) {
        throw new UaException(result.getStatusCode());
      }

      // A Good_NoData result can omit the HistoryData body.
      ExtensionObject historyData = result.getHistoryData();
      if (historyData != null && !historyData.isNull()) {
        var data = (HistoryData) historyData.decode(client.getStaticEncodingContext());
        if (data.getDataValues() != null) {
          values.addAll(Arrays.asList(data.getDataValues()));
        }
      }

      if (continuationPoint == null || continuationPoint.isNullOrEmpty()) {
        break;
      }
    }
    return values;
  } finally {
    // Release the continuation point if the loop stopped before the last page.
    if (continuationPoint != null && !continuationPoint.isNullOrEmpty()) {
      HistoryReadResult released =
          sendHistoryRead(client, details, nodeId, continuationPoint, true);
      if (!released.getStatusCode().isGood()) {
        throw new UaException(released.getStatusCode());
      }
    }
  }
}

static HistoryReadResult sendHistoryRead(
    OpcUaClient client,
    ReadRawModifiedDetails details,
    NodeId nodeId,
    ByteString continuationPoint,
    boolean releaseContinuationPoints)
    throws UaException {
  var nodeToRead =
      new HistoryReadValueId(nodeId, null, QualifiedName.NULL_VALUE, continuationPoint);

  HistoryReadResponse response =
      client.historyRead(
          details, TimestampsToReturn.Both, releaseContinuationPoints, List.of(nodeToRead));

  return requireNonNull(response.getResults())[0];
}
```

When a node's `HistoryReadResult` is Good, decode its `HistoryData` envelope if one is present. Treat a null or body-less envelope as an empty page. A `Good_NoData` result can legitimately omit the body.

A successful operation does not make every historical sample Good. The helper keeps each stored `DataValue` with its status and timestamps. In the local fixture, one of the three returned Int32 samples is `Bad_SensorFailure`, and the helper keeps it.

The static encoding context decodes the standard history envelope. Custom structures inside its Variants can require dynamic type discovery and separate ExtensionObject decoding. The body type depends on the requested mode. Modified data uses `HistoryModifiedData`, and event history uses the matching event-history result structure. Do not cast every successful body to `HistoryData`.

## Continuation ownership and cleanup

Keep the latest opaque continuation point for each node and resubmit it with the matching request. A continuation point belongs to its Session and query. Do not persist it as a restart token, share it between clients, or confuse it with a Browse continuation point.

A server can reclaim an older point from your Session to make room for a new request. Resuming a reclaimed point returns `Bad_ContinuationPointInvalid`. When possible, finish or release paused reads before starting more.

To release an abandoned point, send the HistoryRead request with `releaseContinuationPoints=true` and inspect the release result. The example's `finally` block makes a release failure visible. If your application already holds an earlier processing exception, add the cleanup failure as a suppressed exception so neither diagnostic is lost.

At this baseline, the default server service adapter does not pass the release flag into `AddressSpace.historyRead`. A conforming custom server provider that needs explicit release must handle it at the service boundary. The fixture's provider does this. See [Server historical access](Server-Historical-Access) for the implementation boundary and resource limits.

## Handle errors and retries

Inspect the service result, expected result count, and every node's status. `Bad_HistoryOperationUnsupported` means the node or its provider does not implement the requested operation. `Good_NoData`, `Bad_UserAccessDenied`, `Bad_NoData`, and invalid continuation points each need a different response. An empty successful page does not prove that no continuation point exists. The example requests Both timestamps, so a provider that stores only source timestamps can return `Bad_TimestampNotSupported`. Store diagnostics with the affected node and interval.

An invalid or reclaimed point usually means restarting the affected interval. Data may have changed between queries, so reconcile duplicates and gaps. Do not retry permanent capability or permission errors indefinitely. Use bounded pages, memory, elapsed time, and concurrency. `historyReadAsync(...)` has the same split between service and per-node results, and the same resource obligations.

Milo's default server address-space history hooks return `Bad_HistoryOperationUnsupported`. The client API alone does not mean a Milo server has a historian. Vendor-specific endpoints, supported aggregates, event-history behavior, and retention policies need separate interoperability testing.

## Examples and reference

- [ProsysHistoryReadExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/prosys/ProsysHistoryReadExample.java): Targets an external Prosys Simulation Server. Its run body is tested against a local Milo provider, not a vendor server. Endpoint setup and vendor interoperability remain external requirements.

- [Runnable fixture: WikiClientHistoryTest](https://github.com/eclipse-milo/milo/blob/d6b1cede65cbd8adfdbd570a372cc7a77e17c0c3/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiClientHistoryTest.java)

- [HistoryRead APIs and request encoding](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java)
- [HistoryReadDetails and concrete modes](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/types/structured/HistoryReadDetails.java)
- [Server default history boundary](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/servicesets/impl/DefaultAttributeServiceSet.java)
- [Default AddressSpace history results](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/AddressSpace.java)

## Related pages

[Client SDK](Client) · [Server historical access](Server-Historical-Access) · [Data types](Data-Types) · [Recovery and limits](Client-Recovery-and-Limits)
