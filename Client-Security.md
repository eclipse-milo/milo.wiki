<a id="client-security"></a>

Configure application identity and validate the server certificate for a secured connection.

> Outline for Milo 1.2.0-SNAPSHOT. The resources below are available while this guide is being written.

## Planned coverage

- Application certificates versus X.509 user identities.
- Certificate identity and certificate-group configuration.
- Trust lists, validation, rejected certificates, and application URIs.
- Selecting compatible endpoint and user-token policies.

## Examples and reference

- [ClientExampleRunner](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ClientExampleRunner.java)
- [Client configuration](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClientConfigBuilder.java)
- [Certificate and security APIs](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/security/package-info.java)

## Related pages

- [Client SDK](Client)
- [Security policies](Security-Policies)
- [GDS client](GDS-Client)
