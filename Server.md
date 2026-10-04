<a id="server-sdk"></a>

Build an OPC UA server with `OpcUaServer`, managed namespaces, and application-owned data.
Start with [Getting started](Getting-Started) and [Your first server](First-Server).

The guide is being written for **1.2.0-SNAPSHOT**. Topic outlines link to current examples and
feature guides. See the [1.2.0 migration guide](Release-Notes-1.2.0) when upgrading an existing server.

## Foundation

1. [Configuration](Server-Configuration): endpoints, identity validation, limits, and lifecycle.
2. [Address space](Server-Address-Space): namespaces, nodes, references, and stable identities.
3. [Data access](Server-Data-Access): Variables, attribute filters, reads, and writes.
4. [Security](Server-Security): certificates, trust, and secured endpoints.
5. [Access control](Server-Access-Control): roles, user attributes, and authorization.

## Live data and behavior

- [Sampling](Server-Sampling): default sampling, device groups, and read-access refresh.
- [Methods](Server-Methods): application operations and invocation handlers.
- [Types and instantiation](Server-Types-and-Instantiation): reusable models and typed instances.
- [Events](Server-Events): event fields, sources, and notifier routing.
- [Alarms and Conditions](Server-Alarms-and-Conditions): state, acknowledgement, shelving, and refresh.

## Further topics

- [Historical access](Server-Historical-Access)
- [Discovery](Server-Discovery)
- [Data types](Data-Types)
- [Reverse Connect](Reverse-Connect)
- [Alias Names](Alias-Names)
- [Examples](Examples)
- [Deployment](Deployment)
- [Troubleshooting](Troubleshooting)
