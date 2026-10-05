<a id="server-historical-access"></a>

Implement historical service semantics on top of application-owned storage.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## What the SDK supplies

The SDK supplies HistoryRead/HistoryUpdate message types, service dispatch, and address-space hooks. It does not include a historian. The default `AddressSpace.historyRead(...)` and `historyUpdate(...)` return `Bad_HistoryOperationUnsupported` for every operation. Setting `Historizing=true` or a history access bit does not create storage or enable request modes.

Start with a registered address space and a storage contract: which nodes record values/events, retention, ordering, timestamps, quality, supported read modes, and whether history can change. Advertise only capabilities the provider implements. Do not confuse current Value sampling with durable history collection; the application decides when and how to store samples.

## Choose and implement request modes

The HistoryRead hook receives `HistoryReadContext`, decoded `HistoryReadDetails`, requested timestamps, and a list of `HistoryReadValueId`s. Return one `HistoryReadResult` per operation in order, with an operation status and the body for the requested function. [OPC 10000-11 §6.5.1](https://reference.opcfoundation.org/specs/OPC-10000-11/6.5.1) defines these mappings:

| Requested function | Result body |
| --- | --- |
| Raw, processed, or at-time data | `HistoryData` |
| Modified data | `HistoryModifiedData` |
| Events | `HistoryEvent` |
| Modified events (`ReadEventDetails2` with `readModified=true`) | `HistoryModifiedEvent` |
| Annotations (`ReadAnnotationDataDetails`) | `Annotation` |

Define time-bound handling, forward/reverse ordering, bounds, equal timestamps, page size, and IndexRange support before accepting a mode. Keep the stored status and source timestamp; a Good history operation can contain a bad historical sample. Do not turn a recorded `Bad_SensorFailure` into Good because the database read succeeded.

Data reads require Source, Server, or Both timestamps. `TimestampsToReturn.Neither` is invalid and requires `Bad_TimestampsToReturnInvalid`; event reads ignore this parameter. Milo's default dispatch rejects only a missing timestamp setting and passes `Neither` to the provider. A per-operation error from the namespace hook does not provide that required service result; validate it at the service boundary. See [timestamp rules](https://reference.opcfoundation.org/specs/OPC-10000-11/4.5) and [HistoryRead service results](https://reference.opcfoundation.org/specs/OPC-10000-4/5.11.3.3).

Return the timestamps the client selected. Milo passes the provider's encoded history body through unchanged, so the provider applies `TimestampsToReturn`. If storage cannot supply a requested timestamp, for example a Server or Both request when only source timestamps are stored, return `Bad_TimestampNotSupported` for the operation or request instead of inventing one. See [OPC 10000-11 §4.5](https://reference.opcfoundation.org/specs/OPC-10000-11/4.5) and [§6.5.3.2](https://reference.opcfoundation.org/specs/OPC-10000-11/6.5.3.2).

Ignore `HistoryReadValueId.dataEncoding`. The parameter is no longer used; clients supply null or empty and servers ignore it, as specified by [OPC 10000-4 §5.11.3.2](https://reference.opcfoundation.org/specs/OPC-10000-4/5.11.3.2).

HistoryUpdate receives decoded update details. Implement only explicitly supported insert/replace/update/delete/event operations, including authorization and per-operation outcomes. Distinguish unsupported modes from missing nodes, invalid parameters, absent data, and storage failures. A transactional database policy is application work; a Good service header does not make every update succeed.

## Continuation points and the release limitation

For paged reads, return an opaque ByteString continuation point when more results remain. Bind it to the requesting Session and query, validate each use, and bound count and memory/storage resources. Keep it valid until consumed, explicitly released, reclaimed for a new request, or its Session closes. Do not invalidate it merely because it is idle. You may close an idle database cursor only if the token can still resume the query. Return `Bad_ContinuationPointInvalid` for unknown, reclaimed, mismatched, or already released tokens. Release provider resources at shutdown. Do not expose a database cursor or trusted offset directly to clients.

Milo advertises `OpcUaServerConfigLimits.getMaxHistoryContinuationPoints()` as `ServerCapabilities.MaxHistoryContinuationPoints`, a per-Session limit that defaults to 250. To change it, override that method in the limits supplied through `OpcUaServerConfigBuilder.setLimits(...)`. The provider must enforce a consistent per-Session limit, plus any global bound needed for memory.

When a new request needs capacity, reclaim the oldest continuation point from that Session's prior requests, as required by [HistoryRead](https://reference.opcfoundation.org/specs/OPC-10000-4/5.11.3.2). Later use of the reclaimed token returns `Bad_ContinuationPointInvalid`. Protect points created for the current response; after the request uses the per-Session maximum, return `Bad_NoContinuationPoints` for remaining operations. A separate global resource bound may refuse a new allocation when that Session has nothing to reclaim. Continuing a previously halted read must not return `Bad_NoContinuationPoints`; reuse its supplied point's capacity. See [OPC 10000-4 §7.9](https://reference.opcfoundation.org/specs/OPC-10000-4/7.9).

## Enforce history checks at the service boundary

At this source baseline, `DefaultAttributeServiceSet` does not forward `HistoryReadRequest.releaseContinuationPoints` into `AddressSpace.historyRead(...)`, and `HistoryReadContext` has no release flag. A namespace override cannot distinguish a continuation read from an explicit release. If exposing continuation points, handle release at the full `AttributeServiceSet` request boundary.

After constructing the server, use `server.addServiceSet(path, attributeServiceSet)` before startup. Normalize the path with `EndpointUtil.getPath(endpoint.getEndpointUrl())`, as the dispatcher does. This replaces all four attribute services (Read, Write, HistoryRead, and HistoryUpdate) on that path; inherit their defaults unless intentionally replacing them.

Alternatively, override `ServiceSets.createAttributeServiceSet(OpcUaServer)` and pass the factory to `OpcUaServer(config, transportFactory, serviceSets)`. Factories run before standard type initialization, the Session and access-control managers, and the two server namespaces. Do not create namespaces or use server managers there. Retain the service returned by the factory, then supply its provider namespace after server construction and before startup. Early namespace registration can take index 1, which is reserved for the server's ApplicationUri. The fixture's `RawHistoryService` constructs its namespace, so use the post-construction installation path for that class.

Preserve Session lookup, diagnostics, routing, and applicable service checks. Do not silently consume another page on a release request.

Milo advertises `MaxNodesPerHistoryReadData`, `MaxNodesPerHistoryReadEvents`, `MaxNodesPerHistoryUpdateData`, and `MaxNodesPerHistoryUpdateEvents` from `OpcUaServerConfigLimits`, each defaulting to 250 operations. Its default dispatch instead checks HistoryRead against `MaxNodesPerRead` and HistoryUpdate against `MaxNodesPerWrite`, each defaulting to 10,000. A provider relying on the advertised history limits must enforce them at the service boundary to return `Bad_TooManyOperations` for the request. A namespace hook returns operation results, not the service result. Alternatively, configure the advertised history limits and corresponding Read/Write limits consistently. See [OperationLimitsType](https://reference.opcfoundation.org/specs/OPC-10000-5/6.3.11).

The [client historical-access example](Client-Historical-Access) releases unfinished reads. A server that only implements the namespace hook must not claim that workflow is supported without resolving the request-boundary limitation.

## A bounded local provider example

The local fixture uses a `RawHistoryNamespace` for ordinary reads and a `RawHistoryService` for explicit releases. The service delegates non-release requests to `super.onHistoryRead`, preserving Session lookup, the `MaxNodesPerRead` check, the missing-timestamp check, namespace routing, diagnostics, and counters. The displayed release branch repeats Session lookup, the empty-request, `MaxNodesPerRead`, and missing-timestamp checks, validates Session-bound tokens, and accounts for service success or failure. It does not add the history-specific operation limits or a service-level rejection of `Neither`. The namespace accepts only the Both-timestamp query described below. Its registry owns only this provider's tokens; applications with several history providers need an explicit release dispatcher for all their registries.

Install the namespace and service before starting the server. This helper uses `OpcUaServer` from `org.eclipse.milo.opcua.sdk.server` and `EndpointUtil` from `org.eclipse.milo.opcua.stack.core.util`; the nested `RawHistoryService` and `RawHistoryNamespace` implementations and startup/teardown are in the linked fixture.

```java
static RawHistoryService installHistoryProvider(OpcUaServer server) {
  var history = new RawHistoryService(server);
  server.addLifecycleParticipant(history.namespace);
  server.getConfig().getEndpoints().stream()
      .map(endpoint -> EndpointUtil.getPath(endpoint.getEndpointUrl()))
      .filter(path -> !path.endsWith("/discovery"))
      .distinct()
      .forEach(path -> server.addServiceSet(path, history));
  return history;
}
```

The override below runs inside `RawHistoryService`, which extends `DefaultAttributeServiceSet` and owns `server` and `namespace` fields. It also declares a test-only `volatile int releaseCount` field. Its increment is not atomic; remove that counter from a production service or use atomic updates for concurrent accounting. The namespace's synchronized `release` checks both node identity and Session ownership before removing a cursor. Unknown, cross-Session, and already released tokens return `Bad_ContinuationPointInvalid` without consuming another Session's cursor.

The override requires these imports:

- `OpcUaServer`, `Session`, and `DiagnosticsContext` from `org.eclipse.milo.opcua.sdk.server`.
- `DefaultAttributeServiceSet` from `org.eclipse.milo.opcua.sdk.server.servicesets.impl`.
- `ServiceRequestContext` from `org.eclipse.milo.opcua.stack.transport.server`.
- `HistoryReadRequest`, `HistoryReadResponse`, `HistoryReadValueId`, and `HistoryReadResult` from `org.eclipse.milo.opcua.stack.core.types.structured`.
- `UaException` and `StatusCodes` from `org.eclipse.milo.opcua.stack.core`.

```java
@Override
public HistoryReadResponse onHistoryRead(
    ServiceRequestContext context, HistoryReadRequest request) throws UaException {
  if (!request.getReleaseContinuationPoints()) {
    return super.onHistoryRead(context, request);
  }
  Session session = server.getSessionManager().getSession(context, request.getRequestHeader());
  try {
    HistoryReadValueId[] nodes = request.getNodesToRead();
    if (nodes == null || nodes.length == 0) throw new UaException(StatusCodes.Bad_NothingToDo);
    if (nodes.length > server.getConfig().getLimits().getMaxNodesPerRead().longValue()) {
      throw new UaException(StatusCodes.Bad_TooManyOperations);
    }
    if (request.getTimestampsToReturn() == null) {
      throw new UaException(StatusCodes.Bad_TimestampsToReturnInvalid);
    }
    var diagnostics = new DiagnosticsContext<HistoryReadValueId>();
    HistoryReadResult[] results = new HistoryReadResult[nodes.length];
    for (int i = 0; i < nodes.length; i++) {
      results[i] = namespace.release(session, nodes[i]);
      if (results[i].getStatusCode().isGood()) releaseCount++;
    }
    return new HistoryReadResponse(
        createResponseHeader(request), results, diagnostics.getDiagnosticInfos(nodes));
  } catch (UaException failure) {
    session.getSessionDiagnostics().getHistoryReadCount().incrementErrorCount();
    session.getSessionDiagnostics().getTotalRequestCount().incrementErrorCount();
    throw failure;
  } finally {
    session.getSessionDiagnostics().getHistoryReadCount().incrementTotalCount();
    session.getSessionDiagnostics().getTotalRequestCount().incrementTotalCount();
  }
}
```

The namespace accepts raw/unmodified reads with no bounds, `TimestampsToReturn.Both`, two-value pages, and one known node. Its fixed January 1, 2026 interval contains three values, including a stored `Bad_SensorFailure`. A separate empty interval returns `Good_NoData` with no body. Other query shapes return `Bad_HistoryOperationUnsupported`. Its eight-cursor cap is a server-wide test bound, shared by all Sessions, rather than enforcement of the advertised default of 250 per Session. At capacity, it reclaims the requester's oldest available cursor from a prior request. It protects points supplied or created in the current request and does not reclaim another Session's points. A request with nothing reclaimable receives `Bad_NoContinuationPoints` for a new allocation. The provider ignores DataEncoding and has no history authorization policy or storage backend.

The tests cover complete paging, early release on an endpoint with no path, cross-Session and released tokens, and an empty body. A nonempty DataEncoding leaves ordinary pages, continuation, and the empty result unchanged. Capacity assertions check oldest-token reclamation and invalidation, protection of points returned in one response, refusal of another Session at the global bound, and recovery after release. They do not establish enforcement of the advertised per-Session limit. The tests also check another namespace's response/diagnostic routing, normal and release request limits and counters, and cursor cleanup after Session close. The namespace removes its listener and clears remaining state during server-owned shutdown.

Use the service/namespace separation when integrating a provider, then add tests for every mode and external storage failure your application accepts. Successful local execution establishes these SDK service paths, not compatibility with an external historian or vendor server. A production provider needs retention, concurrent query/update behavior, consistent snapshot semantics, crash recovery, Session cleanup, and database-specific resource handling.

## Access checks, errors, and cleanup

Milo's default HistoryRead and HistoryUpdate dispatch does not consult the `AccessController`. It enforces no HistoryRead or HistoryWrite access level, UserAccessLevel, role permission, or AccessRestrictions. Each provider must check them for the request's Session. Enforce access at the provider/service boundary using the request's current Session and intended history operation, even when continuation state already exists. Recheck changes that should revoke a running query. History-read and history-write capability bits describe support; they do not replace a policy.

Inspect both service-level failure and each operation result. Empty data, unsupported mode, invalid cursor, denied history, and unavailable storage should not all collapse to the same Good/empty response. Preserve diagnostics that help operators without exposing SQL, credentials, or other users' data.

Own database pools, statement/cursor lifetimes, backing-resource maintenance, and Session listeners in the provider lifecycle. Idle-resource cleanup must preserve valid continuation tokens. Register a `SessionListener` with `server.getSessionManager().addSessionListener(...)` and release that Session's state in `onSessionClosed(Session)`. Callbacks are asynchronous and can be skipped during shutdown; also check `Session.isClosed()` before allocating state and clear all state in provider shutdown. Remove the listener with `removeSessionListener(...)`. Stop accepting work, settle/cancel pending operations, release all cursor state, remove listeners, and close owned storage resources during shutdown. Do not rely on a disconnected client to release its cursors.

## Examples and reference

- [Runnable history provider and client fixtures](https://github.com/eclipse-milo/milo/blob/c69af6a9b125fe4b2cad86a3272c307eee4db6cd/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiClientHistoryTest.java)
- [ServiceSets installation contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/ServiceSets.java)
- [Asynchronous Session listener contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/SessionListener.java)
- [History hook defaults](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/AddressSpace.java)
- [Full service dispatch and release boundary](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/servicesets/impl/DefaultAttributeServiceSet.java)
- [Attribute service extension contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/servicesets/AttributeServiceSet.java)

## Related pages

[Server SDK](Server) · [Client historical access](Client-Historical-Access) · [Capabilities and limitations](Capabilities-and-Limitations)
