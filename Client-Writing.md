<a id="writing"></a>

Write a value only after checking its model and the user's permission. A connected client, a writable Variable, and the correct value representation are prerequisites.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Match the server's model

Read the Variable's DataType, ValueRank, ArrayDimensions, AccessLevel, and UserAccessLevel when discovering a writable node. Access metadata is useful guidance; the Write result is authoritative and permissions may change between discovery and writing. An Int32 expects an `Integer`, not a `Long` or a numeric String. Use Milo unsigned types for unsigned values. Supply an array or matrix representation compatible with ValueRank and dimensions. Use the encoding/structure rules in [Data types](Data-Types) for custom values.

Use `DataValue.valueOnly(...)` for a normal value write. Supplying status or timestamps asks the server to accept those fields too; many Variables do not support them and can return `Bad_WriteNotSupported`.

## Write and check every result

This helper writes one Int32 value, checks the result count, and accepts only Good operation status. Its caller supplies an existing connected client and the target NodeId.

```java
static void writeInt32(OpcUaClient client, NodeId nodeId, int value) throws UaException {
  List<StatusCode> results =
      client.writeValues(List.of(nodeId), List.of(DataValue.valueOnly(new Variant(value))));
  if (results.size() != 1) throw new IllegalStateException("Missing write result");
  if (!results.get(0).isGood()) throw new UaException(results.get(0));
}
```

The local fixture writes 42 and reads it back, then sends a String to the same Int32 Variable. It checks `Bad_TypeMismatch` and verifies the successful value remains. Reading back confirms what this server exposes after the Write; it does not establish that an external actuator physically reached a state.

For several Variables, `writeValues(nodeIds, values)` requires corresponding input lists. Its result list follows that order. `write(List<WriteValue>)` exposes attribute IDs and optional index ranges, and returns the full `WriteResponse`. Check each operation result even when the service itself succeeds. Common failures include `Bad_NodeIdUnknown`, `Bad_TypeMismatch`, `Bad_NotWritable`, `Bad_UserAccessDenied`, and unsupported index ranges.

A batch may partially succeed. It is not a transaction and Milo does not roll back successful operations when another fails. Record which operations succeeded before deciding what to retry or compensate.

## Typed nodes and asynchronous writes

`UaVariableNode.writeValue(...)` and its attribute writers throw only for Bad status; Uncertain returns normally and updates the local cache. Common `UaNode` attribute writers reject any non-Good result. Most generated model-property writers do too, but 23 generated writers with multiline signatures still discard the returned status at this baseline, including `ServerDiagnosticsTypeNode.writeServerDiagnosticsSummary(...)`. Use the async property writer and inspect its StatusCode when that guarantee matters. Successful attribute writers update their cached attribute; generated property writers delegate to raw attribute writes and do not refresh the property cache. This differs from low-level status-returning methods such as `writeAttribute(...)` and `client.writeValues(...)`. Do not write code that ignores those returned statuses because a typed writer elsewhere throws.

For asynchronous Value writes, use `writeAttributeAsync(AttributeId.Value, ...)`, which returns a future containing a `StatusCode`; there is no `UaVariableNode.writeValueAsync(...)`. Generated asynchronous property writers also expose a status. Inspect it after normal completion; exceptional completion still represents a service, transport, or application error. For batch writes, `writeValuesAsync(...)` returns the status list and `writeAsync(...)` returns the complete response.

A local `setValue(...)` on a client node changes its cache. It does not send a Write. Use a remote `writeValue(...)`, or deliberately synchronize selected cached attributes as described in [Client nodes](Client-Nodes).

## Retry and resource ownership

A timeout or broken connection can leave the outcome unknown: the server may have acted before the response was lost. Do not automatically repeat a command-like write. Read back when that establishes the desired postcondition, or use an application operation identifier/deduplication scheme when the server supports one. Request partitioning must preserve this per-operation accounting.

Writes allocate no long-lived server resource. The caller retains the client and controls its shutdown. Avoid blocking subscription callbacks while performing synchronous writes; hand work to an application executor with bounded queues and explicit error handling.

## Examples and reference

- [WriteExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/WriteExample.java): Write scalar values and inspect their statuses.
- [ReadWriteCustomDataTypeNodeExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReadWriteCustomDataTypeNodeExample.java): Read and write application structures with typed model nodes.

- [Runnable fixture: WikiClientGuideTest](https://github.com/eclipse-milo/milo/blob/b18c5cf44fa07a691fce724f23948ff6bf3e13ad/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiClientGuideTest.java)

- [Write APIs](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java)
- [Variable remote writes and cached values](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/nodes/UaVariableNode.java)
- [General attribute writes](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/nodes/UaNode.java)

## Related pages

[Client SDK](Client) · [Data types](Data-Types) · [Client nodes](Client-Nodes) · [Recovery and limits](Client-Recovery-and-Limits)
