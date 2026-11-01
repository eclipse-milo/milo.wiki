<a id="writing"></a>

> Milo **1.2.0-RC1**, Java 17. Source baseline [69cb25087804](https://github.com/eclipse-milo/milo/tree/69cb250878048b8b39ce7cde036f06c5617f31b2).

[Reading](Client-Reading) showed Setpoint at 22.0, and this page changes it. Most of the work in a write is choosing a value the server will accept and checking its answer, so the examples also send the wrong type and write the read-only Temperature. You need the connected client from [Connecting](Client-Connecting) and the Setpoint and Temperature NodeIds from [Browsing](Client-Browsing).

## The server decides each write

A write sends a NodeId, an attribute (usually Value), and a `DataValue`, and the server decides whether to accept it. It checks that the node is writable, that the Session user may write it, and that the value matches the node's DataType and shape. Each write in a request gets its own StatusCode, which is the authoritative answer, so check each one even when the Write service call succeeds.

<a id="write-and-check-every-result"></a>

## Write Setpoint

Setpoint is a scalar Double, so this method wraps the new value with `Variant.ofDouble`, writes it, and accepts only a Good operation status. The caller supplies the connected client and the Setpoint NodeId.

<!-- snippet: snippets/ClientSnippets.java#write -->
```java
static void writeSetpoint(OpcUaClient client, NodeId setpointId, double setpoint)
    throws UaException {
  DataValue dataValue = DataValue.valueOnly(Variant.ofDouble(setpoint));
  List<StatusCode> results = client.writeValues(List.of(setpointId), List.of(dataValue));

  StatusCode status = results.get(0);
  if (!status.isGood()) {
    throw new UaException(status);
  }
}
```

After `writeSetpoint(client, setpointId, 23.5)`, reading Setpoint returns 23.5. The tutorial server accepts any Double here, even one outside 0 to 100, because it has no range check. [Data access](Server-Data-Access) adds one on the server side.

The value's type matters as much as its number. Build the Variant with `Variant.ofString("23.5")` instead, and the server answers `Bad_TypeMismatch`, `writeSetpoint` throws, and Setpoint keeps its previous value.

## Match the server's model

When you write to a node you discovered, read its DataType, ValueRank, ArrayDimensions, AccessLevel, and UserAccessLevel first. Access metadata is useful guidance, but permissions may change between discovery and writing, so the Write result still decides.

The Java value must match the DataType. An Int32 expects an `Integer`, not a `Long` or a numeric String. Setpoint expects a `Double`, so even a whole number goes in as `Variant.ofDouble(23.0)` rather than `Variant.ofInt32(23)`. Use Milo unsigned types for unsigned values. Supply an array or matrix compatible with the ValueRank and dimensions. For custom values, follow the encoding and structure rules in [Data types](Data-Types).

Use `DataValue.valueOnly(...)` for a normal value write, as `writeSetpoint` does. Supplying status or timestamps asks the server to accept those fields too. Many servers reject them, although a Milo server such as the tutorial server stores them, as [Data access](Server-Data-Access#quality-timestamps-and-freshness) explains.

## Write several values

`writeValues(nodeIds, values)` takes two lists in corresponding order and returns results in that order. Milo pairs the lists by position without checking their sizes, so it drops extra entries in `values` without an error and throws `IndexOutOfBoundsException` when `values` is shorter. This method guards against both, and also rejects a NodeId that appears twice because it reports failures by NodeId. It then sends the batch and returns the writes that failed with their statuses:

<!-- snippet: snippets/ClientSnippets.java#write-batch -->
```java
static Map<NodeId, StatusCode> writeBatch(
    OpcUaClient client, List<NodeId> nodeIds, List<DataValue> values) throws UaException {
  if (nodeIds.size() != values.size()) {
    throw new IllegalArgumentException("Each NodeId needs exactly one value");
  }
  if (new HashSet<>(nodeIds).size() != nodeIds.size()) {
    throw new IllegalArgumentException("Each NodeId may appear only once");
  }

  List<StatusCode> results = client.writeValues(nodeIds, values);

  Map<NodeId, StatusCode> failures = new LinkedHashMap<>();
  for (int i = 0; i < nodeIds.size(); i++) {
    StatusCode status = results.get(i);
    if (!status.isGood()) {
      failures.put(nodeIds.get(i), status);
    }
  }
  return failures;
}
```

Called with 24.0 for Setpoint and 30.0 for Temperature, it changes Setpoint to 24.0 and returns a single entry, Temperature with `Bad_NotWritable`. That is a partial success. A batch is not a transaction, and Milo does not roll back successful operations when another fails. Record which operations succeeded before deciding what to retry or compensate.

For more control, `write(List<WriteValue>)` exposes attribute IDs and optional index ranges, and returns the full `WriteResponse`.

## Typed nodes and asynchronous writes

The AddressSpace wrappers from [Client nodes](Client-Nodes) can also write, but they throw for different statuses. `UaVariableNode.writeValue(...)` and its attribute writers throw only for Bad and let Uncertain through, while common `UaNode` attribute writers and most generated model-property writers reject any non-Good result. [Client nodes](Client-Nodes#errors-and-ownership) lists each writer's behavior, including the generated writers that still discard their status at this baseline. A local `setValue(...)` on a wrapper changes only its cache and sends no Write.

For asynchronous batch writes, `writeValuesAsync(...)` returns the status list and `writeAsync(...)` returns the complete response. For one Value through a wrapper, use `writeAttributeAsync(AttributeId.Value, ...)`, which returns a future containing a `StatusCode`, because there is no `UaVariableNode.writeValueAsync(...)`. Generated asynchronous property writers also expose a status. Inspect these statuses after normal completion, as you do for `client.writeValues(...)`, because exceptional completion means a service, transport, or application error instead.

## When a write fails

A rejected operation comes back as its own status, and the rest of the batch is unaffected. A failed request makes the blocking method throw `UaException` and the asynchronous method complete exceptionally.

| Status | Thermostat example and cause | What to do |
| --- | --- | --- |
| `Bad_TypeMismatch` | A String or an Int32 written to Setpoint. The value's type does not match the DataType, and the previous value stays in place. | Send the Java type that matches the DataType, here `Double`. |
| `Bad_NotWritable` | Any value written to Temperature. The node's AccessLevel does not allow writing. | Treat the node as read-only. Check AccessLevel when you discover nodes. |
| `Bad_UserAccessDenied` | The node is writable, but the Session user may not write it. | Connect with an identity that has permission. |
| `Bad_NodeIdUnknown` | The server has no node with that NodeId. | Resolve the NodeId from its namespace URI, as [Browsing](Client-Browsing) shows. |
| `Bad_WriteNotSupported` | The DataValue carries status or timestamps that the Variable does not accept. | Write with `DataValue.valueOnly(...)`. |
| An index-range status such as `Bad_IndexRangeInvalid` | The server does not support or cannot apply the index range in a `WriteValue`. | Check the range against the value's dimensions. |
| `UaException` from the call | The service, transport, or Session failed, so the outcome may be unknown. | Follow the retry guidance below. |

<a id="read-the-servers-explanation"></a>

## Read the server's explanation

A status says what failed. A server can also say why, with a diagnostic, but only when the client asks. Ask by adding `setReturnDiagnostics(...)` to the client configuration from [Connecting](Client-Connecting), for example `setReturnDiagnostics(ReturnDiagnostics.of(Field.SYMBOLIC_ID, Field.LOCALIZED_TEXT))`. The client then puts that mask in every request header it creates. The default, `ReturnDiagnostics.NONE`, asks for nothing.

The tutorial server explains a rejected Setpoint with "Setpoint must be between 0.0 and 100.0". `writeValues(...)` returns only the statuses, so to read the explanation, write with `write(...)`, which returns the whole response, and resolve its diagnostics.

<!-- snippet: snippets/ClientSnippets.java#write-diagnostics -->
```java
static void writeSetpointWithReason(OpcUaClient client, NodeId setpointId, double setpoint)
    throws UaException {
  DataValue dataValue = DataValue.valueOnly(Variant.ofDouble(setpoint));
  var writeValue = new WriteValue(setpointId, AttributeId.Value.uid(), null, dataValue);

  WriteResponse response = client.write(List.of(writeValue));
  StatusCode status = requireNonNull(response.getResults())[0];

  if (status.isGood()) {
    return;
  }

  // The list is empty when the server returned no diagnostics.
  ResponseDiagnostics diagnostics = ResponseDiagnostics.of(response.getResponseHeader());
  List<@Nullable Diagnostic> perWrite = diagnostics.resolve(response.getDiagnosticInfos());

  Diagnostic reason = perWrite.isEmpty() ? null : perWrite.get(0);
  if (reason != null) {
    throw new UaException(status, "Setpoint write failed", reason);
  } else {
    throw new UaException(status);
  }
}
```

A response refers to its strings by index into a table in its header, and `ResponseDiagnostics` resolves them. The resolved list has one entry per write, null for a write without a diagnostic, and it is empty when the server returned none. A server that does not support diagnostics, or whose policy withholds them, returns none, so treat a diagnostic as detail for people and logs, never as the result. When a whole request fails, the `UaException` that a blocking call throws carries the server's explanation in `getDiagnostic()`.

<a id="retry-and-resource-ownership"></a>

## Retry only when the outcome is known

A timeout or broken connection can leave the outcome unknown, because the server may have acted before the response was lost. Do not automatically repeat a command-like write. Read back when that establishes the desired postcondition, keeping in mind that a read-back confirms what the server exposes, not that an external actuator physically reached a state. Otherwise use an application operation identifier or deduplication scheme when the server supports one. If you partition requests, preserve this per-operation accounting.

Writes allocate no long-lived server resource, so there is nothing to release afterward, and the caller keeps the client and controls its shutdown. When a subscription notification triggers a write, hand the write to an application executor with bounded queues and explicit error handling instead of blocking the callback.

## Examples and reference

- [WriteExample](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/WriteExample.java): Write scalar values and inspect their statuses.
- [ReadWriteCustomDataTypeNodeExample](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReadWriteCustomDataTypeNodeExample.java): Read and write application structures with typed model nodes.

- [Sample source: ClientSnippets](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ClientSnippets.java)

- [Write APIs](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java)
- [Variable remote writes and cached values](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/nodes/UaVariableNode.java)
- [General attribute writes](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/nodes/UaNode.java)

<a id="related-pages"></a>

## Next steps

You can read and write the thermostat's values on demand. To have the server report Setpoint changes as they happen, continue with [Subscriptions](Client-Subscriptions).

Related: [Client SDK](Client) · [Data types](Data-Types) · [Client nodes](Client-Nodes) · [Recovery and limits](Client-Recovery-and-Limits)
