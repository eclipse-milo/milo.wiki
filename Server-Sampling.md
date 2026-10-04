<a id="server-sampling"></a>

Produce monitored values with the default sampler or a custom device sampling group.

> Outline for Milo 1.2.0-SNAPSHOT. The resources below are available while this guide is being written.

## Planned coverage

- Sampling versus publishing and revised intervals.
- The SamplingManager owned by a managed address space.
- Custom SamplingGroup implementations and device batching.
- Read-access refresh, cached policies, and invalidation.
- External samplers and migration from SubscriptionModel.

## Examples and reference

- [Sampling framework guide](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/docs/features/sampling.md)
- [DeviceNamespace](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/sampling/DeviceNamespace.java)
- [DeviceSamplingGroup](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/sampling/DeviceSamplingGroup.java)

## Related pages

- [Server SDK](Server)
- [Data access](Server-Data-Access)
- [Access control](Server-Access-Control)
