<a id="client-sdk"></a>

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

This guide shows how to build an OPC UA client with Milo's `OpcUaClient`. Start with
[Getting started](Getting-Started) and [Your first client](First-Client), and keep the thermostat
server from [Your first server](First-Server) running, because most examples in this guide use
its Thermostat, Temperature, Setpoint, and AdjustSetpoint nodes.

When upgrading from 1.1.7, also read the [1.2 migration guide](Release-Notes-1.2.0). This guide
uses `OpcUaSubscription`, blocking `connect()`, and `NodeIds`, which date from 1.0, not 1.2.

## One client, one Session

An `OpcUaClient` is your application's connection to one server. `OpcUaClient.create(...)` asks
the server for its endpoints, lets you choose one, and builds the client configuration. Then
`connect()` opens a SecureChannel and creates and activates a Session for the user identity you
configured. Every request the application makes runs in that Session.

The Session outlives individual network connections. When the connection drops, Milo reconnects,
reactivates the Session or creates a new one, and tries to transfer your subscriptions to it. It
keeps doing so until you call `disconnect()`. That is why you create one client when the
application starts, share it, and disconnect it when the application stops.

## Three ways to talk to the server

- Service methods on `OpcUaClient`, such as `readValues`, `writeValues`, `browse`, and `call`,
  map onto OPC UA services and return every per-operation status. Use them when you need
  complete result detail.
- AddressSpace wrappers, from `client.getAddressSpace()`, present remote nodes as Java objects
  (`UaNode`, `UaVariableNode`, and typed model nodes). They cache attributes and hide paging,
  which suits model-oriented code.
- Subscriptions, built from `OpcUaSubscription` and `OpcUaMonitoredItem`, have the server report
  value changes and events as they happen instead of your application polling with reads.

## What your application owns

Milo handles the protocol, the Session lifecycle, and connection recovery. Your application owns
endpoint and trust policy, retry decisions, data quality handling, and shutdown of the resources
it supplies. A successful connection does not mean every operation is supported or authorized.
The server decides that operation by operation, so check the status of every result.

## The client guide

Read these pages in order the first time. Most of them build on the client and the thermostat
NodeIds from earlier pages.

1. <a id="connecting"></a><a id="discovery"></a><a id="configuration"></a><a id="authentication"></a><a id="anonymous"></a><a id="username-and-password"></a>[Connecting](Client-Connecting):
   select an endpoint, configure the client and its user identity (anonymous, username, or
   certificate), connect at startup, and disconnect at shutdown.
2. <a id="browsing"></a>[Browsing](Client-Browsing): find Thermostat and its components by
   following references, page through large results, and translate a browse path to Setpoint,
   keeping namespace URIs and qualified names intact.
3. <a id="reading"></a>[Reading](Client-Reading): read Temperature and Setpoint alone or in a
   batch, and interpret the status, timestamps, and Java value in each result.
4. <a id="writing"></a>[Writing](Client-Writing): change Setpoint with a model-compatible value,
   check each write's status, handle partial success, and decide when an uncertain write is safe
   to retry.
5. <a id="subscriptions"></a><a id="managedsubscription"></a><a id="manageddataitem"></a><a id="managedeventitem"></a><a id="opcuasubscriptionmanager"></a>[Subscriptions](Client-Subscriptions):
   have the server report Setpoint changes and events through `OpcUaSubscription` and
   `OpcUaMonitoredItem`, with revised parameters, filters, triggering, recovery, and deletion.
   Links to the old managed-subscription API land here, but this guide does not teach that API.
6. <a id="methods"></a>[Methods](Client-Methods): call AdjustSetpoint on Thermostat, pair
   ObjectId and MethodId, and decode outputs, method status, and per-argument errors.
7. <a id="uanode"></a><a id="attributes"></a><a id="refresh"></a><a id="synchronize"></a>[Nodes](Client-Nodes):
   work with AddressSpace wrappers and typed model nodes, and keep their cached attributes in step
   with the server through refresh, synchronization, and invalidation. Local setters alone do not
   send writes.
8. <a id="security"></a><a id="x509-certificate"></a>[Security](Client-Security): give the
   application its own certificate, authenticate users separately, configure explicit server
   trust, and handle rejected certificates and policy mismatches.
9. [Recovery and limits](Client-Recovery-and-Limits): learn what the client recovers on its own
   and what you must rebuild, refresh an endpoint after certificate rotation, size requests to
   the server's limits, and account for partial outcomes.
10. [Historical access](Client-Historical-Access): choose a history request mode, decode pages
    with their quality and timestamps, release continuation points, and handle servers that do
    not support an operation.

## Further topics

- [Data types](Data-Types): handle Variant, ExtensionObject, structures, and dynamic model
  discovery.
- [Reverse Connect](Reverse-Connect): accept server-initiated TCP connections and own them. Use
  forward OPC TCP for ECC or RSA-DH Sessions at this baseline.
- [GDS client](GDS-Client): run discovery, application certificate, and trust management
  workflows against a Global Discovery Server.
- [Alias Names](Alias-Names): discover named aliases and resolve their targets.
- [Examples](Examples): find runnable entry points and their prerequisites.
- [Troubleshooting](Troubleshooting): collect concrete evidence when something fails.

## Next steps

Start with [Connecting](Client-Connecting), which turns the first client's connection into one an
application can keep for its whole lifetime.

Related: [Your first client](First-Client) · [OPC UA concepts](OPC-UA-Concepts) · [Server SDK](Server) · [Examples](Examples)
