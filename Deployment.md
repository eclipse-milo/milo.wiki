<a id="deployment"></a>

> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

Deploy the application that embeds Milo with explicit ownership of network configuration, persisted security material, and runtime resources. First make its [client](First-Client) or [server](First-Server) workflow pass locally, then verify the same operations from the actual client network with deployment security enabled.

<a id="planned-coverage"></a>

## Bind and advertised addresses

The server bind address selects local interfaces; the advertised hostname tells clients where to connect. `EndpointConfig` uses its `bindPort` in the advertised URL too, with no separate advertised-port setting. Defaults bind and advertise `localhost:12685`. If a container or NAT maps a different external port, the advertised port is wrong for those clients. Keep internal and external ports equal or arrange an explicit client URL override with `EndpointUtil.updateUrl(...)` as described in [Client connecting](Client-Connecting). A wildcard bind address such as `0.0.0.0` is not a destination to advertise. A container hostname, loopback address, or private DNS name can be reachable inside one environment and unusable by a remote client.

Configure client-resolvable names, routing, firewall rules, and certificate subject alternative names consistently. Check both the initial discovery URL and the endpoint returned by discovery. A successful GetEndpoints call followed by a connection failure often means that the selected advertised endpoint is unreachable. If a client rewrites an endpoint URL for a known NAT arrangement, preserve the intended identity/trust checks; rewriting an address does not authenticate a peer.

GetEndpoints prefers endpoints whose advertised hostname matches the hostname in the discovery request URL; if none match, it returns all endpoints eligible for the requested transport profiles. Configure an `EndpointConfig` for each hostname clients should discover. Do not assume discovery substitutes the request hostname into an endpoint URL.

OPC TCP connection limits are enabled process-wide by default. For non-loopback remote addresses, the defaults allow 4 connection attempts per 1,000 ms, 100 concurrent connections per address, and 10,000 concurrent connections in total. Clients behind one NAT or proxy share an address budget. Tune the `Stack.ConnectionLimits.RATE_LIMIT_*` fields before the first server transport binds; the shared rate limiter then captures those values. Loopback is exempt from these limits, so a loopback load test does not exercise them. The Hello deadline is separately configured by `OpcTcpServerTransportConfigBuilder.setHelloDeadline(...)` and defaults to 10,000 ms.

For Reverse Connect, allow the server to reach the client's listener and configure routing selectors. The subsequent SecureChannel and Session still require normal peer and user validation. See [Reverse Connect](Reverse-Connect).

## Persist identities and trust

Generate or provision an application's identity once, store its private key securely, and reuse it across restarts. Generating a new identity at every launch breaks established trust. Persist certificate chains, trusted/issuer certificates, CRLs where used, and enrollment state. Distinguish rejected certificates in quarantine from certificates an administrator has approved.

A `DefaultCertificateManager` registers groups; it does not own their backing resources. Initialize file stores and trust-list managers before use, coordinate updates, and close their watchers only after clients/servers stop using them. Removing a group from the manager does not close it. When several processes or store instances can update a keystore, the application must coordinate writers. `FileBasedTrustListManager` logs write and delete failures at ERROR rather than returning them to the caller. A reload that cannot list a directory keeps the previous snapshot and logs WARN. Alert on these logs and read the backing directories after administrative updates when persistence must be confirmed; an in-memory update alone does not prove durable storage.

Test certificate renewal with existing and new connections and confirm that an untrusted replacement remains rejected. GDS Pull does not schedule or install certificates automatically. See [Server security](Server-Security), [Client security](Client-Security), and [GDS client](GDS-Client).

## Shutdown and restart

Before startup, register namespace/device owners with `server.addLifecycleParticipant(...)`. The server starts them in registration order and stops them in reverse order. Do not also start or stop registered participants independently.

1. Stop accepting new application work and stop application-owned enrollment, registration, and device tasks that can create more work.
2. Delete subscriptions or other resources whose immediate cleanup matters, then disconnect clients with `disconnect()` or await `disconnectAsync()`, including clients whose connection attempt failed. Stop accepting or creating Reverse Connect work according to the listener/target ownership described in that guide.
3. Await `server.shutdown()`. This also stops its registered lifecycle participants.
4. Close application-owned stores, trust-list watchers, listeners, and executors after their users have stopped. Keep cleanup paths active after partial startup failure.
5. At final process shutdown, after every Milo component has stopped, call `Stack.releaseSharedResources()`. Never do this while another client or server in the process still needs them.

An `OpcUaServer` instance is single-use: startup returns the same future on later calls, and a stopped or failed instance is not restarted. Construct a new server for a restart. An `AbstractLifecycle` whose startup throws becomes stopped; its startup implementation must release resources it acquired before failing because a later shutdown does not call its shutdown hook.

A failed `connect()` or `connectAsync()` does not stop the client: it continues trying to connect, including configured endpoint-resolution work. Put disconnect in the cleanup path even when the initial connection failed. Apply bounded waits and record cleanup failures. An interrupted or timed-out shutdown needs an application-specific policy; it is not proof that resources closed. Preserve the original failure when reporting additional cleanup failures.

## Deployment verification

First compare `server.getBoundEndpoints()` with the intended endpoint configurations. A bind failure logs WARN "Failed to bind endpoint" and is skipped; startup can still succeed if another endpoint binds or a Reverse Connect target can be scheduled. Advertisements come from resolved endpoints, not the bound set, so a failed bind can leave an advertised URL without a listener. Check both the bound set and discovery results, and investigate WARN "Omitting endpoint advertisement" for endpoints excluded during certificate/policy resolution.

Use the deployed endpoint and intended user identity to browse the expected namespace, read a known value with Good status, write only a designated writable test Node, and receive a data notification. Check a denied operation with a restricted user. Repeat after application restart to confirm stable NodeIds, persisted identity/trust, and expected subscription recovery behavior. Repeat after peer restart and a deliberate network interruption to verify the application's handling of gaps and uncertain operation outcomes.

Record the Milo/JDK versions, application revision, endpoint policy/mode, requested and revised limits, data quality, and shutdown outcome. Supply an SLF4J logging implementation suited to the hosting application. At server class initialization, INFO logs record Java, Stack, and Server SDK versions. Endpoint startup logs "Binding endpoint" at INFO; missing bindings and omitted advertisements log WARN. Alert on trust-list persistence errors at ERROR. For certificate-path rejection details, enable DEBUG on `org.eclipse.milo.opcua.stack.core.security.DefaultServerCertificateValidator` for the investigation. See [Diagnostics and Wireshark](Diagnostics-and-Wireshark) for log categories and capture handling. Measure service latency, queue behavior, and resource use under the intended workload before tuning. This guide does not prescribe a container image, service manager, or universal JVM sizing rule.

## Examples and reference

Use [First Client](First-Client) for finite client work and [First Server](First-Server) for registered participants, awaited shutdown, and final shared-resource cleanup. [ExampleServer](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleServer.java) demonstrates a broader address space, but starts namespaces itself and stops them before server shutdown. Its `main()` does not invoke its shutdown method or release shared stack resources. Use the first tutorials as the lifecycle reference.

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
