<a id="client-sdk"></a>

Build an OPC UA client with `OpcUaClient`. Start with [Getting started](Getting-Started) and
[Your first client](First-Client), then use the topics below for individual tasks.

The guide is being written for **1.2.0-SNAPSHOT**. Each topic links to current examples and
reference material. Applications upgrading from 1.1.7 should also read the
[1.2.0 migration guide](Release-Notes-1.2.0).

<a id="discovery"></a>
<a id="configuration"></a>
<a id="authentication"></a>
<a id="anonymous"></a>
<a id="username-and-password"></a>

## Connecting

[Connecting](Client-Connecting) covers discovery, endpoint selection, configuration, identity providers, and client lifecycle.

<a id="x509-certificate"></a>

## Security

[Security](Client-Security) covers application certificates, trust, validation, and user authentication.

## Browsing

[Browsing](Client-Browsing) covers address-space helpers, BrowseNext, and browse-path translation.

## Reading

[Reading](Client-Reading) covers single and batch reads, values, status, and timestamps.

## Writing

[Writing](Client-Writing) covers type-correct writes and operation results.

## Methods

The [method guide](Client-Methods) covers calling methods and handling argument and output results.

<a id="managedsubscription"></a>
<a id="manageddataitem"></a>
<a id="managedeventitem"></a>
<a id="opcuasubscriptionmanager"></a>

## Subscriptions

The [subscription guide](Client-Subscriptions) covers `OpcUaSubscription`, data and event items,
synchronization, and listeners.

<a id="attributes"></a>
<a id="refresh"></a>
<a id="synchronize"></a>

## UaNode

[UaNode](Client-Nodes) covers `AddressSpace`, typed nodes, cached attributes, refresh,
and synchronization.

## Further topics

- [Recovery and limits](Client-Recovery-and-Limits)
- [Historical access](Client-Historical-Access)
- [Data types](Data-Types)
- [Reverse Connect](Reverse-Connect)
- [GDS client](GDS-Client)
- [Alias Names](Alias-Names)
- [Examples](Examples)
- [Troubleshooting](Troubleshooting)
