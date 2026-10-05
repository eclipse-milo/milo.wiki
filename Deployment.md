<a id="deployment"></a>

> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

When you deploy an application that embeds Milo, decide who owns its network configuration, persisted security material, and runtime resources. First make its [client](First-Client) or [server](First-Server) workflow pass locally. Then verify the same operations from the real client network with deployment security enabled.

<a id="planned-coverage"></a>

## Bind and advertised addresses

The server bind address selects local interfaces. The advertised hostname tells clients where to connect. `EndpointConfig` also uses its `bindPort` in the advertised URL. There is no separate advertised-port setting. The defaults bind and advertise `localhost:12685`.

If a container or NAT maps a different external port, the advertised port is wrong for clients using that mapping. Keep internal and external ports equal, or set up an explicit client URL override with `EndpointUtil.updateUrl(...)` as described in [Client connecting](Client-Connecting).

A wildcard bind address such as `0.0.0.0` is not a destination to advertise. A container hostname, loopback address, or private DNS name can work inside one environment yet fail for a remote client.

Keep client-resolvable names, routing, firewall rules, and certificate subject alternative names consistent. Check both the initial discovery URL and the endpoint discovery returns. If GetEndpoints succeeds and the connection then fails, the selected advertised endpoint is often unreachable. Rewriting an endpoint URL for a known NAT arrangement does not authenticate a peer, so keep the intended identity and trust checks.

GetEndpoints prefers endpoints whose advertised hostname matches the hostname in the discovery request URL. If none match, it returns every endpoint eligible for the requested transport profiles. Discovery does not substitute the request hostname into an endpoint URL, so configure an `EndpointConfig` for each hostname clients should discover.

OPC TCP connection limits are enabled process-wide by default. For non-loopback remote addresses, the defaults allow:

- 4 connection attempts per 1,000 ms
- 100 concurrent connections per address
- 10,000 concurrent connections in total

Clients behind one NAT or proxy share one address budget. Loopback is exempt, so a loopback load test does not exercise these limits. To tune them, set the `Stack.ConnectionLimits.RATE_LIMIT_*` fields before the first server transport binds, when the shared rate limiter captures the values.

The Hello deadline, set separately with `OpcTcpServerTransportConfigBuilder.setHelloDeadline(...)`, defaults to 10,000 ms.

For Reverse Connect, allow the server to reach the client's listener and configure routing selectors. The SecureChannel and Session that follow still need normal peer and user validation. See [Reverse Connect](Reverse-Connect).

## Persist identities and trust

Generate or provision an application's identity once, store its private key securely, and reuse it across restarts. A new identity at every launch breaks established trust. Also persist certificate chains, trusted and issuer certificates, CRLs where used, and enrollment state. Distinguish rejected certificates in quarantine from certificates an administrator has approved.

A `DefaultCertificateManager` registers groups but does not own their backing resources. Initialize file stores and trust-list managers before use, coordinate updates, and close their watchers only after clients and servers stop using them. Removing a group from the manager does not close it. When several processes or store instances can update a keystore, the application must coordinate writers.

`FileBasedTrustListManager` logs write and delete failures at ERROR instead of returning them to the caller. A reload that cannot list a directory keeps the previous snapshot and logs WARN. Alert on these logs. When persistence must be confirmed, read the backing directories after administrative updates, because an in-memory update does not prove durable storage.

Test certificate renewal with existing and new connections, and confirm that an untrusted replacement stays rejected. GDS Pull does not schedule or install certificates automatically. See [Server security](Server-Security), [Client security](Client-Security), and [GDS client](GDS-Client).

## Shutdown and restart

Before startup, register namespace and device owners with `server.addLifecycleParticipant(...)`. The server starts them in registration order and stops them in reverse. Do not also start or stop registered participants yourself.

