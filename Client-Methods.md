<a id="calling-methods"></a>

Call a Method in the context of its owning Object, with values matching the advertised argument signature. A connected and authorized Session is required.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Select ObjectId and MethodId

A `CallMethodRequest` contains both the ObjectId and MethodId. The ObjectId identifies the instance on whose behalf the operation runs; the MethodId identifies the callable Method. Browse the Object's `HasComponent` relationships and the Method's `InputArguments` and `OutputArguments` properties. Do not substitute the Method's type-definition object or assume the same MethodId means the same object binding everywhere.

`Executable` and `UserExecutable` describe availability, but the Call result remains authoritative. Server state or permissions can change after those attributes were read. A server can share a Method node among objects and dispatch to different per-object handlers.

## Use Call and inspect the result

This helper expects a square-root Method with one Double input and one Double output. The caller supplies the correct object and method NodeIds. The local fixture attaches it to `NodeIds.ObjectsFolder`; another server's model will use different identifiers.

```java
static double callSquareRoot(OpcUaClient client, NodeId objectId, NodeId methodId, double input)
    throws UaException {
  CallMethodResult result =
      requireNonNull(
          client
              .call(
                  List.of(
                      new CallMethodRequest(
                          objectId, methodId, new Variant[] {new Variant(input)})))
              .getResults())[0];
  if (!result.getStatusCode().isGood()) throw new UaException(result.getStatusCode());
  Variant[] outputs = result.getOutputArguments();
  if (outputs == null || outputs.length != 1 || !(outputs[0].value() instanceof Double)) {
    throw new IllegalStateException("Expected one Double output");
  }
  return (Double) outputs[0].value();
}
```

A successful call with 16.0 yields 4.0 in the fixture. Supplying a String instead produces `Bad_InvalidArgument` with a corresponding `Bad_TypeMismatch` input result. The helper throws on a non-Good method result; use the raw result when you need per-argument status for a UI or log.

The batch `client.call(List<CallMethodRequest>)` returns a `CallResponse`. Validate the service result, expected result count, and each `CallMethodResult` separately. A Good service result only means that the Call service request was processed. `getInputArgumentResults()` explains per-argument status. High-level calls set `ReturnDiagnostics=0` and do not request `getInputArgumentDiagnosticInfos()`. Request diagnostics with a custom CallRequest/RequestHeader and `sendRequest(...)` or `sendRequestAsync(...)`; servers may still omit them. In particular, absent arrays do not establish successful argument validation. Outputs must be decoded only when the method result permits it, and checked against the signature.

## Typed helpers and value types

`UaObjectNode.getMethod(String)` assumes the Object's namespace for the Method BrowseName. Use `getMethod(QualifiedName)` when the Method belongs to a different namespace, as with the fixture's `sqrt(x)` under namespace-zero ObjectsFolder. Inspect its `getInputArguments()` and `getOutputArguments()` for names, DataTypes, ValueRanks, dimensions, and descriptions. An empty array can also mean the argument property could not be read; it does not prove the Method takes no arguments. `UaMethod.call(Variant[])` returns output Variants on success and throws `UaMethodException` for a non-Good operation result. The exception retains input-argument results and any supplied diagnostics, but the high-level call requests no DiagnosticInfos. Its asynchronous call completes exceptionally for both service and operation failure.

Build inputs in the declared order, using the correct Milo/Java representation. A missing argument, extra argument, wrong scalar/array rank, or invalid value may fail differently. Types alone do not establish a valid application value; a server may reject a negative speed or a state transition with the correct Java type. For structures and ExtensionObjects, use [Data types](Data-Types).

## Failures, retries, and ownership

A method may perform side effects before a connection breaks. A timeout or exceptional completion does not prove it did nothing. Retry only when the operation is idempotent or the application protocol supplies a transaction identifier or another way to determine the outcome. A batch of methods is not atomic.

Method wrappers hold client/model references and need no separate shutdown. The caller owns the connection and any asynchronous work. Do not invoke a blocking method from an SDK callback if it can stall that callback's delivery path. Hand long work to a bounded application executor and preserve the result and its error cause.

## Examples and reference

- [MethodExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/MethodExample.java): Call a Method using its ObjectId and MethodId.
- [MethodExample2](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/MethodExample2.java): Resolve a UaMethod and inspect its argument metadata.

- [Runnable fixture: WikiClientGuideTest](https://github.com/eclipse-milo/milo/blob/b18c5cf44fa07a691fce724f23948ff6bf3e13ad/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiClientGuideTest.java)

- [Call service](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java)
- [UaMethod and result conversion](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/methods/UaMethod.java)
- [UaMethodException diagnostics](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/methods/UaMethodException.java)

## Related pages

[Client SDK](Client) · [Server methods](Server-Methods) · [Data types](Data-Types)
