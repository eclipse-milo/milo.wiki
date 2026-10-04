Eclipse Milo is an open-source implementation of OPC UA (IEC 62541) for Java. It includes a
stack (transport, encoding, secure channels, security) and client and server SDKs built on top of
it. Milo targets OPC UA 1.05 and runs on Java 17 or later.

## Getting started

Releases are published to Maven Central. Add the SDK you need:

```xml
<dependency>
    <groupId>org.eclipse.milo</groupId>
    <artifactId>milo-sdk-client</artifactId>
    <version>1.1.7</version>
</dependency>
```

```xml
<dependency>
    <groupId>org.eclipse.milo</groupId>
    <artifactId>milo-sdk-server</artifactId>
    <version>1.1.7</version>
</dependency>
```

The runnable examples are the best place to start:

- [Client examples](https://github.com/eclipse-milo/milo/tree/main/milo-examples/client-examples)
  cover browsing, reading, writing, method calls, subscriptions, and events.
  Most of them start the example server in-process through `ClientExampleRunner`, so they run
  without external setup.
- The [example server](https://github.com/eclipse-milo/milo/tree/main/milo-examples/server-examples)
  shows a custom namespace, methods, and custom data types.

To test a client against a server on the internet, use the public demo server at
`opc.tcp://milo.digitalpetri.com:62541/milo`. The [README](https://github.com/eclipse-milo/milo#public-demo-server)
lists its credentials.

## Documentation

- [Release notes](Release-Notes) has an upgrade guide for each release, starting with 1.2.0.
- [Client SDK](Client) walks through connecting, browsing, reading, writing, and subscriptions.
  It was written for Milo 0.x, so some API details have changed.
- Feature guides live in the repository under
  [docs/features](https://github.com/eclipse-milo/milo/tree/integration/1.2/docs/features).
  The 1.2.0 guides cover Reverse Connect, the GDS client, node instantiation, the sampling
  framework, and access control. A guide for Wireshark key logging covers 1.1.x as well.

## Getting help

- Ask questions in [GitHub Discussions](https://github.com/eclipse-milo/milo/discussions).
- Report bugs in [GitHub Issues](https://github.com/eclipse-milo/milo/issues).
- Report security issues privately as described in the
  [security policy](https://github.com/eclipse-milo/milo/blob/main/SECURITY.md).
- The [milo-dev mailing list](https://dev.eclipse.org/mailman/listinfo/milo-dev) and the
  [milo tag on Stack Overflow](https://stackoverflow.com/questions/tagged/milo) have older
  discussions.

## Contributing

Read [CONTRIBUTING.md](https://github.com/eclipse-milo/milo/blob/main/CONTRIBUTING.md) before
opening a pull request. Contributors must sign the Eclipse Contributor Agreement.
