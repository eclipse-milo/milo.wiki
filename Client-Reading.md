<a id="reading"></a>

Read values with their quality and timestamps. These examples require a connected `OpcUaClient` and a NodeId the server exposes to the Session user.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Read a value without discarding quality

`client.readValue(maxAge, timestamps, nodeId)` returns a `DataValue`. For a general attribute, build a `ReadValueId` and use `client.read(...)`. Use `NodeIds` for standard namespace-zero nodes. For application nodes, resolve the namespace URI with the connected client's namespace table instead of persisting another server's numeric namespace index.

This helper reads an Int32 Variable. It rejects Bad and Uncertain results before interpreting the payload, then explicitly rejects any other Java type. The caller supplies `nodeId`, and the helper neither connects nor disconnects the shared client.

<!-- snippet: snippets/ClientSnippets.java#read -->
```java
static int readInt32(OpcUaClient client, NodeId nodeId) throws UaException {
  DataValue value = client.readValue(0.0, TimestampsToReturn.Both, nodeId);
  if (!value.statusCode().isGood()) {
    throw new UaException(value.statusCode());
  }

  Object body = value.value().value();
  if (!(body instanceof Integer integer)) {
    throw new IllegalArgumentException("Expected an Int32, got " + body);
  }
  return integer;
}
```

Reading a missing node returns `Bad_NodeIdUnknown`, and the helper rejects a DateTime payload. If your application deliberately accepts some Uncertain qualities, implement that policy explicitly and preserve the original status.

## Interpret DataValue and Variant

`DataValue.value()` is a `Variant`, and the Variant's `value()` is its Java payload. The payload can be null. `Int32` arrives as `Integer`, `Double` as `Double`, `UInt32` as `UInteger`, and OPC UA DateTime as `DateTime`.

An array or structure is not automatically a scalar Java value. Check the server's DataType and ValueRank before casting. Structured values commonly arrive as `ExtensionObject`. See [Data types](Data-Types) for decoding with the appropriate context.

`statusCode()` belongs to one operation or sample. A successful Read service does not make every returned value Good. An invalid NodeId, denied read, unavailable source, or invalid attribute can appear in its own `DataValue` while other results succeed.

`sourceTime()` is the source's value timestamp, and `serverTime()` is the server's timestamp. Either may be absent or null-valued. Request `TimestampsToReturn.Both`, `Source`, `Server`, or `Neither` as needed. Source timestamps apply to the Value attribute, not arbitrary node metadata. If you substitute receipt time, record that change in meaning.

`maxAge` is in milliseconds. Zero requests a fresh read under the server's semantics. It does not guarantee a physical device acquisition for every call. Device caching, sampling, and unavailable sources remain server responsibilities.

## Read batches and use asynchronous calls

`readValues(maxAge, timestamps, nodeIds)` returns results in request order. Keep each result associated with its input NodeId, verify the result count, and inspect each status. A batch is not a transaction or a guarantee that all source values were sampled together.

`readValuesAsync(...)` returns a future with the same per-item results. `readAsync(...)` exposes the `ReadResponse` and its per-operation DataValues. Service faults and transport or session failures complete the future exceptionally. Ordinary Bad node results can arrive in a normally completed future. Attach error handling to the entire chain, including application decoding.

High-level methods set `ReturnDiagnostics=0`, so they do not request DiagnosticInfos. To request them, build a ReadRequest with a RequestHeader diagnostics mask and use `sendRequest(...)` or `sendRequestAsync(...)`. The server may still omit them.

The service methods send the requested list as supplied. Partition large reads using [Recovery and limits](Client-Recovery-and-Limits). `MaxNodesPerRead` is only one bound, and large arrays can hit message-size limits before node-count limits. Retrying a whole read batch is generally less consequential than retrying writes, but decide whether historical consistency or cost makes a retry inappropriate.

## Ownership and errors

Reads create no subscription and reserve no cursor. The caller still owns the client connection. Use a bounded wait in top-level workflows, and do not block callback threads. Keep status and timestamps with a reading when you hand it to storage or a UI. A cast exception signals a mismatch between the application and the model, not a network failure.

## Examples and reference

- [ReadExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReadExample.java): Read service values from the local ExampleServer.
- [ReadNodeExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReadNodeExample.java): Read typed model wrappers and cached attributes.

- [Sample source: ClientSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ClientSnippets.java)

- [Read service and value helpers](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java)
- [DataValue](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/types/builtin/DataValue.java)
- [Variant](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/types/builtin/Variant.java)

## Related pages

[Client SDK](Client) · [Client nodes](Client-Nodes) · [Data types](Data-Types) · [Recovery and limits](Client-Recovery-and-Limits)
