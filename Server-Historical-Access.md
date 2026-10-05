<a id="server-historical-access"></a>

Implement historical service semantics on top of application-owned storage.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## What the SDK supplies

The SDK supplies HistoryRead and HistoryUpdate message types, service dispatch, and address-space hooks. It does not include a historian. The default `AddressSpace.historyRead(...)` and `historyUpdate(...)` return `Bad_HistoryOperationUnsupported` for every operation. Setting `Historizing=true` or a history access bit does not create storage or enable request modes.

Start with a registered address space and a storage contract that defines:

- which nodes record values or events
- retention
- ordering, timestamps, and quality
- supported read modes
- whether history can change

Advertise only capabilities the provider implements. Sampling the current Value is not durable history collection. The application decides when and how to store samples.

## Choose and implement request modes

The HistoryRead hook receives `HistoryReadContext`, decoded `HistoryReadDetails`, requested timestamps, and a list of `HistoryReadValueId`s. Return one `HistoryReadResult` per operation, in order. Each carries an operation status and the body for the requested function. [OPC 10000-11 §6.5.1](https://reference.opcfoundation.org/specs/OPC-10000-11/6.5.1) defines which body each function returns.

| Requested function | Result body |
| --- | --- |
| Raw, processed, or at-time data | `HistoryData` |
| Modified data | `HistoryModifiedData` |
| Events | `HistoryEvent` |
| Modified events (`ReadEventDetails2` with `readModified=true`) | `HistoryModifiedEvent` |
| Annotations (`ReadAnnotationDataDetails`) | `Annotation` |

Before accepting a mode, define its time-bound handling, forward and reverse ordering, bounds, equal timestamps, page size, and IndexRange support. Keep the stored status and source timestamp. A Good history operation can contain a bad historical sample. Do not turn a recorded `Bad_SensorFailure` into Good because the database read succeeded.

Data reads require Source, Server, or Both timestamps. `TimestampsToReturn.Neither` is invalid and requires `Bad_TimestampsToReturnInvalid`. Event reads ignore this parameter. Milo's default dispatch rejects only a missing timestamp setting and passes `Neither` to the provider. A per-operation error from the namespace hook cannot supply that required service result, so validate the timestamp setting at the service boundary. See [timestamp rules](https://reference.opcfoundation.org/specs/OPC-10000-11/4.5) and [HistoryRead service results](https://reference.opcfoundation.org/specs/OPC-10000-4/5.11.3.3).

Return the timestamps the client selected. Milo passes the provider's encoded history body through unchanged, so the provider applies `TimestampsToReturn`. If storage cannot supply a requested timestamp, return `Bad_TimestampNotSupported` for the operation or request instead of inventing one. For example, storage may keep only source timestamps when the client asks for Server or Both. See [OPC 10000-11 §4.5](https://reference.opcfoundation.org/specs/OPC-10000-11/4.5) and [§6.5.3.2](https://reference.opcfoundation.org/specs/OPC-10000-11/6.5.3.2).

Ignore `HistoryReadValueId.dataEncoding`. [OPC 10000-4 §5.11.3.2](https://reference.opcfoundation.org/specs/OPC-10000-4/5.11.3.2) marks the parameter as no longer used. Clients supply null or empty, and servers ignore it.

HistoryUpdate receives decoded update details. Implement only the insert, replace, update, delete, and event operations you support, including authorization and per-operation outcomes. Distinguish unsupported modes from missing nodes, invalid parameters, absent data, and storage failures. Transactional database policy is application work. A Good service header does not mean every update succeeded.

## Continuation points and the release limitation

For paged reads, return an opaque ByteString continuation point when more results remain. Bind it to the requesting Session and query, and validate each use. Bound the number of points and the memory and storage they hold. Do not expose a database cursor or trusted offset directly to clients.

Keep a point valid until it is consumed, explicitly released, or reclaimed for a new request, or until its Session closes. Do not invalidate it just because it is idle. You may close an idle database cursor only if the token can still resume the query. Return `Bad_ContinuationPointInvalid` for unknown, reclaimed, mismatched, or already released tokens.

Milo advertises `OpcUaServerConfigLimits.getMaxHistoryContinuationPoints()` as `ServerCapabilities.MaxHistoryContinuationPoints`, a per-Session limit that defaults to 250. To change it, override that method in the limits passed to `OpcUaServerConfigBuilder.setLimits(...)`. The provider must enforce a consistent per-Session limit, plus any global bound needed for memory.

When a new request needs capacity, reclaim the oldest continuation point from that Session's prior requests, as [HistoryRead](https://reference.opcfoundation.org/specs/OPC-10000-4/5.11.3.2) requires. Later use of the reclaimed token returns `Bad_ContinuationPointInvalid`. Never reclaim points created for the current response. Once the request uses the per-Session maximum, return `Bad_NoContinuationPoints` for remaining operations. A separate global resource bound may refuse a new allocation when the Session has nothing to reclaim.

Continuing a previously halted read must not return `Bad_NoContinuationPoints`. Reuse the capacity of the point it supplies. See [OPC 10000-4 §7.9](https://reference.opcfoundation.org/specs/OPC-10000-4/7.9).

## Enforce history checks at the service boundary

At this source baseline, `DefaultAttributeServiceSet` does not forward `HistoryReadRequest.releaseContinuationPoints` to `AddressSpace.historyRead(...)`, and `HistoryReadContext` has no release flag. A namespace override cannot tell a continuation read from an explicit release. If you expose continuation points, handle release at the full `AttributeServiceSet` request boundary.

Install a custom `AttributeServiceSet` with `server.addServiceSet(path, attributeServiceSet)` after constructing the server and before startup. Normalize the path with `EndpointUtil.getPath(endpoint.getEndpointUrl())`, as the dispatcher does. The call replaces all four attribute services (Read, Write, HistoryRead, and HistoryUpdate) on that path. Inherit their defaults unless you intend to replace them.

Alternatively, override `ServiceSets.createAttributeServiceSet(OpcUaServer)` and pass the factory to `OpcUaServer(config, transportFactory, serviceSets)`. Factories run before standard type initialization and before the Session manager, access-control manager, and two server namespaces exist. Do not create namespaces or use server managers there. Keep the service the factory returns, then supply its provider namespace after server construction and before startup. Registering a namespace early can take index 1, which is reserved for the server's ApplicationUri. The fixture's `RawHistoryService` constructs its namespace, so install that class with `addServiceSet(...)` after server construction.

Either way, preserve Session lookup, diagnostics, routing, and applicable service checks. A release request must not silently consume another page.

Milo advertises `MaxNodesPerHistoryReadData`, `MaxNodesPerHistoryReadEvents`, `MaxNodesPerHistoryUpdateData`, and `MaxNodesPerHistoryUpdateEvents` from `OpcUaServerConfigLimits`. Each defaults to 250 operations. The default dispatch does not check them. It checks HistoryRead against `MaxNodesPerRead` and HistoryUpdate against `MaxNodesPerWrite`, each defaulting to 10,000.

A provider relying on the advertised history limits must enforce them at the service boundary to return `Bad_TooManyOperations` for the request. Alternatively, configure the advertised history limits and the matching Read and Write limits consistently. See [OperationLimitsType](https://reference.opcfoundation.org/specs/OPC-10000-5/6.3.11).

The [client historical-access example](Client-Historical-Access) releases unfinished reads. A server that implements only the namespace hook must not claim to support that workflow.

## A bounded local provider example

In the local fixture, `RawHistoryNamespace` serves ordinary reads and `RawHistoryService` handles explicit releases. For other requests the service calls `super.onHistoryRead`, which keeps Session lookup, the `MaxNodesPerRead` and missing-timestamp checks, namespace routing, diagnostics, and counters.

The release branch below repeats Session lookup and the empty-request, `MaxNodesPerRead`, and missing-timestamp checks. It validates Session-bound tokens and counts service success or failure. It does not add the history-specific operation limits or reject `Neither` at the service level. The namespace's registry holds only this provider's tokens. An application with several history providers needs an explicit release dispatcher for all their registries.

Install the namespace and service before starting the server. The helper uses `OpcUaServer` from `org.eclipse.milo.opcua.sdk.server` and `EndpointUtil` from `org.eclipse.milo.opcua.stack.core.util`. The nested `RawHistoryService` and `RawHistoryNamespace` implementations, plus startup and teardown, are in the linked fixture.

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

The override below belongs to `RawHistoryService`, which extends `DefaultAttributeServiceSet` and holds `server` and `namespace` fields. The namespace's synchronized `release` checks node identity and Session ownership before removing a cursor. Unknown, cross-Session, and already released tokens return `Bad_ContinuationPointInvalid` without consuming another Session's cursor.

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
    if (nodes == null || nodes.length == 0) {
      throw new UaException(StatusCodes.Bad_NothingToDo);
    }
    long maxNodesPerRead = server.getConfig().getLimits().getMaxNodesPerRead().longValue();
    if (nodes.length > maxNodesPerRead) {
      throw new UaException(StatusCodes.Bad_TooManyOperations);
    }
    if (request.getTimestampsToReturn() == null) {
      throw new UaException(StatusCodes.Bad_TimestampsToReturnInvalid);
    }

    HistoryReadResult[] results = new HistoryReadResult[nodes.length];
    for (int i = 0; i < nodes.length; i++) {
      results[i] = namespace.release(session, nodes[i]);
    }

    var diagnostics = new DiagnosticsContext<HistoryReadValueId>();
    return new HistoryReadResponse(
        createResponseHeader(request), results, diagnostics.getDiagnosticInfos(nodes));
  } catch (UaException e) {
    session.getSessionDiagnostics().getHistoryReadCount().incrementErrorCount();
    session.getSessionDiagnostics().getTotalRequestCount().incrementErrorCount();
    throw e;
  } finally {
    session.getSessionDiagnostics().getHistoryReadCount().incrementTotalCount();
    session.getSessionDiagnostics().getTotalRequestCount().incrementTotalCount();
  }
}
```

The namespace accepts one query shape on one known node: an unmodified raw read with no bounds, `TimestampsToReturn.Both`, and two-value pages. Its fixed January 1, 2026 interval holds three values, including a stored `Bad_SensorFailure`. A separate empty interval returns `Good_NoData` with no body. Other query shapes return `Bad_HistoryOperationUnsupported`. The provider ignores DataEncoding and has no history authorization policy or storage backend.

The namespace's eight-cursor cap is a server-wide test bound shared by all Sessions, not enforcement of the advertised default of 250 per Session. At capacity, the namespace reclaims the requester's oldest available cursor from a prior request. It never reclaims points supplied or created in the current request, or another Session's points. When nothing is reclaimable, a new allocation receives `Bad_NoContinuationPoints`.

The namespace drops a Session's cursors when that Session closes. During server-owned shutdown, it removes its listener and clears remaining state.

Keep this service and namespace split in a real provider, and add tests for every mode and external storage failure your application accepts. The fixture exercises these SDK service paths, not compatibility with an external historian or vendor server. A production provider also needs:

- retention
- concurrent query and update behavior
- consistent snapshot semantics
- crash recovery
- Session cleanup
- database-specific resource handling

## Access checks, errors, and cleanup

Milo's default HistoryRead and HistoryUpdate dispatch does not consult the `AccessController`. It enforces no HistoryRead or HistoryWrite access level, UserAccessLevel, role permission, or AccessRestrictions. Each provider must check them at the provider or service boundary, using the request's current Session and intended history operation. Check even when continuation state already exists, and recheck changes that should revoke a running query. History-read and history-write capability bits describe support. They do not replace a policy.

Inspect both service-level failure and each operation result. Empty data, unsupported mode, invalid cursor, denied history, and unavailable storage should not all collapse into the same Good, empty response. Keep diagnostics that help operators, but do not expose SQL, credentials, or other users' data.

The provider lifecycle owns database pools, statement and cursor lifetimes, backing-resource maintenance, and Session listeners. Idle-resource cleanup must preserve valid continuation tokens.

Register a `SessionListener` with `server.getSessionManager().addSessionListener(...)` and release that Session's state in `onSessionClosed(Session)`. Callbacks are asynchronous and can be skipped during shutdown, so also check `Session.isClosed()` before allocating state.

During shutdown:

- stop accepting work
- settle or cancel pending operations
- clear all provider state, including cursors
- remove listeners, including the Session listener with `removeSessionListener(...)`
- close owned storage resources

Do not rely on a disconnected client to release its cursors.

## Examples and reference

- [Runnable history provider and client fixtures](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiClientHistoryTest.java)
- [ServiceSets installation contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/ServiceSets.java)
- [Asynchronous Session listener contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/SessionListener.java)
- [History hook defaults](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/AddressSpace.java)
- [Full service dispatch and release boundary](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/servicesets/impl/DefaultAttributeServiceSet.java)
- [Attribute service extension contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/servicesets/AttributeServiceSet.java)

## Related pages

[Server SDK](Server) · [Client historical access](Client-Historical-Access) · [Capabilities and limitations](Capabilities-and-Limitations)
