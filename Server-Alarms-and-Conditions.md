<a id="alarms-and-conditions"></a>

Represent retained condition state and expose operator actions through OPC UA Methods.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Choose the instance lifecycle

Build a server namespace and an [event source hierarchy](Server-Events) before adding Conditions. A generated `ConditionTypeNode` supplies model structure. A `Condition` behavior manages state transitions, EventIds, Methods, and refresh. Setting generated node attributes does not activate alarm behavior.

Concrete behaviors such as `AlarmCondition`, `ExclusiveLimitAlarm`, and `NonExclusiveLimitAlarm` have three entry points:

| Entry point | Use |
| --- | --- |
| `create(context, builder)` | Create and initialize a new typed instance. |
| `attach(node, options)` | Activate a structurally complete generated instance already in the address space. |
| `adopt(context, nodeId, builder)` | Complete a partial generated instance in place, preserving identities and stored configuration unless explicitly overridden. |

`attach` and `adopt` accept a generated subtype at the selected behavior level, leaving the existing HasTypeDefinition, EventType, NodeIds, and subtype fields intact. Adopting generic alarm behavior for an imported specialized alarm does not add its missing numeric evaluator. A NodeSet loader, if required, remains an external integration.

All three return unregistered behavior. Register it with `server.getConditionManager()` before clients invoke its Methods or request refresh.

## Drive a limit alarm

In this fragment, `context` belongs to the namespace, and `source` is a live `UaObjectNode` in the notifier hierarchy. `alarmId` and `alarmName` are stable application identities. The test source is the Server Object. Import `org.eclipse.milo.opcua.sdk.server.conditions.ExclusiveLimitAlarm`. The enclosing setup uses `UaNodeContext` and `UaObjectNode` from `org.eclipse.milo.opcua.sdk.server.nodes`, and `NodeId` and `QualifiedName` from `org.eclipse.milo.opcua.stack.core.types.builtin`.

<!-- snippet: snippets/ServerSnippets.java#alarm -->
```java
ExclusiveLimitAlarm alarm =
    ExclusiveLimitAlarm.create(
        context,
        builder ->
            builder
                .nodeId(alarmId)
                .browseName(alarmName)
                .conditionSource(source)
                .highLimit(80.0));
server.getConditionManager().register(alarm);
alarm.evaluate(85.0);
```

Evaluating 85.0 makes the alarm active, unacknowledged, and retained. Evaluating 70.0 clears the active state, but the alarm stays retained until acknowledged. An event item selecting EventId, ActiveState/Id, and Retain receives both transitions. Acknowledging with the cleared event's EventId, as the client received it, produces an inactive, non-retained notification.

Feed changes from the actual device or process. The behavior does not poll the source node.

`evaluate(double)` uses Milo's scalar limit and deadband policy. For compound or array data, compute the state yourself and call `ExclusiveLimitAlarm.setLimitState(...)` or `NonExclusiveLimitAlarm.setLimitStates(...)`. For non-exclusive alarms, provide the set of active states and the primary state used in event presentation. Milo applies the result through its Condition state boundary but does not choose how to reduce your data.

## Operator actions and refresh

Clients call Acknowledge with the relevant EventId and a comment. A successful acknowledgement marks that occurrence acknowledged, and an unknown EventId reports `Bad_EventIdUnknown`. Acknowledging an active alarm does not clear the process state. A cleared, acknowledged alarm can stop being retained. Confirmation, enabled with `withConfirm()`, is a separate operator action.

`withShelving()` enables shelving without a MaxTimeShelved property. `withShelving(Duration maxTimeShelved)` also sets that maximum. TimedShelve cannot exceed it, and OneShotShelve releases automatically when it elapses.

Shelving suppresses alarm presentation according to the behavior's state machine but does not stop process evaluation. Timed expiry is scheduled. If the timer runs late, later state access handles expiry lazily. One-shot and timed shelving have different release conditions. Treat operation status, illegal state transitions, and requested duration limits as part of the client workflow.

Clients invoke ConditionRefresh to repopulate retained state after establishing event monitoring or recovering. The manager dispatches Condition Methods, emits refresh boundaries, and supplies retained snapshots to the appropriate event items, skipping disabled ones. Maintain notifier relationships so the relevant monitored subtree receives the refresh. Refresh is not a historian replay or a list of all past events.

ConditionRefresh reports `Bad_NothingToDo` if the subscription has no event items. ConditionRefresh2 reports `Bad_MonitoredItemIdInvalid` for a missing or non-event item. Both can also report:

- `Bad_SubscriptionIdInvalid`
- `Bad_UserAccessDenied` for another Session's subscription
- `Bad_RefreshInProgress` for an overlapping refresh

A `RefreshRequiredEventType` after condition queue overflow tells the client to refresh again.

The manager supports copied instance Methods and shared Methods, including shelving Methods addressed through the Condition or its nested ShelvingState Object. Do not replace shared Method handlers globally to implement one Condition. Application authorization and any `ConditionMethodInterceptor` must match the operator policy. Test denied actions as well as allowed ones.

## Custom types, persistence, and ownership

For a custom Condition type or Java behavior, use `Condition.createInstance`, `attachInstance`, or `adoptInstance`. These entry points provide structure, Method discovery, and handler installation, but not a custom domain state machine.

Custom subtype fields cannot currently change atomically with the private stock limit transition. Writing fields before or after `setLimitStates` is not a guaranteed single event-state transaction.

The current implementation supports the trunk branch (`BranchId` null), not general historical Condition branches. Do not promise multiple outstanding branch identities.

`captureSnapshot()` captures mutually consistent state. The application owns serialization, storage, retention, and protection of operator comments and identities. `restoreSnapshot()` works only before the behavior goes live and is rejected once events or refresh have exposed it. Restore stable ConditionIds and supported snapshot state before going live, then let reconnecting clients refresh. Missing snapshot fields take recovery defaults rather than reconstructing lost process history.

Stop the process feed first, unregister the behavior, then delete its owned node tree with `alarm.getNode().delete()`. Deletion recursively removes HasChild descendants.

Unregistration releases handlers, filters, and timers. It does not prevent a later application `evaluate(...)` or `setActive(...)` call from emitting events. The default manager releases runtime resources on unregistration, replacement by ConditionId, or server shutdown. It does not own your historian, process driver, or snapshot storage.

Calls that already obtained a handler may complete after retirement, so coordinate the resources they use. Keep snapshots compatible with node and model versions across application upgrades.

## Examples and reference

- [Sample source: ServerSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ServerSnippets.java)

- [Condition lifecycle contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/conditions/package-info.java)
- [Snapshot and branch contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/conditions/Condition.java)
- [Complete alarm namespace](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/AlarmConditionsNamespace.java)

## Related pages

[Server SDK](Server) · [Events](Server-Events) · [Types and instantiation](Server-Types-and-Instantiation)
