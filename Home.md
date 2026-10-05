> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

Eclipse Milo is an open-source implementation of OPC UA (IEC 62541) for Java. It includes
an OPC UA stack and client and server SDKs. Milo targets OPC UA 1.05 and runs on Java 17 or later.

This guide covers **Milo 1.2.0-SNAPSHOT**, an unreleased development version, at the source baseline above. Snapshot builds are republished as development continues, so a later `1.2.0-SNAPSHOT` can differ and APIs can change before release. The latest release on 2026-10-04 is [1.1.7](https://github.com/eclipse-milo/milo/tree/v1.1.7). The examples in this guide use 1.2 APIs, except the "Before" examples in the [1.2.0 feature and migration guide](Release-Notes-1.2.0), which show 1.1.7 code. Use the tagged source and examples for other 1.1.7 workflows.

Start with the [client path](First-Client) if you need to consume data from an OPC UA server. Start with the [server path](First-Server) if you need to expose application or device data. Use [Capabilities and limitations](Capabilities-and-Limitations) to check which parts your application must supply.

<a id="getting-started"></a>

## Start here

- [Getting started](Getting-Started): dependencies, versions, and running the examples.
- [OPC UA concepts](OPC-UA-Concepts): the vocabulary used throughout the guide.
- [Your first client](First-Client) and [your first server](First-Server).

<a id="documentation"></a>

## SDK guides

- [Client SDK](Client): connect, browse, read, write, subscribe, and call methods.
- [Server SDK](Server): configure a server, build its address space, and connect it to live data.
- [Examples](Examples): runnable code and suggested learning paths.

## Reference and operations

- [Reference](Reference): data types, security policies, configuration, and feature topics.
- [Capabilities and limitations](Capabilities-and-Limitations).
- [Troubleshooting](Troubleshooting), [diagnostics and Wireshark](Diagnostics-and-Wireshark),
  and [deployment](Deployment).
- [Release notes](Release-Notes).

## Getting help

- Ask questions in [GitHub Discussions](https://github.com/eclipse-milo/milo/discussions).
- Report bugs in [GitHub Issues](https://github.com/eclipse-milo/milo/issues).
- Report security vulnerabilities privately to [security@eclipse-foundation.org](mailto:security@eclipse-foundation.org), as described by the
  [Eclipse security process](https://www.eclipse.org/security/). Do not report them in public issues or discussions.
- The [milo-dev mailing list](https://accounts.eclipse.org/mailing-list/milo-dev) and the
  [milo tag on Stack Overflow](https://stackoverflow.com/questions/tagged/milo) have older discussions.

## Contributing

[Contributor resources](Contributing) link to build instructions, conventions, testing guidance,
and architecture documentation in the source repository.
