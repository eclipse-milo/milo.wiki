<a id="server-access-control"></a>

Decide what each Session can read, write, browse, and call.

> Outline for Milo 1.2.0-SNAPSHOT. The resources below are available while this guide is being written.

## Planned coverage

- Identity validation and role mapping.
- Node access attributes and effective user attributes.
- Default and custom AccessController behavior.
- Monitored-item read access and permission changes.
- Cache invalidation and application responsibilities.

## Examples and reference

- [Access control, roles, and permissions](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/docs/features/access-control.md)
- [RestrictedAccessFilter](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/RestrictedAccessFilter.java)
- [DeviceNamespace](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/sampling/DeviceNamespace.java)

## Related pages

- [Server SDK](Server)
- [Server security](Server-Security)
- [Sampling](Server-Sampling)
