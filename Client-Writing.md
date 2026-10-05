<a id="writing"></a>

Write a value only after checking its model and the user's permission. You need a connected client, a writable Variable, and the correct value representation.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Match the server's model

When discovering a writable node, read its DataType, ValueRank, ArrayDimensions, AccessLevel, and UserAccessLevel. Access metadata is useful guidance, but the Write result is authoritative. Permissions may change between discovery and writing.

An Int32 expects an `Integer`, not a `Long` or a numeric String. Use Milo unsigned types for unsigned values. Supply an array or matrix compatible with the ValueRank and dimensions. For custom values, follow the encoding and structure rules in [Data types](Data-Types).

Use `DataValue.valueOnly(...)` for a normal value write. Supplying status or timestamps asks the server to accept those fields too. Many Variables do not support them and can return `Bad_WriteNotSupported`.

## Write and check every result

This helper writes one Int32 value and accepts only a Good operation status. The caller supplies an existing connected client and the target NodeId.

<!-- snippet: snippets/ClientSnippets.java#write -->
```java
static void writeInt32(OpcUaClient client, NodeId nodeId, int value) throws UaException {
  DataValue dataValue = DataValue.valueOnly(new Variant(value));
  List<StatusCode> results = client.writeValues(List.of(nodeId), List.of(dataValue));

  StatusCode status = results.get(0);
  if (!status.isGood()) {
    throw new UaException(status);
  }
}
```

Writing a String to the Int32 Variable returns `Bad_TypeMismatch` and leaves the previous value in place. Reading back after a Write confirms what the server exposes, not that an external actuator physically reached a state.

For several Variables, `writeValues(nodeIds, values)` takes two lists in corresponding order and returns results in that order. `write(List<WriteValue>)` exposes attribute IDs and optional index ranges, and returns the full `WriteResponse`. Check each operation result even when the service succeeds. Common failures include `Bad_NodeIdUnknown`, `Bad_TypeMismatch`, `Bad_NotWritable`, `Bad_UserAccessDenied`, and unsupported index ranges.

A batch may partially succeed. It is not a transaction, and Milo does not roll back successful operations when another fails. Record which operations succeeded before deciding what to retry or compensate.

## Typed nodes and asynchronous writes

Typed writers handle status differently.

- `UaVariableNode.writeValue(...)` and its attribute writers throw only for Bad status. Uncertain returns normally and updates the local cache.
- Common `UaNode` attribute writers reject any non-Good result.
- Most generated model-property writers also reject any non-Good result. At this baseline, 23 generated writers with multiline signatures still discard the returned status, including `ServerDiagnosticsTypeNode.writeServerDiagnosticsSummary(...)`. When that guarantee matters, use the async property writer and inspect its StatusCode.

Successful attribute writers update their cached attribute. Generated property writers delegate to raw attribute writes and do not refresh the property cache.

Low-level methods such as `writeAttribute(...)` and `client.writeValues(...)` return the operation status for you to check. Do not ignore those statuses because a typed writer elsewhere throws.

For asynchronous Value writes, use `writeAttributeAsync(AttributeId.Value, ...)`, which returns a future containing a `StatusCode`. There is no `UaVariableNode.writeValueAsync(...)`. Generated asynchronous property writers also expose a status. Inspect it after normal completion. Exceptional completion still means a service, transport, or application error. For batch writes, `writeValuesAsync(...)` returns the status list and `writeAsync(...)` returns the complete response.

A local `setValue(...)` on a client node changes its cache and sends no Write. Use a remote `writeValue(...)`, or deliberately synchronize selected cached attributes as described in [Client nodes](Client-Nodes).

## Retry and resource ownership

A timeout or broken connection can leave the outcome unknown. The server may have acted before the response was lost. Do not automatically repeat a command-like write. Read back when that establishes the desired postcondition, or use an application operation identifier or deduplication scheme when the server supports one. If you partition requests, preserve this per-operation accounting.

Writes allocate no long-lived server resource. The caller retains the client and controls its shutdown. Avoid blocking subscription callbacks with synchronous writes. Hand the work to an application executor with bounded queues and explicit error handling.

## Examples and reference

- [WriteExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/WriteExample.java): Write scalar values and inspect their statuses.
- [ReadWriteCustomDataTypeNodeExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReadWriteCustomDataTypeNodeExample.java): Read and write application structures with typed model nodes.

- [Sample source: ClientSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ClientSnippets.java)

- [Write APIs](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java)
- [Variable remote writes and cached values](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/nodes/UaVariableNode.java)
- [General attribute writes](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/nodes/UaNode.java)

## Related pages

[Client SDK](Client) · [Data types](Data-Types) · [Client nodes](Client-Nodes) · [Recovery and limits](Client-Recovery-and-Limits)
