<a id="alias-names"></a>

Alias Names associate stable application names with one or more target nodes. Servers publish aliases in categories; clients discover targets through the Part 17 FindAlias methods.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Start an AliasManager and choose categories

The standard model contains `Aliases`, `TagVariables`, `Topics`, and their FindAlias Method nodes. It does not activate alias behavior by itself. Construct `AliasManager(server, config)` and start it after the server starts. Use `AliasManagerConfig.builder()` to construct the configuration. Its nodeNamespaceIndex defaults to 1; choose the application namespace when generated nodes belong to your model. Shut it down before the server; if integrated into a server lifecycle participant, make that participant own this sequence.

The default configuration permits network searches, disables optional network mutation methods, and uses an in-memory version store. It is useful for a local example but does not satisfy cross-restart version persistence. Builder defaults are `InMemoryAliasVersionStore`, `ALLOW_FIND_DENY_MUTATE`, `AliasLimits.defaults()` (1,000 results, 512 pattern characters, 1,000 operations per call), `AliasTarget.DEFAULT_ORDERING`, `findAliasVerboseEnabled=false`, and `configurationEnabled=false`. Choose authorization, limits, optional methods, and a durable version store before production startup.

Use the standard categories or add application categories with `AliasCategoryConfig` and `addCategory`. Category configuration selects its NodeId, BrowseName, parent category, owning NodeManager, and alias NodeId allocation. `adoptCategory` attaches behavior to an existing compatible category. Keep node ownership explicit so shutdown/removal does not surprise other address-space components.

`TagVariables` and its descendants require Variable targets. `Topics` and its descendants require PublishedDataSetType instances or subtypes. The current programmatic mutation API accepts local targets and rejects remote targets with `Bad_NotSupported`, even though lookup can expose remote target references already present in the address space.

## Create and remove aliases

With a running manager and an existing local Variable, publish an alias as follows. The helper returns the created or existing alias NodeId. The `AliasTarget` second argument is serverUri; null selects the local server.

```java
static NodeId publishCounterAlias(AliasManager aliases, NodeId targetId) throws UaException {
  return aliases.addAlias(
      NodeIds.TagVariables,
      "Demo.Counter",
      List.of(new AliasTarget(targetId.expanded(), null, NodeIds.AliasFor)));
}
```

Repeated addition of the same association is idempotent. A name can have several targets; target ordering expresses preference and is configurable. The default orders local targets before remote ones and then sorts by each NodeId's parseable string form, so numeric 10 can sort before 9. Call `deleteAlias(categoryId, name, targets)` to remove selected target references. Passing null removes the alias from that category; the alias object is deleted only if no other category organizes it. Removing its last target reference deletes the alias from every organizing category, because a targetless alias is invalid.

Use `AliasFor` or a subtype as the target reference type. `Bad_InvalidArgument` covers empty names/targets, non-AliasFor reference types, and category/target NodeClass violations. `Bad_NodeIdUnknown` means a missing category/target; `Bad_NotSupported` means a remote mutation target; `Bad_NodeIdExists` means a collision; `Bad_InternalError` can mean version persistence failed. `deleteAlias` also returns `Bad_NotFound` for an unknown name and `Bad_InvalidArgument` for a non-null empty target list. A stopped manager throws `IllegalStateException`. The programmatic API is trusted application code and bypasses network authorization; keep it behind your own application boundary.

## Find and use targets

`FindAlias` takes a Part 4 Like pattern and a reference-type filter. A null NodeId filter means no restriction. Searching a category walks its nested categories; the address space is the source of truth rather than a separately maintained alias index. This helper calls the standard root Method and decodes its results.

```java
static List<AliasNameDataType> findAliases(OpcUaClient client, String pattern)
    throws UaException {
  var request =
      new CallMethodRequest(
          NodeIds.Aliases,
          NodeIds.Aliases_FindAlias,
          new Variant[] {new Variant(pattern), new Variant(NodeId.NULL_VALUE)});
  CallMethodResult[] results = client.call(List.of(request)).getResults();
  if (results == null || results.length != 1)
    throw new IllegalStateException("Missing method result");
  CallMethodResult result = results[0];
  if (!result.getStatusCode().isGood()) throw new UaException(result.getStatusCode());
  Variant[] outputs = result.getOutputArguments();
  if (outputs == null || outputs.length != 1)
    throw new IllegalStateException("Missing aliases output");
  List<AliasNameDataType> aliases = new ArrayList<>();
  if (outputs[0].value() == null) return aliases;
  if (!(outputs[0].value() instanceof ExtensionObject[] encoded)) {
    throw new IllegalStateException("Expected encoded AliasNameDataType array");
  }
  for (ExtensionObject entry : encoded) {
    Object decoded = entry.decode(client.getStaticEncodingContext());
    if (!(decoded instanceof AliasNameDataType alias)) {
      throw new IllegalStateException("Expected AliasNameDataType");
    }
    aliases.add(alias);
  }
  return aliases;
}
```

