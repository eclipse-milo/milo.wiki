> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

Eclipse Milo is an open-source implementation of OPC UA (IEC 62541) for Java. It includes
an OPC UA stack and client and server SDKs. Milo targets OPC UA 1.05 and runs on Java 17 or later.

This guide covers Milo 1.2.0-SNAPSHOT, an unreleased development version, at the source baseline
above. Snapshot builds are republished as development continues, so a later `1.2.0-SNAPSHOT` can
differ, and APIs can change before release.

The latest release on 2026-10-04 is [1.1.7](https://github.com/eclipse-milo/milo/tree/v1.1.7).
The examples in this guide use 1.2 APIs, except the "Before" examples in the
[1.2.0 feature and migration guide](Release-Notes-1.2.0), which show 1.1.7 code. For other 1.1.7
workflows, use the tagged source and examples.

<a id="getting-started"></a>

## Start here

Whether you are writing a client, a server, or both, start with these four pages in order. The
tutorial client connects to the tutorial server, so you build the server first.

1. [Getting started](Getting-Started): set up a Maven project with the Milo SDKs.
2. [OPC UA concepts](OPC-UA-Concepts): learn the Nodes, references, and services the guide uses.
3. [Your first server](First-Server): build a small thermostat server, which the rest of the guide
   uses as its running example.
4. [Your first client](First-Client): connect to the thermostat and read its temperature.

After the tutorials, follow the path that matches your application. To consume data from an OPC UA
server, continue with the [Client SDK](Client) guide. To expose application or device data,
continue with the [Server SDK](Server) guide. [Capabilities and limitations](Capabilities-and-Limitations)
shows which parts your application must supply.

<a id="documentation"></a>
<a id="sdk-guides"></a>
<a id="reference-and-operations"></a>

## The rest of the guide

- [Client SDK](Client): connect, browse, read, write, subscribe, and call Methods, using the
  thermostat as the example.
- [Server SDK](Server): configure a server, build its address space, and connect it to live data,
  starting from the thermostat.
- Feature guides: [Reverse Connect](Reverse-Connect), [GDS client](GDS-Client), and
  [Alias Names](Alias-Names) cover optional OPC UA features.
- [Reference](Reference): look up exact rules and values for data types, encodings, security
  policies, configuration, and capabilities.
- Operations: [Deployment](Deployment), [Troubleshooting](Troubleshooting), and
  [Diagnostics and Wireshark](Diagnostics-and-Wireshark) help once a program is running or failing.
- [Examples](Examples): find runnable source programs and suggested learning paths.
- [Release notes](Release-Notes): see what is new in 1.2 and what to change when you upgrade.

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
