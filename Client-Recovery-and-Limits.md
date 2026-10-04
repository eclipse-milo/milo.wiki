<a id="client-recovery-and-limits"></a>

Handle connection loss and size requests for the server the client is using.

> Outline for Milo 1.2.0-SNAPSHOT. The resources below are available while this guide is being written.

## Planned coverage

- Connection, Session, and subscription recovery.
- Server certificate rotation and EndpointResolver.
- Request timeouts and operation-limit overrides.
- Partitioning application requests and inspecting partial results.

## Examples and reference

- [Client lifecycle and operation-limit contracts](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/package-info.java)
- [Client configuration](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClientConfigBuilder.java)

## Related pages

- [Client SDK](Client)
- [Connecting](Client-Connecting)
- [Subscriptions](Client-Subscriptions)
- [Troubleshooting](Troubleshooting)
