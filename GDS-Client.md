<a id="gds-client"></a>

Register an application, request certificates, and retrieve trust lists through a Global Discovery Server.

> Outline for Milo 1.2.0-SNAPSHOT. The resources below are available while this guide is being written.

## Planned coverage

- The milo-sdk-client-gds dependency and GdsClient setup.
- Registration, signing requests, polling, and issued certificates.
- TrustListReader and TrustListApplier.
- Application-owned scheduling, retry policy, persistence, and installation.
- Testing with FakeGdsNamespace and deployment limitations.

## Examples and reference

- [GDS client guide](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/docs/features/gds-client.md)
- [GdsPullExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/GdsPullExample.java)

## Related pages

- [Client SDK](Client)
- [Client security](Client-Security)
- [Server security](Server-Security)
