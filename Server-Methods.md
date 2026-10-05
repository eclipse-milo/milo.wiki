<a id="server-methods"></a>

Expose an operation with a typed signature and a result for each invocation.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Publish the Method and its signature

Start with a registered managed namespace. Build a `UaMethodNode`, add it to the node manager, and connect it to its owning Object with `HasComponent`. `CallMethodRequest` identifies both the Object and Method; a discoverable Method cannot be called on an unrelated Object.

Install a `MethodInvocationHandler` and expose matching `InputArguments`/`OutputArguments` properties with `setInputArguments(...)` and `setOutputArguments(...)`. `AbstractMethodInvocationHandler` checks input count, rank, dimensions, and data type before application value validation. Declaring an output property does not by itself implement an operation.

This nested handler accepts one nonnegative finite scalar Double and returns its square root. Required imports are:

- `org.eclipse.milo.opcua.sdk.core.ValueRanks`
- `org.eclipse.milo.opcua.sdk.server.methods.AbstractMethodInvocationHandler` and `InvalidArgumentException` from that package
- `org.eclipse.milo.opcua.sdk.server.nodes.UaMethodNode`
- `org.eclipse.milo.opcua.stack.core.NodeIds` and `StatusCodes`
- `org.eclipse.milo.opcua.stack.core.types.builtin.LocalizedText`, `StatusCode`, and `Variant`
- `org.eclipse.milo.opcua.stack.core.types.structured.Argument`

`InvocationContext` is the inherited nested type `AbstractMethodInvocationHandler.InvocationContext`. The linked runnable fixture supplies the enclosing namespace and client calls.

```java
static final class SquareRoot extends AbstractMethodInvocationHandler {
  SquareRoot(UaMethodNode node) {
    super(node);
  }

  @Override
  public Argument[] getInputArguments() {
    return new Argument[] {
      new Argument(
          "x",
          NodeIds.Double,
          ValueRanks.Scalar,
          null,
          LocalizedText.english("Nonnegative finite input"))
    };
  }

  @Override
  public Argument[] getOutputArguments() {
    return new Argument[] {
      new Argument(
          "root", NodeIds.Double, ValueRanks.Scalar, null, LocalizedText.english("Square root"))
    };
  }

  @Override
  protected void validateInputArgumentValues(Variant[] inputs) throws InvalidArgumentException {
    Double x = (Double) inputs[0].value();
    if (x == null || !Double.isFinite(x) || x < 0.0) {
      throw new InvalidArgumentException(
          new StatusCode[] {new StatusCode(StatusCodes.Bad_OutOfRange)});
    }
  }

  @Override
  protected Variant[] invoke(InvocationContext context, Variant[] inputs) {
    return new Variant[] {new Variant(Math.sqrt((Double) inputs[0].value()))};
  }
}
```

Construct `SquareRoot` with the Method node, copy its two argument arrays to the node, and call `setInvocationHandler(handler)`. A Call with `81.0` returns Good and `9.0`. `-1.0` returns `Bad_InvalidArgument` for the operation and `Bad_OutOfRange` for its input; a String returns an input `Bad_TypeMismatch`. Missing required arguments are a signature failure, not application execution.

## Outputs, failures, and diagnostics

The ordinary `invoke(...)` callback returns output Variants and implies Good. Override `invokeResult(...)` when you need a complete `CallMethodResult`, for example Uncertain with useful outputs. Bad results must not carry outputs, and result arrays must satisfy the service contract. `AbstractMethodInvocationHandler` maps malformed results to `Bad_InternalError`. A raw `MethodInvocationHandler` must enforce those invariants itself; the service replaces null results/statuses and discards malformed argument diagnostics but does not apply every invariant. `getRequiredInputArgumentCount(...)` supports omitted trailing inputs with the result callback; omitted arguments are absent, while an explicit null keeps its position.

`InvalidArgumentException` supplies one status per input and optional diagnostic information. Use it for value constraints so clients can distinguish which input failed. For service calls, the invocation context exposes `DiagnosticsContext`; intern diagnostic strings there and use its indexes in `DiagnosticInfo`. The Call service applies the client's ReturnDiagnostics mask and assembles the response StringTable. Do not assume all diagnostic strings are returned or emit secret input values.

The invocation context includes the Session, Object, and Method. The service authorizes before dispatch; directly invoking a handler is below that boundary. Check both the service status and each Call result on the client. Application exceptions, access denial, wrong Object ownership, and invalid arguments are different failures.

## Shared Methods and lifetime

A shared Method can serve several Object instances. Use application-owned `MethodBindings` for ObjectId-specific handlers instead of repeatedly replacing its default handler. `bind` validates Object ownership and typed argument metadata. Each returned `MethodBinding` token owns one registration; closing an old token cannot remove its replacement. Condition dispatch has its own manager precedence, so use the Condition lifecycle for Condition Methods.

For a `UaMethodNode` subclass, `ManagedAddressSpace` Calls use `getInvocationHandler(NodeId)` and bypass an override of only `getInvocationHandler()`; install the handler with `setInvocationHandler(...)`, or override the `NodeId` overload and apply the customization to the handler returned by `super.getInvocationHandler(objectId)`. See [method-handler migration](Release-Notes-1.2.0#method-handlers).

Close binding tokens or remove Object registrations before deleting owners, and close the registry on namespace shutdown. Cleanup does not delete nodes, cancel in-flight invocations, or wait for callbacks already selected. Keep handler dependencies alive until those calls finish. Bound device/network work and design retries around whether the operation is idempotent: a client timeout does not prove the server skipped the command.

## Examples and reference

- [Runnable fixture: WikiServerGuidesTest](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/server/WikiServerGuidesTest.java)

- [Handler and binding contracts](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/methods/package-info.java)
- [Method bindings](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/methods/MethodBindings.java)
- [Simple handler example](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/methods/SqrtMethod.java)

## Related pages

[Server SDK](Server) · [Calling methods](Client-Methods) · [Types and instantiation](Server-Types-and-Instantiation)
