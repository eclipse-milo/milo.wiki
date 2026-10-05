> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

<a id="reference"></a>

Reference pages hold the exact rules and values that the tutorials and guides rely on. Use them when you know what you are building and need a precise answer. For dependencies, start with [Getting started](Getting-Started), and for complete programs, see the [Examples](Examples) learning paths.

<a id="values-and-configuration"></a>

## Reference pages

- [Data types](Data-Types): map OPC UA types to Java values, including unsigned values, arrays, matrices, and custom structures you discover, decode, or register a codec for.
- [Encodings](Encodings): encode and decode values yourself, for example to store them, round-trip an ExtensionObject, produce JSON, or migrate 1.1 JSON and custom codecs.
- [Security policies](Security-Policies): choose a security policy and message security mode for an endpoint, see which policy families Milo supports, and match user-token policies to endpoints.
- [Configuration reference](Configuration): look up the units, defaults, and interactions of client, server, endpoint, subscription, encoding-limit, and executor settings.
- [Capabilities and limitations](Capabilities-and-Limitations): before you choose an integration approach, see what Milo provides, what your application must supply, and which modules, transports, and companion specifications are in scope.

<a id="feature-guides"></a>
<a id="operations-and-migration"></a>

## Elsewhere in the guide

- [OPC UA concepts](OPC-UA-Concepts) defines the vocabulary that the reference pages use.
- The feature guides, [Reverse Connect](Reverse-Connect), [GDS client](GDS-Client), and [Alias Names](Alias-Names), explain those features from setup to cleanup.
- Server topics such as [Sampling](Server-Sampling), [Access control](Server-Access-Control), [Types and instantiation](Server-Types-and-Instantiation), and [Alarms and Conditions](Server-Alarms-and-Conditions) belong to the [Server SDK](Server) guide.
- [Deployment](Deployment), [Troubleshooting](Troubleshooting), and [Diagnostics and Wireshark](Diagnostics-and-Wireshark) help once a program is running or failing.
- [Release notes](Release-Notes) list new features and migration steps by release.

## API reference

These links open source files at the guide's baseline commit. Read their Javadoc comments for API details.

- [OpcUaClient](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java)
- [OpcUaServer](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/OpcUaServer.java)

Executable examples live in the source repository, and [Examples](Examples) indexes them by topic.
