<a id="server-sdk"></a>

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

This guide shows how to build an OPC UA server with `OpcUaServer`. You describe where clients connect, register a namespace that holds your nodes, and attach the behavior that connects those nodes to application data. The thermostat from [Your first server](First-Server) is the guide's running example, so build it first if you have not. [Getting started](Getting-Started) covers the dependencies, and the [1.2.0 migration guide](Release-Notes-1.2.0) covers upgrading an existing server.

## The server and its endpoints

`OpcUaServer` is the object your program creates, starts, and shuts down. You build it from an `OpcUaServerConfig`, which holds the server's identity, limits, and `EndpointConfig` entries, and a transport factory, which supplies the transport for each endpoint's transport profile (always OPC TCP in this guide). Each endpoint pairs a local bind address and port with the hostname and path that clients see, a security policy and mode, and the user-token policies it accepts. The tutorial has one endpoint, `opc.tcp://127.0.0.1:12686/wiki`, with SecurityPolicy None and anonymous access, so it stays on loopback.

## Namespaces and node managers

Every service a client calls (Browse, Read, Write, Call, CreateMonitoredItems) operates on nodes, and the server routes each operation to the address space that claims the node's namespace. The server maintains namespace 0 itself, which holds the standard nodes such as the Objects folder where clients start browsing.

Your nodes live in a managed namespace, a subclass of `ManagedNamespaceWithLifecycle`. Its constructor registers a namespace URI, and its `UaNodeManager` stores your nodes and references. The tutorial's `TutorialNamespace` registers `urn:eclipse:milo:wiki` and holds the Thermostat Object with its Temperature, Setpoint, and AdjustSetpoint components. Because the managed namespace already serves reads, writes, browsing, Method calls, and MonitoredItem sampling from stored nodes, most applications build nodes and attach behavior instead of implementing services. An attribute filter validates writes or computes reads, a `MethodInvocationHandler` runs a Method, the namespace's sampling manager supplies values to MonitoredItems, and the server's event notifier delivers the events you fire.

## Lifecycle participants

The server owns the lifecycle of each component you pass to `addLifecycleParticipant(...)` before startup. It starts participants in registration order, after its standard namespaces are ready and before it listens for clients. At shutdown it stops listening and closes Sessions, then stops participants in reverse order. A managed namespace is the usual participant. Its startup registers the namespace and its node manager with the address space and starts sampling, and its shutdown removes them. Once you hand a component to the server, do not start or stop it yourself.

A server instance is single-use. After shutdown or a failed startup, build a new server and new owned resources.

## What the SDK owns and what you own

The SDK owns the OPC UA service and connection machinery. That means transports, SecureChannels, Sessions, service dispatch, subscriptions and publishing, the standard namespace, argument and data type checks, and access checks against the attributes and access controller you configure.

Your application owns everything that gives the server meaning, which includes the address-space model, device I/O and its timing, durable storage, the effective permissions of each user, certificates and trust decisions, and every resource it creates, such as drivers, executors, and timers. Close Sessions, subscriptions, drivers, and security resources through their designated owners. A server exposes only what its application implements. Generated model classes, for example, do not provide historian, LDS, or Push-management behavior.

While you develop, run a local server and client as the tutorial does, and inspect every operation result. Each later page shows the code it adds or states which variables a fragment assumes, and [Examples](Examples) has runnable source.

<a id="foundation"></a>
<a id="live-data-and-behavior"></a>

## The server guide

Read these pages in order the first time. The early pages extend the thermostat step by step, and later ones use it wherever it fits the topic.

1. [Configuration](Server-Configuration): choose endpoints, security and identity settings, limits, and worker threads, and start and stop the server so that every resource has one owner.
2. [Address space](Server-Address-Space): see how the thermostat's Object, Variables, and Method are built, and model your own nodes with stable identities and meaningful references.
3. [Data access](Server-Data-Access): add a range check to Setpoint writes, and serve values with honest quality and timestamps.
4. [Methods](Server-Methods): implement AdjustSetpoint's argument checks, operation, and results, and manage handlers for Methods that several Objects share.
5. [Events](Server-Events): fire a "setpoint changed" event with Thermostat as its source, and route it to the clients subscribed to it.
6. [Alarms and Conditions](Server-Alarms-and-Conditions): add a high-temperature limit alarm to Thermostat, and support acknowledgement, shelving, and refresh.
7. [Types and instantiation](Server-Types-and-Instantiation): create typed node trees from ObjectTypes and VariableTypes, and remove exactly what you created.
8. [Sampling](Server-Sampling): control how MonitoredItems get their values, including batched device reads and external push sources, while keeping read access current.
9. [Security](Server-Security): provision the application certificate, manage trust, expose secured endpoints, and check user credentials.
10. [Access control](Server-Access-Control): map users to roles, and decide what each Session may read, write, browse, and call.
11. [Discovery](Server-Discovery): advertise endpoints that clients can reach, and handle Local Discovery Server registration in your application.
12. [Historical access](Server-Historical-Access): implement HistoryRead and HistoryUpdate on top of your own storage.

## Further topics

- [Data types](Data-Types): map OPC UA values to Java types, and register codecs for custom structures.
- [Reverse Connect](Reverse-Connect): have the server open connections to clients.
- [Alias Names](Alias-Names): publish named aliases for nodes.
- [Examples](Examples): find runnable server programs and their prerequisites.
- [Deployment](Deployment): bind, advertise, and restart a server outside your workstation.
- [Troubleshooting](Troubleshooting): collect concrete evidence when something fails.

## Next steps

The tutorial server already has a working endpoint. To see what each endpoint setting does and what changes before you expose a server on a network, continue with [Configuration](Server-Configuration).

Related: [Your first server](First-Server) · [OPC UA concepts](OPC-UA-Concepts) · [Client SDK](Client) · [Examples](Examples)
