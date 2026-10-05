<a id="capabilities-and-limitations"></a>

> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

Use this matrix to separate SDK behavior from application work before choosing an integration approach. It describes the pinned source and is not a complete OPC UA profile audit or certification claim. A generated type or service request class does not mean a runtime implements the service.

<a id="planned-coverage"></a>

## Client and server capabilities

| Area | Milo provides | Application responsibility or boundary | Evidence and guide |
| --- | --- | --- | --- |
| OPC TCP client/server | Discovery, SecureChannel and Session lifecycle, service requests | Reachable endpoint names, security policy, trust, user identity, shutdown | [Client lifecycle](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java), [Server lifecycle](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/OpcUaServer.java), [Connecting](Client-Connecting), [server configuration](Server-Configuration) |
| Browse, Read, Write, Call | Client service APIs, server dispatch and address-space hooks | Data model, device access, permissions, per-operation status handling | [Client API](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java), [AddressSpace](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/AddressSpace.java) |
| Data subscriptions | Client desired-state items and synchronization. Server sampling and publishing. | Inspect creation and synchronization results and notification quality. Implement device sampling and permission invalidation. | [Client contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/subscriptions/package-info.java), [Sampling contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/sampling/package-info.java), [Subscriptions](Client-Subscriptions), [Sampling](Server-Sampling) |
| Events and Conditions | Event routing and runtime Condition behaviors | Source and notifier model, application state, persistence. Only the Condition trunk branch is implemented. | [Routing](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/events/EventNotifierScope.java), [Trunk branch](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/conditions/ConditionBranch.java), [Events](Server-Events), [Alarms and Conditions](Server-Alarms-and-Conditions) |
| Node instantiation | Typed instance creation, optional-member selection, lifecycle result | Preserve persisted NodeIds and own created instances. The new instantiation package is experimental. | [Experimental contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/nodes/instantiation/package-info.java), [Types and instantiation](Server-Types-and-Instantiation) |
| Historical access | Client history services and server hooks | Storage, history semantics, retention, continuation ownership, authorization. No built-in historian. The namespace HistoryRead hook alone does not receive continuation-point release requests. Default dispatch checks Read and Write operation limits instead of advertised history limits, and does not reject `TimestampsToReturn.Neither`. Enforce these checks at the service boundary. | [History hooks](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/AddressSpace.java), [Service dispatch](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/servicesets/impl/DefaultAttributeServiceSet.java), [Client history](Client-Historical-Access), [server history](Server-Historical-Access) |
| Discovery registration | Client `DiscoveryClient.registerServer` sends RegisterServer on a discovery channel. No RegisterServer2 helper. | The helper has no certificate identity and cannot open the authenticated SecureChannel a conformant LDS requires for registration. It is not a complete LDS registration workflow. The default server rejects RegisterServer, RegisterServer2, and FindServersOnNetwork with `Bad_ServiceUnsupported`. | [Client request](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/DiscoveryClient.java), [Server service support](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/servicesets/impl/DefaultDiscoveryServiceSet.java), [Discovery](Server-Discovery) |
| Reverse Connect | Server-initiated OPC TCP establishment, listener and claim helpers, and server targets | Listener and target lifecycle, routing, trust, deadlines, and connection ownership. At this baseline, Milo clients require client-initiated (forward) OPC TCP for ECC or RSA-DH Sessions. | [Acceptor](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/reverse/ReverseConnectAcceptor.java), [Reverse Connect](Reverse-Connect) |
| GDS Pull | Typed client methods and trust-list read and apply helpers | Enrollment scheduler, pending-request persistence, retry policy, certificate validation and installation | [GDS client](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client-gds/src/main/java/org/eclipse/milo/opcua/sdk/client/gds/GdsClient.java), [GDS client](GDS-Client) |
| Alias Names | Opt-in alias and category management and search | Persistent definitions and version store. Authorization for searches and mutations. | [Alias manager](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/aliases/AliasManager.java), [Alias Names](Alias-Names) |
| Query and node-management services | Wire and model types, extension surfaces | Generated types do not imply a query engine or general remote model editor. Query fails at service level with `Bad_ServiceUnsupported`. Node-management requests dispatch to address spaces, whose default per-operation result is `Bad_NotSupported`. An unimplemented Call returns `Bad_NotImplemented` per operation. | [Default service sets](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/servicesets/impl/DefaultQueryServiceSet.java), [AddressSpace](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/AddressSpace.java) |

## Modules and transport boundaries

Use `milo-sdk-client` or `milo-sdk-server` for application development. Add as needed:

- `milo-sdk-client-gds` for GDS Pull helpers
- `milo-sdk-client-gds-testing`, a published artifact that supplies `FakeGdsNamespace` for tests
- encoding modules for direct encoding work

Align all Milo artifact versions, optionally with `milo-bom`.

DataTypeDefinition-based dynamic type discovery is built into `milo-sdk-client`. `milo-dtd-reader` adds legacy DataTypeDictionary discovery for OPC UA 1.03 and earlier servers, and `milo-dtd-manager` publishes server-side dictionaries. Use the reader when a peer exposes only DataTypeDictionaries. Prefer DataTypeDefinition-based designs for new models.

These legacy dictionary packages, including corresponding dtd-core packages, have been deprecated for removal at package level since 1.0.0. Package-level deprecation produces no normal compiler warnings.

These tutorials use OPC TCP with UA Binary. The `transport-https` and `transport-websocket` modules are marked incubating, incomplete or non-functional, and unpublished. This guide does not offer them for production. The separate SDK `codec-json` module is also incubating and unpublished. Do not confuse it with `milo-encoding-json` in the stack. An XML or JSON value codec does not provide an HTTP, WebSocket, or PubSub application.

## NodeSet and companion specifications

The SDK contains the standard model, generated model classes, custom-type support, and instantiation APIs. This baseline does not supply a general NodeSet2 XML import or export API. XML value decoding does not load a companion specification's address space.

Integrating an external loader or code generator requires a compatible tool, its own dependencies, generated model and codec registration, and a runnable interoperability check. The tutorials assume no such loader.

## Assessing support

This baseline has no PubSub (Part 14) implementation or module. The server does not generate audit events, and loading the standard Audit type Nodes does not implement auditing facets. Network discovery is limited as listed above, including unsupported FindServersOnNetwork. Account for these gaps when evaluating profiles and facets.

For each required feature, identify the runtime path, its supported modes and statuses, and the tests or example that exercise it. Then test the actual peer product and deployment configuration. Local Milo-to-Milo tests confirm documented local behavior. `FakeGdsNamespace` and mocks cannot confirm vendor GDS interoperability. A release's protocol target does not mean every optional service, profile, or facet is implemented or certified.

## Examples and reference

Start with the [first client](First-Client) and [first server](First-Server) for the supported local TCP path. Add the relevant feature and its failure cases before deploying it.

- [SDK module list](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/pom.xml)
- [Stack module list](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/pom.xml)
- [HTTPS status](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/transport-https/README.md), [WebSocket status](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/transport-websocket/README.md), [SDK JSON codec status](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/codec-json/README.md)

## Related pages

[Reference](Reference) · [Release notes](Release-Notes) · [Examples](Examples) · [Deployment](Deployment)
