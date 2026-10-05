<a id="client-nodes"></a>

`AddressSpace` creates client-side node wrappers and generated model types. A wrapper represents a remote node. Constructing one does not create a node on the server.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Find and create wrappers

Use `client.getAddressSpace().getNode(nodeId)` when the NodeClass is not known. Use `getObjectNode(...)` or `getVariableNode(...)` when it is. The helpers read required attributes and type information, consult the node cache and type managers, and choose a wrapper. A wrong class or missing node fails the lookup. Overloads accepting a type-definition NodeId are useful when you already know it.

A cached lookup returns the same wrapper instance to other callers. By default, ordinary cache entries expire two minutes after being written and are bounded to 16,384 entries. Canonicalized entries have separate retention.

Standard model wrappers such as `ServerTypeNode` give named access to model members and properties. `getServerNode()` is a convenient entry point. Register a custom generated type with the appropriate client type manager before expecting its specialized wrapper. A Java cast does not discover a type definition or register a model.

Properties are referenced Variable nodes, not Java fields on the remote object. Generated property helpers can locate and read those nodes. Their exact return types and remote behavior come from the generated API. Distinguish them from basic cached attribute getters such as `getDisplayName()`.

## Cached attributes versus remote operations

| Operation on a wrapper | Effect |
| --- | --- |
| Basic attribute `getXxx()` / `setXxx(...)` | Read or change the local cached attribute. A setter alone does not write remotely. |
| `readXxx()` / `writeXxx(...)` | Perform a remote call. Typed attribute reads and successful attribute writes also update cached attributes. Generated property writes do not refresh their property cache. `UaVariableNode.readValue()` caches the returned DataValue even when its status is Bad. Generated model-property readers return payloads and discard status, so use `readAttribute(...)` or the property node's `readValue()` when quality matters. |
| `readAttribute(...)` / `writeAttribute(...)` | Return a `DataValue` or `StatusCode` for explicit status handling. |
| `refresh(attributes)` | Read selected attributes and refresh eligible local cached values. Inspect the returned DataValues. |
| `synchronize(attributes)` | Write selected local values to the server. Inspect every returned StatusCode. |

This helper deliberately stages an Int32 value locally, writes that one attribute, and refreshes it. The caller supplies a connected client and a writable Int32 Variable. The helper mutates a shared cached wrapper, so coordinate concurrent callers before staging or synchronizing values.

<!-- snippet: snippets/ClientSnippets.java#node -->
```java
static void synchronizeValue(OpcUaClient client, NodeId nodeId, int value) throws UaException {
  UaVariableNode node = client.getAddressSpace().getVariableNode(nodeId);

  // Stage the value in the local cache, then write it to the server.
  node.setValue(new Variant(value));
  StatusCode writeStatus = node.synchronize(EnumSet.of(AttributeId.Value)).get(0);
  if (!writeStatus.isGood()) {
    throw new UaException(writeStatus);
  }

  // Read the value back so the cache holds what the server stored.
  DataValue refreshed = node.refresh(EnumSet.of(AttributeId.Value)).get(0);
  if (!refreshed.statusCode().isGood()) {
    throw new UaException(refreshed.statusCode());
  }
}
```

The remote value changes only after synchronization. A later local setter alone leaves the server value unchanged.

## Refresh and invalidation

At this baseline, `UaNode.refreshAsync(Set)` reads every requested attribute but updates the local cache for only the first result. Recheck this on upgrade. When you need a refreshed wrapper, refresh one attribute at a time, as the example does.

Inspect each returned status. Unlike `readValue()`, `refresh` does not cache a Bad result. `synchronize` likewise returns operation statuses, so a normal return does not prove every write succeeded.

`node.invalidate()` removes the node's cache entry so a later AddressSpace lookup can obtain a new wrapper. It does not delete the remote node or change other Java references that still point to the old wrapper. A canonicalized node stays in the cache until explicitly invalidated. Use `canonicalize()` only when stable wrapper identity is useful, and account for memory retention.

Session reconnection does not clear the node cache. Invalidate wrappers whose namespace mapping or model assumptions changed before looking them up again.

Cached attributes and model wrappers are not live subscriptions. Server configuration changes, permission changes, or reconnection can invalidate application assumptions. Refresh model metadata when necessary and use [Subscriptions](Client-Subscriptions) for live values. Persist stable namespace URIs and identifiers rather than wrappers or session-specific namespace indexes.

## Errors and ownership

Typed writers handle status differently.

- `UaVariableNode.writeValue(...)` and its attribute writers reject Bad status but accept Uncertain and update the cache.
- Common `UaNode` attribute writers and most generated model-property writers reject any non-Good status with `UaException`.
- At this baseline, 23 generated multiline-signature writers still discard status, including `ServerDiagnosticsTypeNode.writeServerDiagnosticsSummary(...)`. Inspect the async writer's returned status instead.

Async attribute and property writers, individual attribute helpers, and synchronization expose statuses directly. Choose the API by how much result detail you need. A multi-attribute synchronization may partially succeed and has no transactional rollback.

The client owns its address-space cache. The application owns any retained wrappers and decides when to invalidate or release them. Node wrappers have no separate network connection to close. Shut down the parent client when its work is finished.

## Examples and reference

- [ReadNodeExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReadNodeExample.java): Read standard model wrappers against the local ExampleServer.

- [Sample source: ClientSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ClientSnippets.java)

- [AddressSpace](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/AddressSpace.java)
- [UaNode refresh, synchronize, cache lifecycle](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/nodes/UaNode.java)
- [UaVariableNode cached and remote values](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/nodes/UaVariableNode.java)

## Related pages

[Client SDK](Client) · [Browsing](Client-Browsing) · [Reading](Client-Reading) · [Writing](Client-Writing)
