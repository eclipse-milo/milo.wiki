<a id="reverse-connect"></a>

Accept server-initiated OPC TCP connections and establish the normal client Session over them.

> Outline for Milo 1.2.0-SNAPSHOT. The resources below are available while this guide is being written.

## Planned coverage

- Client listeners, selectors, and claimed connections.
- Discovery-first setup and shared listeners.
- Server targets, retries, and runtime control.
- Peer validation, timeout handling, and resource ownership.

## Examples and reference

- [Reverse Connect guide](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/docs/features/reverse-connect.md)
- [ReverseConnectExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReverseConnectExample.java)
- [Shared-listener example](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReverseConnectSharedListenerExample.java)

## Related pages

- [Client SDK](Client)
- [Server SDK](Server)
- [Client security](Client-Security)
