<a id="examples"></a>

Runnable examples remain in the Milo source repository. The links here pin the
**1.2.0-SNAPSHOT** source used to prepare the guide.

## Run the examples

Follow the [client example instructions](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/README.md).
Many client examples start a local example server through `ClientExampleRunner`. Read the source
prerequisites for vendor-specific examples and workflows that connect to an external GDS.

## Client learning path

Start with the first seven examples in order. Reverse Connect, GDS, and Alias Names are optional
extensions. Each topic page outlines the corresponding guide.

| Task | Runnable example | Guide |
| --- | --- | --- |
| Connect and read | [ReadExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReadExample.java) | [Topic](Client-Reading) |
| Browse | [BrowseExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/BrowseExample.java) | [Topic](Client-Browsing) |
| Write | [WriteExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/WriteExample.java) | [Topic](Client-Writing) |
| Subscribe to values | [SubscriptionDataExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/SubscriptionDataExample.java) | [Topic](Client-Subscriptions) |
| Call a method | [MethodExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/MethodExample.java) | [Topic](Client-Methods) |
| Receive events | [SubscriptionEventExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/SubscriptionEventExample.java) | [Topic](Client-Subscriptions) |
| Read and write custom types | [ReadWriteCustomDataTypeNodeExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReadWriteCustomDataTypeNodeExample.java) | [Topic](Data-Types) |
| Reverse Connect | [ReverseConnectExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReverseConnectExample.java) | [Topic](Reverse-Connect) |
| GDS Pull | [GdsPullExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/GdsPullExample.java) | [Topic](GDS-Client) |
| Find aliases | [AliasNamesExample](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/AliasNamesExample.java) | [Topic](Alias-Names) |

## Server learning path

[ExampleServer](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleServer.java) starts the server and its namespaces. Read the
following components in order to see how application behavior fits together:

1. [ExampleNamespace](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleNamespace.java): Variables, references, types, and filters.
2. [DeviceNamespace](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/sampling/DeviceNamespace.java) and
   [DeviceSamplingGroup](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/sampling/DeviceSamplingGroup.java): device data and sampling.
3. [SqrtMethod](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/methods/SqrtMethod.java): a Method handler.
4. [GenerateEventMethod](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/methods/GenerateEventMethod.java): generating an event.
5. [AlarmConditionsNamespace](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/AlarmConditionsNamespace.java): Condition behavior.

These are components of the example server, not separate standalone programs. The
[Server SDK](Server) hub gives the guide's reading order.

## External-server examples

- [Prosys history read](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/prosys/ProsysHistoryReadExample.java)
- [Legacy dictionary discovery](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/LegacyDataTypeDictionaryExample.java)

Check each example's endpoint, server requirements, and credentials before running it. The
[public demo server details](https://github.com/eclipse-milo/milo#public-demo-server) are maintained
in the repository README.
