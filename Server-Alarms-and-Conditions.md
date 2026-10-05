<a id="alarms-and-conditions"></a>

Represent retained condition state and expose operator actions through OPC UA Methods.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Choose the instance lifecycle

Build a server namespace and an [event source hierarchy](Server-Events) before adding Conditions. A generated `ConditionTypeNode` supplies model structure; a `Condition` behavior manages state transitions, EventIds, Methods, and refresh. Merely setting generated node attributes does not activate alarm behavior.

Concrete behaviors such as `AlarmCondition`, `ExclusiveLimitAlarm`, and `NonExclusiveLimitAlarm` have three entry points:

| Entry point | Use |
| --- | --- |
| `create(context, builder)` | Create and initialize a new typed instance. |
| `attach(node, options)` | Activate a structurally complete generated instance already in the address space. |
| `adopt(context, nodeId, builder)` | Complete a partial generated instance in place, preserving identities and stored configuration unless explicitly overridden. |

Attach/adopt can accept a generated subtype at the selected behavior level. The existing HasTypeDefinition, EventType, NodeIds, and subtype fields stay intact. Adopting generic alarm behavior for an imported specialized alarm does not add its missing numeric evaluator. A NodeSet loader, if required, remains an external integration.

All three return unregistered behavior. Register it with `server.getConditionManager()` before clients invoke its Methods or request refresh.

## Drive a limit alarm

In this fragment, `context` belongs to the namespace, `source` is a live `UaObjectNode` in the notifier hierarchy, and `alarmId`/`alarmName` use stable application identities. The test source is the Server Object. Import `org.eclipse.milo.opcua.sdk.server.conditions.ExclusiveLimitAlarm`; the enclosing setup uses `UaNodeContext` and `UaObjectNode` from `org.eclipse.milo.opcua.sdk.server.nodes`, and `NodeId`/`QualifiedName` from `org.eclipse.milo.opcua.stack.core.types.builtin`.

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

The high limit is 80.0. Evaluating 85.0 makes the alarm active, unacknowledged, and retained. Evaluating 70.0 clears its active state, but it remains retained until acknowledgement. An event item selecting EventId, ActiveState/Id, and Retain receives both transitions. The fixture acknowledges using the cleared event's client-received EventId and verifies a subsequent inactive, non-retained notification. The application must feed changes from its actual device or process; the behavior does not start polling the source node.

`evaluate(double)` uses Milo's scalar limit/deadband policy. Applications with compound or array data can compute the state themselves and use `ExclusiveLimitAlarm.setLimitState(...)` or `NonExclusiveLimitAlarm.setLimitStates(...)`. For non-exclusive alarms, provide the active-state set and the primary state used in event presentation. Milo applies the result through its Condition state boundary; it does not choose how to reduce your data.

## Operator actions and refresh

Clients call Acknowledge with the relevant EventId and a comment. A successful acknowledgement marks that occurrence acknowledged; an unknown EventId reports `Bad_EventIdUnknown`. Acknowledging an active alarm does not clear the process state. A cleared acknowledged alarm can cease being retained. Confirmation, enabled with `withConfirm()`, is a separate operator action.

Use `withShelving()` to enable shelving without a MaxTimeShelved property. `withShelving(Duration maxTimeShelved)` also sets that maximum: TimedShelve cannot exceed it, and OneShotShelve automatically releases when the maximum elapses. Shelving suppresses alarm presentation according to the behavior's state machine; it does not stop process evaluation. Timed expiry is scheduled, with lazy expiry handling on later state access if the timer was delayed. One-shot shelving and timed shelving have different release conditions. Treat operation status, illegal state transitions, and requested duration limits as part of the client workflow.

Clients invoke ConditionRefresh after establishing event monitoring or recovering to repopulate retained state. The manager dispatches Condition Methods, emits refresh boundaries, and supplies retained snapshots to the appropriate event items. ConditionRefresh reports `Bad_NothingToDo` if the subscription has no event items. ConditionRefresh2 reports `Bad_MonitoredItemIdInvalid` for a missing or non-event item. Both can report `Bad_SubscriptionIdInvalid`, `Bad_UserAccessDenied` for another Session's subscription, or `Bad_RefreshInProgress` for an overlapping refresh. Disabled event items are skipped. A `RefreshRequiredEventType` after condition queue overflow tells the client to refresh again. Refresh is not a historian replay or a list of all past events. Maintain notifier relationships so the relevant monitored subtree receives them.

The manager supports copied instance Methods and shared Methods, including shelving Methods addressed through the Condition or nested ShelvingState Object. Do not replace shared Method handlers globally to implement one Condition. Application authorization and any `ConditionMethodInterceptor` must match the operator policy; test denial as well as allowed actions.

## Custom types, persistence, and ownership

For a custom Condition type/Java behavior use `Condition.createInstance`, `attachInstance`, or `adoptInstance`. These entry points provide structure, Method discovery, and handler installation. They do not implement a custom domain state machine. Custom subtype fields cannot currently be changed atomically with the private stock limit transition; writing fields before/after `setLimitStates` is not a guaranteed single event-state transaction.

The current implementation supports the trunk branch (`BranchId` null), not general historical Condition branches. Do not promise multiple outstanding branch identities. `captureSnapshot()` captures mutually consistent state; the application owns serialization, storage, retention, and protection of operator comments/identities. `restoreSnapshot()` is pre-live only and is rejected after events or refresh exposure. Restore stable ConditionIds and supported snapshot state before making behavior live, then let reconnecting clients refresh. Missing snapshot fields take recovery defaults rather than reconstructing lost process history.

Stop the process feed first, unregister behavior, then delete its owned node tree with `alarm.getNode().delete()`. Node deletion recursively removes HasChild descendants. Unregistration releases handlers, filters, and timers; it does not prevent a later application `evaluate(...)` or `setActive(...)` call from emitting events. The default manager releases runtime resources on unregistration, replacement by ConditionId, or server shutdown. It does not own your historian, process driver, or snapshot storage. Calls that already obtained a handler may complete after retirement; coordinate those resources accordingly. Keep snapshots and node/model versions compatible across application upgrades.

## Examples and reference

- [Runnable fixture: WikiServerGuidesTest](https://github.com/eclipse-milo/milo/blob/b18c5cf44fa07a691fce724f23948ff6bf3e13ad/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/server/WikiServerGuidesTest.java)

- [Condition lifecycle contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/conditions/package-info.java)
- [Snapshot and branch contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/conditions/Condition.java)
- [Complete alarm namespace](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/AlarmConditionsNamespace.java)

## Related pages

[Server SDK](Server) · [Events](Server-Events) · [Types and instantiation](Server-Types-and-Instantiation)
