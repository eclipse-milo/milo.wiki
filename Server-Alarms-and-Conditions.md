<a id="alarms-and-conditions"></a>

Model condition state and expose alarm behavior to OPC UA clients.

> Outline for Milo 1.2.0-SNAPSHOT. The resources below are available while this guide is being written.

## Planned coverage

- Creating, attaching, and adopting Condition behavior.
- ConditionManager registration and event routing.
- Acknowledgement, confirmation, shelving, and refresh.
- Driving limit alarms and custom condition types.
- Persistence, supported branches, and runtime cleanup.

## Examples and reference

- [AlarmConditionsNamespace](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/AlarmConditionsNamespace.java)
- [Conditions package](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/conditions/package-info.java)

## Related pages

- [Server SDK](Server)
- [Events](Server-Events)
- [Types and instantiation](Server-Types-and-Instantiation)
