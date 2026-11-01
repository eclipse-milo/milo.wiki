<a id="calling-methods"></a>

> Milo **1.2.0-RC1**, Java 17. Source baseline [69cb25087804](https://github.com/eclipse-milo/milo/tree/69cb250878048b8b39ce7cde036f06c5617f31b2).

A write stores any Double you send to Setpoint. A Method lets the server apply its own logic instead. The thermostat's AdjustSetpoint method, for example, adds a delta to the setpoint, refuses any result outside 0 to 100, and returns the new value. You need a connected and authorized Session from [Connecting](Client-Connecting). If the Setpoint subscription from [Subscriptions](Client-Subscriptions) is still running, it prints the adjusted setpoint.

<a id="select-objectid-and-methodid"></a>

## How a method call works

Every call names two nodes, and a `CallMethodRequest` carries both with the input arguments. The ObjectId identifies the Object on whose behalf the method runs, and the MethodId identifies the callable Method. For AdjustSetpoint they are Thermostat and AdjustSetpoint, which you find by browsing Thermostat's `HasComponent` references as in [Browsing](Client-Browsing). The Method's `InputArguments` and `OutputArguments` properties describe its signature. AdjustSetpoint takes one Double input named `Delta` and returns one Double output named `Setpoint`.

Call the Method on the Object that owns it, not on the Method's type-definition object. A server can share one Method node among several Objects and dispatch to a different handler for each, so the same MethodId does not imply the same object binding everywhere.

The Method's `Executable` and `UserExecutable` attributes describe whether you can call it, but the Call result is authoritative, because server state or permissions can change after you read them.

<a id="use-call-and-inspect-the-result"></a>

## Adjust the setpoint

This method calls AdjustSetpoint with a delta and returns the new setpoint. Build the two NodeIds from the tutorial namespace index as [Your first client](First-Client) does for Temperature: `new NodeId(namespaceIndex, "Thermostat")` and `new NodeId(namespaceIndex, "AdjustSetpoint")`.

<!-- snippet: snippets/ClientSnippets.java#method -->
```java
static double adjustSetpoint(
    OpcUaClient client, NodeId thermostatId, NodeId adjustSetpointId, double delta)
    throws UaException {
  Variant[] inputs = {new Variant(delta)};
  var request = new CallMethodRequest(thermostatId, adjustSetpointId, inputs);

  CallResponse response = client.call(List.of(request));
  CallMethodResult result = requireNonNull(response.getResults())[0];
  if (!result.getStatusCode().isGood()) {
    throw new UaException(result.getStatusCode());
  }

  Variant[] outputs = requireNonNull(result.getOutputArguments());
  Object newSetpoint = outputs[0].value();
  if (!(newSetpoint instanceof Double setpoint)) {
    throw new IllegalStateException("Expected a Double, got " + newSetpoint);
  }
  return setpoint;
}
```

`client.call(...)` returns the whole `CallResponse`. The method checks the `CallMethodResult` status before it touches the outputs, because outputs mean something only when the method succeeded, and turns a non-Good status into a `UaException`. It then checks the output's Java type against the signature.

On a freshly started tutorial server, `adjustSetpoint(client, thermostatId, adjustSetpointId, 1.5)` returns 23.5, and Setpoint then reads 23.5 too. A delta that would take the setpoint below 0 or above 100 throws a `UaException` with `Bad_OutOfRange` and leaves Setpoint unchanged. [When things go wrong](#when-things-go-wrong) lists every outcome.

The caller owns the connection and any asynchronous work around the call. To call AdjustSetpoint in response to a subscription notification, hand the call to a bounded application executor rather than making it inside the listener, where a blocking call stalls notification delivery. Keep the result and its error cause so you can report them.

<a id="typed-helpers-and-value-types"></a>

## Call through a UaMethod

When you work with node wrappers ([Client nodes](Client-Nodes)), `UaObjectNode` can find a Method by its BrowseName. `getMethod("AdjustSetpoint")` browses Thermostat for a Method component and returns a `UaMethod` that holds both NodeIds and the argument metadata.

<!-- snippet: snippets/ClientSnippets.java#method-wrapper -->
```java
static double adjustSetpointWithWrapper(OpcUaClient client, NodeId thermostatId, double delta)
    throws UaException {
  UaObjectNode thermostat = client.getAddressSpace().getObjectNode(thermostatId);
  UaMethod adjustSetpoint = thermostat.getMethod("AdjustSetpoint");

  Variant[] inputs = {new Variant(delta)};
  Variant[] outputs = adjustSetpoint.call(inputs);

  Object newSetpoint = outputs[0].value();
  if (!(newSetpoint instanceof Double setpoint)) {
    throw new IllegalStateException("Expected a Double, got " + newSetpoint);
  }
  return setpoint;
}
```

`getMethod(String)` assumes the Method's BrowseName is in the Object's namespace, which holds here because both nodes live in the tutorial namespace. Use `getMethod(QualifiedName)` when the Method belongs to a different namespace, such as an application Method under the namespace-zero ObjectsFolder. Either form throws a `UaException` with `Bad_NotFound` when no Method component has that BrowseName. `UaObjectNode.callMethod(name, inputs)` combines the lookup and the call.

`UaMethod.call(Variant[])` returns the output Variants on success and throws `UaMethodException` for a non-Good operation result. The exception keeps the input-argument results. When the client asks for diagnostics, as [Writing](Client-Writing#read-the-servers-explanation) shows, `getDiagnostic()` also explains the operation's status and `getInputArgumentDiagnostics()` explains each input, both resolved from the response. `callAsync(...)` completes exceptionally for both service and operation failures. Method wrappers hold client and model references and need no separate shutdown.

### Build inputs from the signature

`getInputArguments()` and `getOutputArguments()` on a `UaMethod` return each argument's name, DataType, ValueRank, array dimensions, and description. An empty array can also mean the argument property could not be read, so it does not prove the Method takes no arguments.

Build inputs in the declared order with the matching Milo Java representation, which is a `Double` for AdjustSetpoint. A missing argument, an extra argument, the wrong scalar or array rank, or an invalid value can each fail differently. Correct types do not make a value valid either. AdjustSetpoint accepts any Double by type but still rejects NaN, infinity, and results outside 0 to 100, just as another server might reject a negative speed or an illegal state transition. For structures and ExtensionObjects, see [Data types](Data-Types).

### Call several methods and request diagnostics

`client.call(List<CallMethodRequest>)` takes several requests and returns one `CallResponse`. Check the service result, the expected number of results, and each `CallMethodResult` separately, because a Good service result only means the server processed the Call service request. `getInputArgumentResults()` explains the status of each argument. Decode outputs only when the method result permits it, and check them against the signature. A batch of method calls is not atomic.

Every request the client creates carries the ReturnDiagnostics mask from its configuration, which asks for nothing unless you set one. With diagnostics requested, `CallResponse.getDiagnosticInfos()` explains each method result, and each result's `getInputArgumentDiagnosticInfos()` explains its inputs. Both refer to strings in the response header, so resolve them with `ResponseDiagnostics.of(response.getResponseHeader())`. Servers may still omit them. A null or empty `getInputArgumentResults()` or `getInputArgumentDiagnosticInfos()` array does not mean the arguments passed validation.

<a id="failures-retries-and-ownership"></a>

## When things go wrong

AdjustSetpoint reports each failure in the method result, and when an argument check fails, the input-argument result for `Delta` says why. Setpoint is unchanged in every failure case.

| Cause | Result |
| --- | --- |
| Setpoint plus `Delta` falls outside 0.0 to 100.0 | `Bad_OutOfRange` |
| `Delta` is NaN, infinite, or a null Variant | `Bad_InvalidArgument`, with `Bad_OutOfRange` as the input-argument result for `Delta` |
| `Delta` is a String or another non-Double value, rejected by the SDK's argument checks | `Bad_InvalidArgument`, with `Bad_TypeMismatch` as the input-argument result for `Delta` |

`adjustSetpoint` turns each of these into a `UaException` with the method result. When you need the per-argument status for a UI or a log, read `getInputArgumentResults()` from the raw `CallMethodResult`, or catch `UaMethodException` and call its `getInputArgumentResults()` when you use `UaMethod`. If the client asks for diagnostics, the tutorial server also explains each failure. A NaN `Delta` comes with "Delta must be a finite number" in `getInputArgumentDiagnostics()`, and an adjustment outside the range with "Setpoint must stay between 0.0 and 100.0" in `getDiagnostic()`.

A timeout or exceptional completion leaves the outcome unknown, because a method may perform its side effects before the connection breaks. AdjustSetpoint is relative, so repeating a call that actually succeeded applies the delta twice. Retry only when the operation is idempotent or the application protocol supplies a transaction identifier or another way to determine the outcome. For AdjustSetpoint, reading Setpoint can tell you whether the call took effect, as long as nothing else changed it in the meantime.

## Examples and reference

- [MethodExample](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/MethodExample.java): Call a Method using its ObjectId and MethodId.
- [MethodExample2](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/MethodExample2.java): Resolve a UaMethod and inspect its argument metadata.

- [Sample source: ClientSnippets](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ClientSnippets.java)

- [Call service](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java)
- [UaMethod and result conversion](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/methods/UaMethod.java)
- [UaMethodException diagnostics](https://github.com/eclipse-milo/milo/blob/69cb250878048b8b39ce7cde036f06c5617f31b2/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/methods/UaMethodException.java)

<a id="related-pages"></a>

## Next steps

You have changed the setpoint through raw NodeIds and through a `UaMethod`. To learn how node wrappers such as `UaObjectNode` cache attributes and when they go to the server, continue with [Client nodes](Client-Nodes).

Related: [Client SDK](Client) · [Server methods](Server-Methods) · [Data types](Data-Types)