1. Stop accepting new application work. Stop application-owned enrollment, registration, and device tasks that can create more work.
2. Delete subscriptions and other resources whose immediate cleanup matters. Then disconnect clients with `disconnect()` or await `disconnectAsync()`, including clients whose connection attempt failed. Stop accepting or creating Reverse Connect work according to the listener and target ownership described in the Reverse Connect guide.
3. Await `server.shutdown()`. This also stops its registered lifecycle participants.
4. Close application-owned stores, trust-list watchers, listeners, and executors after their users have stopped. Keep these cleanup paths active after a partial startup failure.
5. At final process shutdown, after every Milo component has stopped, call `Stack.releaseSharedResources()`. Never call it while another client or server in the process still needs the shared resources.

An `OpcUaServer` instance is single-use. Later startup calls return the same future, and a stopped or failed instance is not restarted. Construct a new server to restart.

An `AbstractLifecycle` whose startup throws becomes stopped. A later shutdown does not call its shutdown hook, so the startup implementation must release resources it acquired before failing.

A failed `connect()` or `connectAsync()` does not stop the client. It keeps trying to connect, including configured endpoint-resolution work. Put disconnect in the cleanup path even when the initial connection failed.

Use bounded waits and record cleanup failures. An interrupted or timed-out shutdown does not prove resources closed, so the application needs its own policy for it. Preserve the original failure when reporting additional cleanup failures.

## Deployment verification

First compare `server.getBoundEndpoints()` with the intended endpoint configurations. When an endpoint fails to bind, the server logs WARN "Failed to bind endpoint" and skips it. Startup can still succeed if another endpoint binds or a Reverse Connect target can be scheduled.

Advertisements come from resolved endpoints, not the bound set, so a failed bind can leave an advertised URL with no listener. Check both the bound set and the discovery results. For endpoints excluded during certificate or policy resolution, look for WARN "Omitting endpoint advertisement".

With the deployed endpoint and intended user identity:

- browse the expected namespace
- read a known value with Good status
- write only a designated writable test Node
- receive a data notification

Check that a restricted user is denied an operation. Repeat after an application restart to confirm stable NodeIds, persisted identity and trust, and expected subscription recovery. Repeat after a peer restart and a deliberate network interruption to verify how the application handles gaps and uncertain operation outcomes.

Record the Milo and JDK versions, application revision, endpoint policy and mode, requested and revised limits, data quality, and shutdown outcome.

Supply an SLF4J logging implementation suited to the hosting application. At server class initialization, INFO logs record Java, Stack, and Server SDK versions. Endpoint startup logs "Binding endpoint" at INFO. For certificate-path rejection details, enable DEBUG on `org.eclipse.milo.opcua.stack.core.security.DefaultServerCertificateValidator` during the investigation. See [Diagnostics and Wireshark](Diagnostics-and-Wireshark) for log categories and capture handling.

Measure service latency, queue behavior, and resource use under the intended workload before tuning. This guide does not prescribe a container image, service manager, or universal JVM sizing rule.

## Examples and reference

Use [First Client](First-Client) for finite client work and [First Server](First-Server) for registered participants, awaited shutdown, and final shared-resource cleanup. [ExampleServer](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleServer.java) shows a broader address space, but starts its namespaces itself and stops them before server shutdown. Its `main()` neither calls its shutdown method nor releases shared stack resources. Treat the first tutorials as the lifecycle reference.

- [OpcUaServer lifecycle](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/OpcUaServer.java)
- [Certificate/storage contracts](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/security/package-info.java)
- [Shared resource cleanup](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/Stack.java)
- [Endpoint URL and defaults](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/EndpointConfig.java)
- [Discovery host selection](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/servicesets/impl/DefaultDiscoveryServiceSet.java)
- [Process-wide connection limiter](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/transport/src/main/java/org/eclipse/milo/opcua/stack/transport/server/tcp/RateLimitingHandler.java)
- [Transport Hello deadline](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/transport/src/main/java/org/eclipse/milo/opcua/stack/transport/server/tcp/OpcTcpServerTransportConfigBuilder.java)
- [Trust-list persistence and reload](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/security/FileBasedTrustListManager.java)
- [Client connection and disconnection contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClient.java)

## Related pages

[Reference](Reference) · [Server configuration](Server-Configuration) · [Server security](Server-Security) · [Troubleshooting](Troubleshooting) · [Client connecting](Client-Connecting) · [Diagnostics and Wireshark](Diagnostics-and-Wireshark)
