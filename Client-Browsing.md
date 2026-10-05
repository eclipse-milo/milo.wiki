<a id="browsing"></a>

Use references to discover nodes, and browse paths to locate a known model member. Start from a connected client and a known NodeId such as `NodeIds.ObjectsFolder`.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Browse with AddressSpace and UaNode

`client.getAddressSpace().browse(nodeId)` returns `ReferenceDescription` entries. `getNode(nodeId).browse()` does the same from a node wrapper. Both collect continuation pages.

When a Browse or BrowseNext operation returns a non-Good status, the helpers stop and return the references collected so far. An unknown starting node can therefore yield an empty list without an exception. Use `client.browse(...)` and `browseNext(...)` when completeness or per-node status matters.

`browseNodes()` also builds client-side wrappers, which can require additional service reads. It logs and omits references whose wrapper creation fails. Use reference descriptions when names and NodeIds are sufficient.

Depending on the result mask, a reference supplies direction, reference type, BrowseName, DisplayName, NodeClass, target ExpandedNodeId, and type definition. BrowseName is namespace-qualified. DisplayName is localized presentation text, not a durable key. A target may be remote or use a namespace URI. Resolve an `ExpandedNodeId` with the client's namespace and server context instead of discarding those qualifiers.

The default browse options follow forward hierarchical references, including subtypes. `BrowseOptions` selects direction, reference type, subtype inclusion, node-class mask, result mask, and maximum references per node. This helper requests properties of the standard Server Object, one reference per response page. The returned list includes all pages.

<!-- snippet: snippets/ClientSnippets.java#browse -->
```java
static List<ReferenceDescription> browseProperties(OpcUaClient client) throws UaException {
  AddressSpace.BrowseOptions options =
      AddressSpace.BrowseOptions.builder()
          .setReferenceType(NodeIds.HasProperty)
          .setIncludeSubtypes(true)
          .setMaxReferencesPerNode(uint(1))
          .build();
  return client.getAddressSpace().getNode(NodeIds.Server).browse(options);
}
```

## Own continuation points at the service level

Use `client.browse(view, maxReferencesPerNode, descriptions)` when you need page-by-page control. Validate the service response and each `BrowseResult.statusCode`, then read its references and opaque `continuationPoint`. A successful result with no references can still carry a nonempty continuation point, so do not ignore it.

Pass outstanding points to `client.browseNext(false, points)` and repeat until each point is empty. In a batch, track each starting node separately. A response can replace a point, so keep the latest one instead of reusing the original indefinitely.

Continuation points consume server resources and belong to a Session. Do not persist them or transfer them to another client. If traversal stops early, call `browseNext(true, points)` in cleanup and inspect the release service result. BrowseNext release responses do not provide ordinary per-node browse data.

After `Bad_ContinuationPointInvalid`, restart the affected browse if appropriate and deduplicate already processed results. Limit traversal depth, total references, and concurrent points. The address space is a graph, so recursive traversal needs a visited set.

## Translate a browse path

Build a `BrowsePath` from a starting NodeId and a `RelativePath`. Each `RelativePathElement` specifies the reference type, forward or inverse direction, subtype inclusion, and namespace-qualified target BrowseName. Submit paths with `client.translateBrowsePaths(...)` or its async counterpart.

For example, from `NodeIds.Server`, a forward `HasProperty` step to namespace-zero BrowseName `NamespaceArray` locates `NodeIds.Server_NamespaceArray`. A nonexistent BrowseName produces `Bad_NoMatch`.

Inspect every `BrowsePathResult` and its targets. A path can resolve to multiple targets or only partly. `remainingPathIndex` indicates an unresolved suffix, and the maximum UInt32 sentinel means the whole path resolved. Check it before treating a target as the final node.

Qualified names for vendor nodes require the server's current namespace indexes. Translation follows references and BrowseNames, not a slash-separated NodeId string.

## Errors and ownership

An unknown starting node, inaccessible node, or unsupported view can fail one operation while another succeeds. Blocking helpers throw `UaException` for service and helper failures, and async helpers complete exceptionally. Unlike the AddressSpace helpers, which can return partial or empty lists, the raw response APIs retain per-operation statuses and give explicit cursor control.

High-level service calls set `ReturnDiagnostics=0`. To request DiagnosticInfos, build a request with a `RequestHeader` diagnostics mask and use `sendRequest(...)` or `sendRequestAsync(...)`. A server may still omit diagnostics.

AddressSpace node wrappers are client cache entries, not server resources. Continuation points from explicit service calls remain your responsibility.

## Examples and reference

- [BrowseExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/BrowseExample.java): Browse raw references on the local ExampleServer.
- [BrowseNodeExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/BrowseNodeExample.java): Browse using client node wrappers.
- [TranslateBrowsePathExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/TranslateBrowsePathExample.java): Translate a modeled browse path to its NodeId.

- [Sample source: ClientSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ClientSnippets.java)

- [AddressSpace and browse options](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/AddressSpace.java)
- [Browse and TranslateBrowsePaths APIs](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java)
- [BrowseHelper paging](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/BrowseHelper.java)

## Related pages

[Client SDK](Client) · [Client nodes](Client-Nodes) · [OPC UA concepts](OPC-UA-Concepts)
