<a id="client-sdk"></a>

Build an OPC UA client with `OpcUaClient`. This guide targets **1.2.0-SNAPSHOT** on Java 17,
using source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e). Start with [Getting started](Getting-Started)
and [Your first client](First-Client), then choose a task below.

Use the high-level client for Session lifecycle and subscriptions, AddressSpace wrappers for
model-oriented access, or the service methods when you need complete result detail. Your
application owns endpoint and trust policy, retry decisions, data quality handling, and shutdown of
the resources it supplies. A successful connection does not mean every requested operation is
supported or authorized.

When upgrading from 1.1.7, also read the [1.2 migration guide](Release-Notes-1.2.0). This guide
uses `OpcUaSubscription`, blocking `connect()`, and `NodeIds`, which date from 1.0, not 1.2.

<a id="discovery"></a>
<a id="configuration"></a>
<a id="authentication"></a>
<a id="anonymous"></a>
<a id="username-and-password"></a>

## Connecting

[Connecting](Client-Connecting) covers discovery, endpoint and host selection, configuration,
identities (anonymous, username, and certificate), bounded connection workflows, and shutdown.
[Your first client](First-Client) is a complete starting program.

<a id="x509-certificate"></a>

## Security

[Client security](Client-Security) separates application certificates from user authentication,
configures explicit server trust, and explains certificate validation, rejected certificates,
policy compatibility, and ownership.

## Browsing

[Browsing](Client-Browsing) covers AddressSpace and UaNode helpers, reference filters,
service-level paging and cleanup, and browse-path translation. Keep namespace URIs and qualified
names intact.

## Reading

[Reading](Client-Reading) covers single and batch reads, Java value types, per-node status,
timestamps, asynchronous results, and limits.

## Writing

[Writing](Client-Writing) covers model-compatible values, write status, typed-node exceptions,
partial success, and retries when an operation's outcome is uncertain.

## Methods

[Calling methods](Client-Methods) explains ObjectId and MethodId binding, argument signatures,
typed helpers, service and method status, output decoding, and per-argument errors.

<a id="managedsubscription"></a>
<a id="manageddataitem"></a>
<a id="managedeventitem"></a>
<a id="opcuasubscriptionmanager"></a>

## Subscriptions

[Subscriptions](Client-Subscriptions) uses `OpcUaSubscription` and `OpcUaMonitoredItem` for data
and event notifications. It covers desired items and synchronization, revised parameters,
listeners, event filters, triggering, recovery, and deletion. The legacy anchors above remain as
landing links. This guide does not teach the old managed-subscription API.

<a id="attributes"></a>
<a id="refresh"></a>
<a id="synchronize"></a>

## UaNode

[Client nodes](Client-Nodes) explains AddressSpace wrappers, typed model nodes, cached versus
remote attributes, refresh, synchronization, and invalidation. Local setters alone do not send
writes.

## Further topics

- [Recovery and limits](Client-Recovery-and-Limits): reconnect, Session and subscription recovery,
  certificate refresh, request sizing, and partial outcomes.
- [Historical access](Client-Historical-Access): request modes, quality and timestamps, page
  decoding, continuation ownership, and unsupported operations.
- [Data types](Data-Types): Variant, ExtensionObject, structures, and dynamic model discovery.
- [Reverse Connect](Reverse-Connect): server-initiated TCP establishment and connection ownership.
  Use forward OPC TCP for ECC or RSA-DH Sessions at this baseline.
- [GDS client](GDS-Client): discovery, application certificate, and trust management workflows.
- [Alias Names](Alias-Names): discovering named aliases and resolving targets.
- [Examples](Examples): runnable entry points and their prerequisites.
- [Troubleshooting](Troubleshooting): collecting concrete failure evidence.
