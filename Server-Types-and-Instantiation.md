<a id="server-types-and-instantiation"></a>

Create typed node trees from reusable declarations while controlling identity and cleanup.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Model prerequisites

Load or construct the ObjectType or VariableType and its declaration hierarchy first. Supertypes contribute inherited declarations. `HasModellingRule` distinguishes Mandatory, Optional, and placeholder members. A generated Java node class represents model attributes and references, not an application driver. This API does not import NodeSet2 XML.

The `nodes.instantiation` package is experimental for one minor release. `NodeFactory` and the legacy factory package remain available, with frozen behavior, during their deprecation period. Check the [1.2 migration guide](Release-Notes-1.2.0) before changing a persisted model.

## Request an instance

Obtain `NodeInstantiator` from `server.getNodeInstantiator()`. This fragment creates a FolderType Object under Objects. `nodeManager` belongs to a started managed namespace, and `folderId` and `folderName` use that namespace's registered index. Imports:

- `InstantiationRequest` and `InstantiationResult` from `org.eclipse.milo.opcua.sdk.server.nodes.instantiation`
- `UaObjectNode` from `org.eclipse.milo.opcua.sdk.server.nodes`
- `NodeIds` from `org.eclipse.milo.opcua.stack.core`
- `LocalizedText` from `org.eclipse.milo.opcua.stack.core.types.builtin`

<!-- snippet: snippets/ServerSnippets.java#instantiate -->
```java
InstantiationRequest<UaObjectNode> request =
    InstantiationRequest.of(UaObjectNode.class, NodeIds.FolderType)
        .nodeId(folderId)
        .browseName(folderName)
        .displayName(LocalizedText.english("Devices"))
        .parent(NodeIds.ObjectsFolder, NodeIds.Organizes)
        .target(nodeManager)
        .build();
InstantiationResult<UaObjectNode> result = server.getNodeInstantiator().instantiate(request);
```

The result's typed `root()` is already stored with its planned references, so clients can browse the folder and read its DisplayName. The default conflict policy rejects a conflicting NodeId.

Retain `result` and call `result.deleteCreated()` when this model instance is retired. The result owns only its recorded additions. It does not delete reused nodes or replacements installed later under the same identifiers.

## Select members and identities

| Requirement | Request API and responsibility |
| --- | --- |
| Include a specific optional | `includeOptional(BrowsePath)` takes a full QualifiedName path. Nested selection includes needed ancestors. |
| Include all optionals | `includeAllOptionals()` includes optional Methods too. Confirm the resulting public shape. |
| Exclude an optional subtree | `excludeOptional(BrowsePath)` prunes its subtree. Mandatory members cannot be omitted. |
| Pin an identity | `assignNodeId(path, id)` overrides strategy and default allocation. |
| Derive identities | `nodeIdStrategy(...)` receives root, occurrence path, and declaration. Produced IDs are collision-checked. |
| Realize placeholders | `expandPlaceholder(...)` describes concrete occurrences. `forPlaceholder(...)` creates an additional realization against an existing instance. Choose supported concrete subtypes for abstract declarations. |
| Configure behavior | `onNode(...)` attaches filters and initial state. `bindMethod(...)` installs Method handlers. |

Use `org.eclipse.milo.opcua.sdk.server.nodes.instantiation.BrowsePath`, not the deprecated factory class with the same name. Placeholder occurrences need concrete browse names and unique NodeIds. Milo does not guess them from device inventory. Inspect skipped declarations and diagnostics instead of assuming the whole type was realized.

Methods are copied by default. With shared realization, bind per Object through [MethodBindings](Server-Methods#shared-methods-and-lifetime). Include argument metadata and optional Methods deliberately.

## Planning, applying, and ownership

`describe(typeId)` returns a compiled structural model. `plan(request)` resolves selections, identities, collisions, and references without constructing nodes. `apply(plan)` materializes it, and `instantiate(request)` does both. Compilation reports structural problems as diagnostics instead of silently truncating inheritance.

Plans and cached models are snapshots. Coordinate model edits, and invalidate the model cache before expecting a changed declaration tree.

Hooks run inside instantiation's staged workflow. Put declarative identity and attribute choices in the request, and use hooks for behavior. Do not rely on rollback to undo arbitrary external side effects.

The result reports diagnostics and the storage guarantee achieved. Built-in managers support atomic storage primitives. Custom managers using emulated primitives give best-effort behavior and require appropriate writer coordination.

Keep application resources, Method binding lifetimes, and Condition registrations outside node-storage ownership. Stop those users before `deleteCreated()`. Cleanup and rollback check object identity, so they preserve later replacement nodes. They do not terminate application threads.

## Migrating NodeFactory users

Audit every persisted root and member NodeId before switching. The new default derivation escapes backslashes, slashes, and colons in names and String roots. It marks non-String roots and String roots that mimic type markers. These rules can change descendant identities even when the root is unchanged.

`legacyPathStrings()` preserves the old unescaped path-string formula for unpinned, default-derived members. Handle existing pinned identities with `assignNodeId(...)` or a deliberate strategy.

The new engine copies `MinimumSamplingInterval`, `Historizing`, `AccessLevelEx`, `RolePermissions`, `UserRolePermissions`, and `AccessRestrictions` from declarations. In several paths, the legacy factory left these unset or unrestricted. An existing declaration can therefore change instance sampling or access behavior after migration. Re-test Reads, Writes, Calls, Browse, and subscriptions for every intended role and channel policy.

Replace post-creation identity changes with request identity and parent placement. Replace optional callbacks with path selection, and post-creation deletion with request-time exclusion. Compare optional Method shape and placeholder realization, not just the root's class. Retain the new result and clean up with `deleteCreated()` instead of guessing which nodes were created. Migrate a test model first, and verify client browsing, calls, persisted identifiers, and cleanup. The [1.2 migration guide](Release-Notes-1.2.0#legacy-node-factories) records additional behavior changes.

## Examples and reference

- [Sample source: ServerSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ServerSnippets.java)

- [Instantiation implementation and contributor notes](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/docs/features/node-instantiation-migration.md)
- [Instantiation contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/nodes/instantiation/package-info.java)
- [Request builder](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/nodes/instantiation/InstantiationRequest.java)
- [Result ownership](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/nodes/instantiation/InstantiationResult.java)

## Related pages

[Server SDK](Server) · [Address space](Server-Address-Space) · [Events](Server-Events)
