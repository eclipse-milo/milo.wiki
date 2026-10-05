<a id="server-discovery"></a>

Advertise reachable endpoints and treat Local Discovery Server registration as application-owned work.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Discover endpoints before opening a Session

Configure advertised hosts and ports as in [Configuration](Server-Configuration), then start the server. `FindServers` returns application descriptions and discovery URLs. `GetEndpoints` returns endpoint descriptions, including security policy, mode, certificate, and user-token choices. Neither service creates an authenticated Session.

For a reachable local `discoveryUrl`, use the client SDK's discovery helper. Import `org.eclipse.milo.opcua.sdk.client.DiscoveryClient`, `org.eclipse.milo.opcua.stack.core.types.structured.EndpointDescription`, `java.util.List`, and `java.util.concurrent.TimeUnit`.

<!-- snippet: snippets/ServerSnippets.java#discovery -->
```java
List<EndpointDescription> endpoints =
    DiscoveryClient.getEndpoints(discoveryUrl).get(10, TimeUnit.SECONDS);
```

The result is a list of endpoint descriptions, not an established connection. The returned future can fail with transport or service errors, and the bounded wait can time out. The static helper owns its temporary transport and disconnects it. Then select an endpoint, validate it, and establish a Session as usual. See [Client connecting](Client-Connecting).

Default discovery prefers advertised endpoints whose hostname matches the requested URL. If none match, it falls back to all profile-compatible endpoints. GetEndpoints excludes URLs ending in `/discovery`. The static helper filters by the transport profile inferred from the URL scheme. An unexpected URL can therefore be a fallback advertisement, not evidence of successful routing.

FindServers returns this server and any explicitly configured additional application descriptions. To supply them, override `ServiceSets.createDiscoveryServiceSet(...)` to return `new DefaultDiscoveryServiceSet(server, supplier)` when constructing the server. See the linked `OpcUaServer` constructor and discovery service APIs. On the default Milo server, `FindServersOnNetwork`, `RegisterServer`, and `RegisterServer2` return `Bad_ServiceUnsupported`. The message types exist, but the server is not an LDS registry or multicast discovery implementation.

## LDS registration boundary

The server API has no automatic LDS registration or renewal lifecycle. `DiscoveryClient.registerServer(RegisteredServer)` sends the request asynchronously, but the baseline helper cannot establish conforming authenticated LDS registration. It has no high-level RegisterServer2 lifecycle either.

`DiscoveryClient` supplies no application certificate identity and uses an insecure peer validator. OPC UA requires both registration services to use a SecureChannel that authenticates the client. RegisterServer also requires the registered ServerUri to match the channel certificate's application URI. These are protocol requirements, not optional LDS preferences. See [RegisterServer](https://reference.opcfoundation.org/Core/Part4/v105/docs/5.5.5.1) and [RegisterServer2](https://reference.opcfoundation.org/Core/Part4/v105/docs/5.5.6.1).

At this baseline, the SDK therefore has no ready-to-use conforming LDS registration client. Use an independently maintained registration implementation or a separately developed authenticated transport integration, and validate it against the actual LDS, not a fake responder.

An application implementing registration needs this sequence:

1. Provision and start its actual server endpoints. Build a `RegisteredServer` with stable ServerUri, ProductUri, localized names, Server application type, reachable discovery URLs, any applicable semaphore-file path, and `IsOnline=true`.
2. Connect to the configured LDS with its required trust and security policy. Send the registration and check the service result. Do not mark the server registered just because the socket connected.
3. For manually launched servers, renew at a configurable interval of at most ten minutes while accepting connections. After a failure, retry after about one second, then back off toward the normal interval, as [RegisterServer](https://reference.opcfoundation.org/Core/Part4/v105/docs/5.5.5.1) specifies. Keep one renewal owner, use bounded requests with retry and backoff, and update changed discovery URLs deliberately. Monitor rejection and expired registration separately from local server health.
4. During shutdown, stop new renewal tasks, send `IsOnline=false` with the same ServerUri while the LDS connection is usable, then disconnect and close owned schedulers. Treat an unavailable LDS as a cleanup failure or a logged failed deregistration, according to application policy. Do not block local shutdown forever.

A semaphore file matters only if the LDS can see the same filesystem and the protocol and deployment use it. A local path in another container or machine is not a remote liveness signal. Removing a process or file does not replace a tested renewal and deregistration design.

## Network and operational checks

Advertise destinations clients can route to. An LDS can accept registration for an endpoint that clients still cannot reach. Check DNS, NAT mappings, certificate hostnames, firewall rules, and the difference between bind and advertised addresses. Verify discovered URLs from the client's network, not only from the server host.

Separate these stages when diagnosing failures:

| Observation | Next check |
| --- | --- |
| Discovery connection fails | Listener, discovery URL and path, DNS, TCP routing, firewall. |
| Empty or unexpected endpoint list | Advertised endpoints, requested profile filters, certificate and provider compatibility. |
| Endpoint discovered but secure connection fails | Certificate trust, SAN and application URI, policy, mode, and provider support. |
| Session activation fails | User token policy, credentials, identity validator. |
| Server runs but disappears from LDS | Renewal results, LDS expiry, registration identity, lifecycle owner. |

A local GetEndpoints check covers Milo discovery and address advertisement, not an external LDS product, secure registration policy, multicast discovery, or routing across your network. [Reverse Connect](Reverse-Connect) changes connection establishment but does not remove these checks.

## Examples and reference

- [Sample source: ServerSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ServerSnippets.java)

- [Discovery client and registration sender](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/DiscoveryClient.java)
- [Default discovery behavior](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/servicesets/impl/DefaultDiscoveryServiceSet.java)
- [OpcUaServer API and service-set construction](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/OpcUaServer.java)
- [Server endpoint setup](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleServer.java)
- [RegisteredServer fields](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/types/structured/RegisteredServer.java)

## Related pages

[Server SDK](Server) · [Client connecting](Client-Connecting) · [Reverse Connect](Reverse-Connect)
