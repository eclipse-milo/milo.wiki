<a id="server-sdk"></a>

Build an OPC UA server with `OpcUaServer`, managed namespaces, and application-owned data.
Start with [Getting started](Getting-Started) and [Your first server](First-Server).

This guide targets **1.2.0-SNAPSHOT** on Java 17, with source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e). See the [1.2.0 migration guide](Release-Notes-1.2.0) when upgrading an existing server.

The SDK owns OPC UA service and connection machinery. Your application owns device I/O, durable storage, effective user permissions, and lifecycle resources it creates. Use a deterministic local server/client first, inspect operation results, and close Sessions, subscriptions, drivers, and security resources through their designated owners. Local tests do not establish vendor interoperability.

The foundation pages build on the complete first-server program. Later pages state which variables their Java fragments assume. Use [Examples](Examples) for runnable source and validation scope. A server exposes only the capabilities its application actually implements; generated model classes do not imply historian, LDS, or Push-management behavior.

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
