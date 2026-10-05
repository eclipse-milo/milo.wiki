<a id="your-first-server"></a>

> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

This program exposes one read-only Double Variable with value `21.5`. It binds only to IPv4 loopback at `opc.tcp://127.0.0.1:12686/wiki`. Complete [Getting started](Getting-Started) first, including the client and server SDK dependencies.

The endpoint uses anonymous access and `SecurityPolicy.None` for a local exercise. It has no channel encryption or peer authentication. Keep it on loopback. For a network deployment, first provision certificates, trust, and authorization with [Server security](Server-Security) and [Access control](Server-Access-Control).

<a id="planned-coverage"></a>

## Complete server

Save this as `src/main/java/org/eclipse/milo/examples/wiki/FirstServer.java`:

<!-- snippet: FirstServer.java -->
```java
package org.eclipse.milo.examples.wiki;

import java.util.Set;
import java.util.concurrent.TimeUnit;
import org.eclipse.milo.opcua.sdk.core.AccessLevel;
import org.eclipse.milo.opcua.sdk.core.Reference;
import org.eclipse.milo.opcua.sdk.server.EndpointConfig;
import org.eclipse.milo.opcua.sdk.server.ManagedNamespaceWithLifecycle;
import org.eclipse.milo.opcua.sdk.server.OpcUaServer;
import org.eclipse.milo.opcua.sdk.server.OpcUaServerConfig;
import org.eclipse.milo.opcua.sdk.server.nodes.UaVariableNode;
import org.eclipse.milo.opcua.stack.core.NodeIds;
import org.eclipse.milo.opcua.stack.core.Stack;
import org.eclipse.milo.opcua.stack.core.security.DefaultCertificateManager;
import org.eclipse.milo.opcua.stack.core.security.SecurityPolicy;
import org.eclipse.milo.opcua.stack.core.types.builtin.DataValue;
import org.eclipse.milo.opcua.stack.core.types.builtin.LocalizedText;
import org.eclipse.milo.opcua.stack.core.types.builtin.Variant;
import org.eclipse.milo.opcua.stack.core.types.enumerated.MessageSecurityMode;
import org.eclipse.milo.opcua.stack.transport.server.tcp.OpcTcpServerTransport;
import org.eclipse.milo.opcua.stack.transport.server.tcp.OpcTcpServerTransportConfig;

/** A loopback-only server for the first-client tutorial. */
public final class FirstServer {

  public static final String NAMESPACE_URI = "urn:eclipse:milo:wiki";

  private FirstServer() {}

  /**
   * Create a server that owns its tutorial namespace.
   *
   * @param port the loopback TCP port to bind.
   * @return an unstarted server; its caller must shut it down, including after failed startup.
   */
  public static OpcUaServer create(int port) {
    var endpoint =
        EndpointConfig.newBuilder()
            .setBindAddress("127.0.0.1")
            .setHostname("127.0.0.1")
            .setBindPort(port)
            .setPath("/wiki")
            .setSecurityPolicy(SecurityPolicy.None)
            .setSecurityMode(MessageSecurityMode.None)
            .addTokenPolicy(OpcUaServerConfig.USER_TOKEN_POLICY_ANONYMOUS)
            .build();

    var config =
        OpcUaServerConfig.builder()
            .setApplicationUri("urn:eclipse:milo:wiki:server")
            .setApplicationName(LocalizedText.english("Wiki server"))
            .setProductUri("urn:eclipse:milo:wiki")
            .setCertificateManager(new DefaultCertificateManager())
            .setEndpoints(Set.of(endpoint))
            .build();

    var server =
        new OpcUaServer(
            config,
            profile -> new OpcTcpServerTransport(OpcTcpServerTransportConfig.newBuilder().build()));
    server.addLifecycleParticipant(new TutorialNamespace(server));
    return server;
  }

  public static void main(String[] args) throws Exception {
    int port = args.length == 0 ? 12686 : Integer.parseInt(args[0]);
    OpcUaServer server = create(port);
    try {
      server.startup().get(10, TimeUnit.SECONDS);
      System.out.println(
          "Listening on opc.tcp://127.0.0.1:" + port + "/wiki; press Enter to stop.");
      System.in.read();
    } finally {
      try {
        server.shutdown().get(10, TimeUnit.SECONDS);
      } finally {
        Stack.releaseSharedResources();
      }
    }
  }

  private static final class TutorialNamespace extends ManagedNamespaceWithLifecycle {
    TutorialNamespace(OpcUaServer server) {
      super(server, NAMESPACE_URI);

      var temperature =
          UaVariableNode.builder(getNodeContext())
              .setNodeId(newNodeId("Temperature"))
              .setBrowseName(newQualifiedName("Temperature"))
              .setDisplayName(LocalizedText.english("Temperature"))
              .setDataType(NodeIds.Double)
              .setTypeDefinition(NodeIds.BaseDataVariableType)
              .setAccessLevel(AccessLevel.READ_ONLY)
              .setUserAccessLevel(AccessLevel.READ_ONLY)
              .setValue(new DataValue(new Variant(21.5)))
              .build();
      getNodeManager().addNode(temperature);
      temperature.addReference(
          new Reference(
              temperature.getNodeId(), NodeIds.Organizes, NodeIds.ObjectsFolder.expanded(), false));
    }
  }
}
```