The local fixture adds `Demo.Counter`, searches with `Demo.%`, resolves its first local ExpandedNodeId using the client's namespace table, reads the Int32 target, and verifies removal. An unmatched pattern returns an empty list; a 513-character pattern exceeds the default limit and the helper throws `UaException` with `Bad_InvalidArgument`. Validate each target's server/namespace qualifiers before using it; remote targets require the correct remote connection. Alias names do not grant permission to read or write their targets.

The pattern is the OPC UA Like grammar, not Java regex or shell globbing. Reference-type filtering includes supported subtype relationships. `FindAliasVerbose`, when enabled/materialized, also identifies the category. Discover optional Method NodeIds; an example server's allocated NodeId is not portable. Bound result count and pattern size using `AliasLimits`. Too many matches fail with `Bad_ResponseTooLarge`; narrow the pattern. A limit error is not a complete result set, and FindAlias has no Browse-style continuation cursor to drain.

## Authorize searches and mutations

General server Method access control runs first. `AliasAuthorizationPolicy` then controls network find and mutation calls. Default search results are not filtered through Browse authorization. A user denied Browse may still learn alias/target identities unless the alias policy applies the intended visibility rule.

`checkFind` is called for the entry category, not again for each nested category. Use `includeResult` for per-alias filtering regardless of which ancestor the client searches. To allow network mutation, enable the mutation Methods and explicitly grant calls through `checkMutate`; both are required. Exposing the nodes alone does not authorize writes. Policy denial returns `Bad_UserAccessDenied`; mutation calls over the operation limit fail with `Bad_TooManyOperations`. Programmatic `findAlias` and `findAliasVerbose`, like programmatic mutation, bypass this network policy.

Network mutation validates call-wide shape before processing entries and returns per-entry ErrorCodes for individual failures. Entries may partially succeed. Inspect those codes as well as the Call result. Programmatic mutation instead fails fast and is not subject to the session policy.

## Persist versions and definitions

Clients can cache results against category `LastChange`. The root version must remain monotonic across restarts. Supply an `AliasVersionStore` that persists namespace-URI-qualified category IDs and VersionTime values durably. A store-load failure fails startup. A failed version save aborts the affected mutation before the new value/content becomes observable. Ancestor categories are updated when descendants change.

The version store persists versions only. Persist alias/category definitions, stable NodeIds, target references, and any policy metadata separately, and reconstruct them coherently at startup. Retain high-water versions if category NodeIds may be reused across restarts. The default memory store loses them when the process exits.

Out-of-band address-space edits do not automatically update LastChange; use the manager's mutation methods or explicit `touch` where appropriate. Preserve both directions of relationships used for ancestor/category traversal. Concurrent search and mutation have weak browse-like consistency rather than transactional snapshots.

## Lifecycle and cleanup

Manager startup rolls back its work on failure. Shutdown unbinds its handlers and removes its own materialized methods/fragment. Aliases and categories held by application NodeManagers remain under that application's ownership; manager-hosted nodes leave the address space with the manager. Coordinate node deletion with the owner and persist the corresponding definition changes. Clients create no long-lived alias-search resource beyond their ordinary connection.

## Examples and reference

- [AliasNamesExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/AliasNamesExample.java): runs against ExampleServer, whose AliasManager creates a MiloDemo category under TagVariables and enables FindAliasVerbose. The local original-main smoke observes both lookup forms and reads the first resolved target.

- [Runnable fixture: WikiFeatureAliasesTest](https://github.com/eclipse-milo/milo/blob/b18c5cf44fa07a691fce724f23948ff6bf3e13ad/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/test/aliases/WikiFeatureAliasesTest.java)

- [AliasManager lifecycle and mutation contracts](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/aliases/AliasManager.java)
- [Category configuration](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/aliases/AliasCategoryConfig.java)
- [Authorization and result filtering](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/aliases/AliasAuthorizationPolicy.java)
- [Persistent version store contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/aliases/AliasVersionStore.java)
- [Alias ownership and data flow](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/aliases/package-info.java)

## Related pages

[Reference](Reference) · [Server address space](Server-Address-Space) · [Client browsing](Client-Browsing) · [Server access control](Server-Access-Control)
