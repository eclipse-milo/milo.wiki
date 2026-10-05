<a id="client-historical-access"></a>

Read history only from a server that implements the requested historical mode and grants the Session user access. Ordinary Read and a live subscription do not provide stored history.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Choose a request mode

`client.historyRead(details, timestamps, releaseContinuationPoints, nodes)` sends HistoryRead. The details select the operation. `ReadRawModifiedDetails` requests raw or modified data; `ReadProcessedDetails` requests aggregates; `ReadAtTimeDetails` requests selected instants; event-history details request event fields. Availability is server-specific. Check historical capabilities, node metadata, access permissions, and actual operation results instead of assuming that generated request classes imply server support.

For raw data, choose a deliberate time interval, maximum values per node, and whether bounding values are required. The `isReadModified` flag changes both semantics and result decoding. A zero result limit does not guarantee that the server returns everything in one response; continuation points can still be required. Direction and boundary semantics matter for stitching adjacent intervals, so deduplicate by the server's documented identity/timestamp policy rather than blindly dropping equal values.

## Read pages and preserve sample quality

This helper requests unmodified raw data with Both timestamps, two values per node, and no bounding values. It stops at `maxPages`, releasing a remaining continuation point on early exit. `sendHistoryRead` builds and sends the one-node request for both page reads and the release. The caller supplies an already connected client, a history-enabled NodeId, and explicit start/end times.

```java
static List<DataValue> readRawHistory(
    OpcUaClient client, NodeId nodeId, DateTime start, DateTime end, int maxPages)
    throws UaException {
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

A Good per-node `HistoryReadResult` permits decoding a present `HistoryData` envelope; a null or body-less envelope is an empty page. `Good_NoData` can legitimately omit the body. A successful operation does not make every historical sample Good. The helper preserves each stored `DataValue`, including its status and timestamps. The local provider returns three known Int32 samples with fixed source timestamps, including one `Bad_SensorFailure` sample. The fixture checks pagination and preserves that bad sample rather than silently discarding it.

The standard history envelope decodes with the static encoding context. Custom structures inside its Variants may require dynamic type discovery and separate ExtensionObject decoding. Modified data uses `HistoryModifiedData`; event history uses the appropriate event-history result structure. Do not cast every successful history body to `HistoryData` regardless of the requested mode.

## Continuation ownership and cleanup

Keep the latest opaque continuation point for each node and resubmit it with the corresponding request. A point belongs to its Session and query. A server may reclaim an older point from your Session to make room for a new request; resuming it then returns `Bad_ContinuationPointInvalid`. Finish or release paused reads before starting more when possible. Do not persist it as a restart token, share it between clients, or confuse it with a Browse continuation point. Release abandoned history points by sending the HistoryRead request with `releaseContinuationPoints=true`, and inspect the release result. The example's `finally` makes release failure visible; applications retaining an earlier processing exception should attach cleanup failure as a suppressed exception rather than lose either diagnostic.

The fixture checks full page consumption, early release on an endpoint without a path, rejection from another Session, and rejection after release or reclamation. It also checks the global cursor bound and `Good_NoData` without a body. Its provider uses the namespace history hook with service-boundary release interception, not a vendor simulator or production historian. At this pinned Milo baseline, the default server service adapter does not pass the release flag into `AddressSpace.historyRead`; a conforming custom server provider that needs explicit release must handle it at the service boundary. See [Server historical access](Server-Historical-Access) for the implementation boundary and resource limits.

## Handle errors and retries

Inspect the service outcome, expected result count, and every node's status. `Bad_HistoryOperationUnsupported` means that node/provider does not implement the requested operation. `Good_NoData`, `Bad_UserAccessDenied`, `Bad_NoData`, and invalid continuation points require different responses. Do not treat an empty successful page as proof that no continuation exists. The example requests Both timestamps; a provider that stores only source timestamps can return `Bad_TimestampNotSupported`. Store diagnostics with the affected node and interval.

An invalid or reclaimed point generally requires restarting the affected interval; reconcile duplicates and gaps because data may have changed between queries. Do not retry permanent capability or permission errors indefinitely. Use bounded pages, memory, elapsed time, and concurrency. Asynchronous `historyReadAsync(...)` has the same service/per-node distinction and resource obligations.

Milo's default server address-space history hooks return `Bad_HistoryOperationUnsupported`. The client API therefore does not establish that a Milo server has a historian. Vendor-specific endpoints, supported aggregates, event-history behavior, and retention policies need separate interoperability testing.

## Examples and reference

- [ProsysHistoryReadExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/prosys/ProsysHistoryReadExample.java): Targets an external Prosys Simulation Server. Its exact run body is tested against a local Milo provider, not a vendor server; endpoint setup and vendor interoperability remain external requirements.

- [Runnable fixture: WikiClientHistoryTest](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiClientHistoryTest.java)

- [HistoryRead APIs and request encoding](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java)
- [HistoryReadDetails and concrete modes](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/types/structured/HistoryReadDetails.java)
- [Server default history boundary](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/servicesets/impl/DefaultAttributeServiceSet.java)
- [Default AddressSpace history results](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/AddressSpace.java)

## Related pages

[Client SDK](Client) · [Server historical access](Server-Historical-Access) · [Data types](Data-Types) · [Recovery and limits](Client-Recovery-and-Limits)
