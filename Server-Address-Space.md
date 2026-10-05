<a id="server-address-space"></a>

Organize application data as nodes and references with stable identities.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Namespace and lifecycle

Start from [Your first server](First-Server). Extend `ManagedNamespaceWithLifecycle` for a namespace whose nodes live in a `UaNodeManager`. Its constructor registers the namespace URI in the server's namespace table and obtains an index. Startup registers the namespace and its manager with the address space, and shutdown removes them. Add node construction and application resource cleanup through `getLifecycleManager()`.

`AddressSpace` handles service operations, and `UaNodeManager` stores managed nodes and references. A managed namespace combines both with a namespace-based filter. A custom address space can serve virtual nodes instead, but must then implement consistent routing, reads, browsing, results, and monitored-item lifecycle. An in-memory node manager does not by itself provide node-management service support.

Pass the namespace to `server.addLifecycleParticipant(namespace)` before startup, as shown in [Configuration](Server-Configuration). The inherited sampling manager starts after the namespace's own lifecycle work and stops before it. Shut down device work and callbacks before releasing their state.

## Stable identities and a Variable

Persist the namespace URI and identifier, not the numeric namespace index assigned by one server run. Within a namespace, `newNodeId(...)` and `newQualifiedName(...)` use the current index. Choose identifiers that survive application restarts and model reorganization. Browse names locate nodes in a model but do not replace a stable NodeId.

This fragment runs in a managed namespace. `context` is its `getNodeContext()`, and `nodeManager` is its `getNodeManager()`. `variableId` and `variableName` come from the namespace helpers, `name` is the display string, and `value` is a Java `double`. Imports:

- `UaVariableNode` from `org.eclipse.milo.opcua.sdk.server.nodes`
- `AccessLevel`, `ValueRanks`, and `Reference` from `org.eclipse.milo.opcua.sdk.core`
- `NodeIds` from `org.eclipse.milo.opcua.stack.core`
- `DataValue`, `Variant`, and `LocalizedText` from `org.eclipse.milo.opcua.stack.core.types.builtin`

<!-- snippet: snippets/ServerSnippets.java#variable -->
```java
UaVariableNode variable =
    UaVariableNode.builder(context)
        .setNodeId(variableId)
        .setBrowseName(variableName)
        .setDisplayName(LocalizedText.english(name))
        .setDataType(NodeIds.Double)
        .setTypeDefinition(NodeIds.BaseDataVariableType)
        .setAccessLevel(AccessLevel.READ_WRITE)
        .setUserAccessLevel(AccessLevel.READ_WRITE)
        .setValueRank(ValueRanks.Scalar)
        .setMinimumSamplingInterval(0.0)
        .setValue(new DataValue(new Variant(value)))
        .build();
nodeManager.addNode(variable);
variable.addReference(
    new Reference(
        variableId,
        NodeIds.Organizes,
        NodeIds.ObjectsFolder.expanded(),
        Reference.Direction.INVERSE));
```

With name `Temperature` and value `21.5`, clients can browse from Objects and read a scalar Double with Good status.

The inverse `Organizes` reference places the Variable under Objects, and managed browsing gathers the forward counterpart. The builder adds the `HasTypeDefinition` reference to `BaseDataVariableType`. Storing a node does not by itself give it a useful browse path. Explicit event notifier hierarchies need paired references, as described in [Events](Server-Events).

The example permits client writes for later tutorials. For a read-only device, set both access attributes to `READ_ONLY`. Applications still need an explicit policy for user-dependent access.

## Objects, Methods, and types

Use Objects to group components, Variables for typed values, and Methods for operations on an owning Object. In a Call request, the Method must belong to the named Object.

`Organizes` describes organization, while `HasComponent` and `HasProperty` express model relationships. A type definition points to an ObjectType or VariableType, and `HasSubtype` relates types. A type node does not implement application behavior by itself.

Use [Types and instantiation](Server-Types-and-Instantiation) when a reusable type supplies children, mandatory or optional members, or Methods. The SDK has no general NodeSet2 importer. Generated standard model classes and XML value decoding do not import an arbitrary companion specification.

## Results and ownership

Reading an unknown node returns `Bad_NodeIdUnknown`. Wrong data types, missing references, and a namespace that never started are separate failures. To diagnose them, inspect operation results and browse the expected parent. Every public NodeId must resolve through the address space that claims it.

The application owns node lifetime. Remove Method bindings, Condition registrations, and external callbacks before deleting their nodes. `node.delete()` removes the node and its owned relationships according to the node API. It does not dispose of drivers or timers.

For a model created by `NodeInstantiator`, keep its result and call `deleteCreated()` to remove exactly the recorded additions. Unregistering a namespace makes its nodes inaccessible. Application storage and device resources still need their own cleanup.

## Examples and reference

- [Sample source: ServerSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ServerSnippets.java)

- [Managed namespace lifecycle](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/ManagedNamespaceWithLifecycle.java)
- [AddressSpace service contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/AddressSpace.java)
- [Example namespace](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleNamespace.java)

## Related pages

[Server SDK](Server) · [Data access](Server-Data-Access) · [Types and instantiation](Server-Types-and-Instantiation)
