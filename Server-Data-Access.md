<a id="server-data-access"></a>

Expose useful values, quality, timestamps, and write outcomes to clients.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Values and attributes

Create a Variable as in [Address space](Server-Address-Space). Its `DataType`, `ValueRank`, and `ArrayDimensions` describe accepted values. A Java `Double` is an OPC UA Double, and an Integer is not implicitly converted to one. `AccessLevel` describes what the Variable supports, and `UserAccessLevel` the current Session's access.

A `DataValue` contains a `Variant`, status, and optional source and server timestamps. The source timestamp marks when the source produced or observed the value, and the server timestamp when the server processed it.

Preserve the driver's quality and time, and do not manufacture a fresh Good sample after a communication failure. When no current value is available, use a bad status such as `Bad_CommunicationError`. Decide whether the old value stays with degraded quality.

Clients request source, server, both, or neither timestamps, and the SDK trims returned timestamps to match. `ManagedAddressSpace.read()` ignores `maxAge` and returns the stored value. A freshness request does not poll an arbitrary external device. Implement any needed cache or device behavior in the address space.

## Attribute filters and write validation

Each `UaNode` has an attribute filter chain. A filter can supply dynamic reads, validate writes, or expose per-Session effective attributes. Delegate attributes you do not handle.

Use `readAttribute` and `writeAttribute` when a failure must become a `UaException` status. `getAttribute` and `setAttribute` also serve ordinary node access. Direct node setter calls from server code do not represent an authenticated client operation.

This filter limits a scalar Double setpoint to finite values from 0 through 100. Attach it to `node`, a writable `UaVariableNode`. Imports:

- `AttributeFilter` and `AttributeFilterContext` from `org.eclipse.milo.opcua.sdk.server.nodes.filters`
- `AttributeId`, `UaException`, and `StatusCodes` from `org.eclipse.milo.opcua.stack.core`
- `DataValue` from `org.eclipse.milo.opcua.stack.core.types.builtin`

<!-- snippet: snippets/ServerSnippets.java#data-filter -->
```java
node.getFilterChain()
    .addLast(
        new AttributeFilter() {
          @Override
          public void writeAttribute(
              AttributeFilterContext ctx, AttributeId attributeId, Object value)
              throws UaException {
            if (attributeId == AttributeId.Value) {
              DataValue dataValue = (DataValue) value;
              if (!(dataValue.value().value() instanceof Double setpoint)) {
                throw new UaException(StatusCodes.Bad_TypeMismatch);
              }
              if (!Double.isFinite(setpoint) || setpoint < 0.0 || setpoint > 100.0) {
                throw new UaException(StatusCodes.Bad_OutOfRange);
              }
            }

            ctx.writeAttribute(attributeId, value);
          }
        });
```

On the managed service write path, a client write of `35.0` succeeds and changes the stored value. `150.0` returns `Bad_OutOfRange` without changing it. Because the Variable is a scalar Double, a String returns `Bad_TypeMismatch` before this filter receives the Value. Application calls such as `node.setValue(...)` bypass the service write checks, so they must honor the declaration and application policy themselves.

The final `ctx.writeAttribute(...)` runs the remaining write filters before storage. Calling `ctx.setAttribute(...)` here would skip their `writeAttribute` checks.

For a device-backed write, replace that storage step with a deliberate device command workflow. Decide whether Good means accepted, persisted, or actually applied, and return a status that matches the observable outcome. Do not block a shared worker indefinitely waiting on a controller.

The managed `AttributeWriter` applies numeric index ranges and validates rank and dimensions for array writes. It also stores client-supplied status and timestamps, filling an absent timestamp with the current time. This filter validates only the scalar value and accepts that metadata, so a write carrying `35.0`, bad quality, and a source timestamp stores all three. If device quality and timestamps must stay authoritative, enforce that in the write path too. Test partial writes and array behavior separately if you expose them.

## Service results and authorization

Read returns one `DataValue` per requested attribute, and Write one `StatusCode` per operation. Inspect each result even when the overall request succeeds.

A non-writable Value returns `Bad_NotWritable`. A supported write denied for this Session returns `Bad_UserAccessDenied`. Type errors are distinct from access errors and application value constraints.

The service layer authorizes before calling `AddressSpace.read()` or `write()`, and those lower-level hooks do not repeat authorization. A custom direct caller or sampler must supply its own checks. Put permissions in effective access attributes or an `AccessController`, not only in a Value filter, which a device sampler may never call.

## Live data and cleanup

The default managed sampler reads through the same address-space path as clients. Updating a node's `DataValue` makes it available to later reads and samples, but does not force a Publish response or bypass data-change filters. For batched device reads or external push sources, use [Sampling](Server-Sampling), and keep one producer responsible for each item's samples.

Keep filters fast and thread-safe. Own driver connections, buffers, timers, and pending writes in the namespace lifecycle. Before dropping that state, stop delivery and settle or cancel application I/O. A failed write must not silently update the visible value as though the device accepted it.

## Examples and reference

- [Sample source: ServerSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ServerSnippets.java)

- [Managed read and write implementation](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/ManagedAddressSpace.java)
- [Write validation](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/AttributeWriter.java)
- [Attribute filter contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/nodes/filters/AttributeFilter.java)
- [Typed and array Variables in ExampleNamespace](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleNamespace.java)
- [Logging filter example](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/AttributeLoggingFilter.java)
- [Device integration](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/sampling/DeviceNamespace.java)

## Related pages

[Server SDK](Server) · [Sampling](Server-Sampling) · [Access control](Server-Access-Control)
