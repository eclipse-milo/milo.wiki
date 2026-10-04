<a id="server-events"></a>

Create events and route them to the clients monitoring their sources.

> Outline for Milo 1.2.0-SNAPSHOT. The resources below are available while this guide is being written.

## Planned coverage

- EventInstantiator and event field values.
- SourceNode, HasNotifier, and HasEventSource.
- Event notifier registration and client filters.
- Posting events and cleaning up event nodes.

## Examples and reference

- [GenerateEventMethod](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/methods/GenerateEventMethod.java)
- [ExampleNamespace](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleNamespace.java)
- [Event instantiation migration](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/docs/features/node-instantiation-migration.md)

## Related pages

- [Server SDK](Server)
- [Alarms and Conditions](Server-Alarms-and-Conditions)
- [Client subscriptions](Client-Subscriptions)
