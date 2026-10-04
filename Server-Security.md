<a id="server-security"></a>

Provision application identity, configure trust, and expose secured endpoints.

> Outline for Milo 1.2.0-SNAPSHOT. The resources below are available while this guide is being written.

## Planned coverage

- Certificate groups, stores, factories, and provisioning.
- Trust lists, validators, rejected certificates, and revocation.
- Endpoint certificates, policy selection, and user authentication.
- Certificate rotation and Push management.
- Ownership and shutdown of stores and other security resources.

## Examples and reference

- [ExampleServer](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleServer.java)
- [Certificate and security APIs](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/security/package-info.java)

## Related pages

- [Server SDK](Server)
- [Access control](Server-Access-Control)
- [Security policies](Security-Policies)
- [GDS client](GDS-Client)
