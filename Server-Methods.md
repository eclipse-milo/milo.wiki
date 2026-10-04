<a id="server-methods"></a>

Expose application operations as OPC UA Methods.

> Outline for Milo 1.2.0-SNAPSHOT. The resources below are available while this guide is being written.

## Planned coverage

- Method nodes, signatures, and argument validation.
- Invocation handlers, outputs, and result status.
- Per-argument diagnostics.
- Shared Method nodes and per-object handler binding.

## Examples and reference

- [SqrtMethod](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/methods/SqrtMethod.java)
- [Method handler and binding contracts](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/methods/package-info.java)

## Related pages

- [Server SDK](Server)
- [Calling methods](Client-Methods)
- [Types and instantiation](Server-Types-and-Instantiation)
