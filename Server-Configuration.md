<a id="server-configuration"></a>

Configure the network boundary and give each server resource one lifecycle owner.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Before you start

Use `milo-sdk-server` with the matching OPC TCP transport dependencies described in [Getting started](Getting-Started). [Your first server](First-Server) supplies a complete local program.

Choose the application URI, advertised hosts, security policies, and authentication rules before exposing a listener. The application URI is a persistent identity. With security, it must match the URI in the application certificate.

## Endpoints and addresses

An `EndpointConfig` describes one endpoint:

- transport profile
- bind address and port
- advertised hostname and path
- security policy and security mode
- a fixed certificate or a certificate selection request
- supported user-token policies

Pass the set to `OpcUaServerConfig.builder().setEndpoints(...)`. Create `OpcUaServer` with a transport factory that supplies the transport for each configured profile. Several endpoint descriptions can share one listening socket while offering different security modes or token policies.

The bind address selects a local network interface. The advertised hostname is what clients discover and connect to. Defaults are bind address `localhost`, hostname `localhost`, and port 12685.

The listener and advertised URL share `bindPort`, with no separate advertised-port setting. NAT or container port translation therefore needs equal internal and external ports or a deliberate client URL override. See [Deployment](Deployment#bind-and-advertised-addresses).

Do not advertise an all-interface bind address. Advertise names that clients can resolve and route to, and include those names in the server certificate SANs. NAT, containers, DNS, and firewalls remain deployment responsibilities.

This guide uses OPC TCP. The repository's HTTP and WebSocket experiments are not a deployment alternative. See [Capabilities and limitations](Capabilities-and-Limitations).

After startup, `getBoundEndpoints()` returns the configurations that actually bound. `server.getApplicationContext().getEndpointDescriptions()` returns advertisements, which can change after certificate updates. The sets are not interchangeable. `resetEndpointDescriptionCache()` recalculates advertisements but binds no new listening socket.

## Authentication, limits, and workers

The default identity validator, `AnonymousIdentityValidator.INSTANCE`, accepts only anonymous tokens. Advertise only user-token policies the configured validator accepts. No role mapper is installed by default. Install one with `setRoleMapper(...)` for role checks.

`AnonymousIdentityValidator`, `UsernameIdentityValidator`, `X509IdentityValidator`, and `CompositeValidator` validate user identity. [Access control](Server-Access-Control) decides what that user may do. The application certificate authenticates the application, not the person or service account using a Session. Do not copy the demonstration passwords or permissive X.509 predicate from `ExampleServer` into a deployment.

Use `setLimits(OpcUaServerConfigLimits)` to set limits such as operations per request, Sessions, subscriptions, monitored items, and sampling and publishing rates. Base limits on application capacity and test the revised values returned to clients. Raising an operation limit does not add device throughput or memory. A service-level limit can reject a whole request, while per-node errors stay in result arrays.

Without explicit worker resources, the server uses the process-wide daemon pools `Stack.sharedExecutor()` and `Stack.sharedScheduledExecutor()`. `server.shutdown()` does not close them. See [Configuration](Configuration#executors-and-lifetime) and [Deployment](Deployment#shutdown-and-restart) for coordinated cleanup at process exit.

`setExecutor(...)` and `setScheduledExecutor(...)` accept your own executors. Track and close those after server work stops. Coordinate with all users of a shared executor before closing it.

Bound I/O and method execution time. A blocking device read or authorization filter can hold workers other clients need.

This fragment configures a secured username endpoint with a fixed certificate. It assumes:

- `builder` is an `OpcUaServerConfigBuilder`.
- `port` is an available local port.
- `applicationUri`, `certificate`, and `certificateManager` are matching provisioned identities, as described in [Server security](Server-Security).
- `usernameValidator` is an application-supplied `UsernameIdentityValidator` that checks credentials against your credential store.

```java
EndpointConfig endpoint =
    EndpointConfig.newBuilder()
        .setBindAddress("127.0.0.1")
        .setHostname("localhost")
        .setBindPort(port)
        .setPath("/wiki")
        .setCertificate(certificate)
        .setSecurityPolicy(SecurityPolicy.Basic256Sha256)
        .setSecurityMode(MessageSecurityMode.SignAndEncrypt)
        .addTokenPolicy(OpcUaServerConfig.USER_TOKEN_POLICY_USERNAME)
        .build();
builder
    .setApplicationUri(applicationUri)
    .setCertificateManager(certificateManager)
    .setEndpoints(Set.of(endpoint))
    .setIdentityValidator(usernameValidator)
    .setLimits(
        new OpcUaServerConfigLimits() {
          @Override
          public UInteger getMaxNodesPerRead() {
            return uint(2);
          }
        });
```

`setCertificate(certificate)` advertises that fixed certificate, whose identity and key pair must be in the certificate manager. To follow certificate rotation, omit it, and the secure endpoint selects a compatible identity from the DefaultApplicationGroup. To select a different registered group or request a certificate type, call `EndpointConfig.Builder.setEndpointCertificateConfig(EndpointCertificateConfig)` without a fixed certificate. See [Server security](Server-Security#rotation-and-push-management).

Imports:

- `EndpointConfig`, `OpcUaServerConfig`, and `OpcUaServerConfigLimits` from `org.eclipse.milo.opcua.sdk.server`
- `SecurityPolicy` from `org.eclipse.milo.opcua.stack.core.security`
- `MessageSecurityMode` from `org.eclipse.milo.opcua.stack.core.types.enumerated`
- `UInteger` from `org.eclipse.milo.opcua.stack.core.types.builtin.unsigned`, and static `Unsigned.uint`
- `java.util.Set`

Discovery advertises `localhost` with the configured port and username token policy. The fixture trusts both application certificates. On this encrypted Basic256Sha256 username-token path, a valid credential establishes the Session and a rejected one fails activation with `Bad_IdentityTokenInvalid`. Other username-token paths can return `Bad_UserAccessDenied`, so inspect the actual activation result.

Reading three Values exceeds the `getMaxNodesPerRead()` limit of 2 and fails with `Bad_TooManyOperations`. Disconnect clients after failed connection attempts as well as successful ones.

## Startup and shutdown

Create managed namespaces and register them before startup. In this fragment, `server` listens for inbound connections and `namespace` is an instance of your `ManagedNamespaceWithLifecycle` subclass. The same ownership pattern applies to other `Lifecycle` participants. Import `java.util.concurrent.TimeUnit`.

The bound-endpoint guard requires an inbound listener. Omit it for a Reverse Connect-only server, which can start with no bound endpoint when at least one target is schedulable. Inspect its targets and connection progress as described in [Reverse Connect](Reverse-Connect#configure-server-targets-and-retries).

```java
server.addLifecycleParticipant(namespace);
try {
  server.startup().get(10, TimeUnit.SECONDS);
  if (server.getBoundEndpoints().isEmpty()) {
    throw new IllegalStateException("server has no bound endpoint");
  }
  // Application work runs here while the server owns the namespace lifecycle.
} finally {
  server.shutdown().get(10, TimeUnit.SECONDS);
}
```

The example only runs a startup and shutdown cycle. Without Reverse Connect targets, the guard is redundant because startup already fails when nothing binds. A service application does its work, or waits for its own shutdown signal, inside the `try`. Report readiness only after startup succeeds.

Once the server owns the namespace, do not call `namespace.startup()` or `namespace.shutdown()`.

If shutdown also fails, this fragment loses the startup exception. Production error reporting should keep both, for example as a suppressed exception.

Startup does not require every configured endpoint. It logs a warning and omits a secure endpoint when:

- its security provider is unusable
- managed certificate selection finds no compatible identity
- an enhanced policy rejects an incompatible fixed certificate

An individual bind failure is also logged without necessarily failing startup. Startup fails with `Bad_ConfigurationError` when nothing binds and no Reverse Connect target is schedulable, or when Session-capable endpoint selection keys collide.

Before reporting readiness for inbound connections, compare `getBoundEndpoints()` with the listening endpoints you require, especially secured ones. A None endpoint can bind while an unusable secure endpoint is omitted. Advertisements can still include configurations that failed to bind.

Participants start in registration order, after core facilities are ready and before the server listens. If startup fails, only participants whose startup completed normally get a rollback shutdown, in reverse order. A participant that throws must clean up its own partial allocations. Registering a participant twice, or after startup begins, is an error.

Shutdown rejects new Sessions, stops Reverse Connect activity, unbinds endpoints, and closes Sessions. It tears down application participants before the standard address space. Every started participant gets a cleanup attempt. The first cleanup failure completes the shutdown future exceptionally, and later failures are attached to it as suppressed exceptions.

Timing out or cancelling a returned future does not cancel the underlying lifecycle work. A participant may request shutdown from its startup callback but must not wait for the returned future. Before startup, `removeLifecycleParticipant(...)` transfers ownership back to the application.

A server instance is terminal after failure or shutdown. Calling `startup()` again can return the original future but does not restart the listener. To restart, build a new server and new owned resources.

## Examples and reference

- [Endpoint, identity, and limits fixture](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/server/WikiServerConfigurationTest.java)

- [Runnable fixture: WikiServerLifecycleTest](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/server/WikiServerLifecycleTest.java)

- [Configuration and limits](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/OpcUaServerConfig.java)
- [Configuration builder and defaults](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/OpcUaServerConfigBuilder.java)
- [Server limits](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/OpcUaServerConfigLimits.java)
- [Lifecycle contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/OpcUaServer.java)
- [Complete endpoint setup](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleServer.java)

## Related pages

[Server SDK](Server) · [Server security](Server-Security) · [Deployment](Deployment)