## Start and verify

After compiling with the command in [Getting started](Getting-Started), run this in the application directory:

```sh
java -cp "target/classes:$(cat target/classpath.txt)" org.eclipse.milo.examples.wiki.FirstServer
```

Run it in the foreground with standard input attached. The application prints its endpoint URL and waits for Enter. Leave it running and start [FirstClient](First-Client) in another terminal. The client should print `Temperature: 21.5`. You can also find Temperature by browsing the Objects folder with an OPC UA client using anonymous identity and SecurityPolicy None.

The namespace URI is `urn:eclipse:milo:wiki` and the string identifier is `Temperature`. The server assigns the namespace index, so clients must resolve the URI instead of hard-coding an index. The inverse Organizes reference from Temperature to Objects appears to browsing clients as Objects Organizes Temperature.

A Value write returns `Bad_NotWritable` because `AccessLevel` lacks CurrentWrite. When only `UserAccessLevel` is read-only, a Value write returns `Bad_UserAccessDenied` instead. Reading an unknown identifier returns `Bad_NodeIdUnknown`.

## Lifecycle and failures

`create()` returns an unstarted server. `addLifecycleParticipant()` gives the server ownership of the namespace lifecycle, including registration and sampling. Do not also start or shut down that namespace yourself. The namespace keeps the Variable in its NodeManager. This constant-value exercise involves no separate device or scheduler.

Press Enter in the server terminal to stop gracefully. End of input follows the same path. The program waits for shutdown and then releases process-wide Milo resources. In an application with other Milo components, defer that release until they have all stopped. A stopped or failed server instance cannot be restarted, so create a new one.

Ctrl+C stops the JVM without running the `finally` block. The program registers no shutdown hook, so Milo's graceful shutdown does not run. The operating system still releases the sockets.

If another process owns port 12686, the server logs `Failed to bind endpoint` at WARN. The startup wait then throws an `ExecutionException` caused by a `UaException` with `Bad_ConfigurationError` and the message `No endpoints bound`. The `finally` block still shuts the server down. Stop the conflicting process, or pass a free port as the program's first argument and use the matching client URL.

In this sequence, startup and shutdown do their work on the calling thread. The ten-second waits do not limit a stalled bind or lifecycle callback, because those can block before the future is returned.

## Examples and reference

[Server configuration](Server-Configuration) explains endpoint and identity settings. [Address space](Server-Address-Space) explains namespace registration and references. [Data access](Server-Data-Access) replaces the constant value with application or device data.

- [ExampleServer](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleServer.java) and [ExampleNamespace](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleNamespace.java)
- [OpcUaServer](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/OpcUaServer.java) and [ManagedNamespaceWithLifecycle](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/ManagedNamespaceWithLifecycle.java)
- [EndpointConfig](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/EndpointConfig.java) and [UaVariableNode](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/nodes/UaVariableNode.java)

The [Wiki examples module](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/README.md) contains the complete programs and a test that runs them together.

## Related pages

[Getting started](Getting-Started) · [First client](First-Client) · [Server SDK](Server) · [Server configuration](Server-Configuration) · [Address space](Server-Address-Space) · [Deployment](Deployment)
