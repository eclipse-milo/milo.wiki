<a id="reverse-connect"></a>

Reverse Connect lets a server open the TCP socket to a listening client. The normal SecureChannel, certificate validation, Session, and user-authentication workflow follows.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Choose a connection shape

The client listener accepts a `ReverseHello` carrying a server URI and endpoint URL. These fields are unauthenticated routing hints. They select a candidate connection but do not prove which server connected. Restrict listener exposure and admission, then validate the peer normally when establishing the secured channel and Session.

At this baseline, Milo clients require client-initiated (forward) OPC TCP for ECC or RSA-DH Sessions. Of the bundled client transports, only `OpcTcpClientTransport` defers building channel-bound requests and supplies the active channel thumbprint. `ReverseTcpClientTransport` inherits an empty thumbprint, so it does not supply the binding that enhanced Session authentication requires. See [Transport extensions](Release-Notes-1.2.0#transport-extensions).

| Client entry point | Use and ownership |
| --- | --- |
| `ReverseConnectManager` plus selector | Known endpoint configuration, from discovery-first or out-of-band provisioning in a reverse-only network. The transport requests a new matching candidate when reconnecting. |
| Preclaimed `ReverseConnectConnection` | The application explicitly claims a pending candidate. The connection is one-shot, so a later reconnect needs another connection or client. Close an unused claim with `ReverseConnectConnection.close()`. |
| `DiscoveryFirstReverseConnectClient` | Discovers endpoints over one reverse connection, selects and configures the endpoint, then opens the production Session on a later connection. |
| `ReverseConnectAcceptor` | Repeats discovery-first handling for several servers on a shared listener, with admission control for duplicate and in-flight candidates. |

Supply at least one bind address. `startup()` binds synchronously and throws if binding fails. The manager defaults are:

- 5-second first-message timeout
- 30-second pending hold
- 64 pending candidates
- 1,024 retained candidate snapshots
- accept-all ReverseHello verifier

Configure admission deliberately. `registerSelector`, `claim(UUID)`, `reject(UUID, StatusCode, String)`, `addListener`, and `snapshot()` manage candidates. `OpcUaClient.createReverseConnect(...)` accepts either a manager and selector or a preclaimed connection.

Manager events distinguish socket acceptance, ReverseHello rejection, pending state, and claim. A later SecureChannel or Session failure appears on the client, not in the manager snapshot. The manager-backed transport can rearm after a failure.

## A complete local connection lifecycle

This helper takes a running local server and an `OpcUaClientConfig` already selected for it. It opens a loopback listener on an ephemeral port, adds a server target, reads a standard value over the reverse connection, and closes both sides of the workflow. Use an anonymous None endpoint only for a local test. For deployment, supply certificate identity, explicit trust, a secured endpoint, and user authentication as in [Client security](Client-Security).

<!-- snippet: snippets/FeatureSnippets.java#reverse -->
```java
static DataValue reverseRead(OpcUaServer server, OpcUaClientConfig config) throws Exception {
  try (var manager =
      ReverseConnectManager.builder()
          .addBindAddress(new InetSocketAddress("127.0.0.1", 0))
          .build()) {
    manager.startup();

    // The listener binds an ephemeral port. The server needs its URL to connect.
    var listenerAddress =
        (InetSocketAddress) manager.snapshot().listeners().get(0).boundAddress();
    String listenerUrl = "opc.tcp://127.0.0.1:" + listenerAddress.getPort();

    String endpointUrl = config.getEndpoint().getEndpointUrl();
    String serverUri = config.getEndpoint().getServer().getApplicationUri();
    OpcUaClient client =
        OpcUaClient.createReverseConnect(
            config,
            manager,
            ReverseConnectSelector.byServerUriAndEndpointUrl(serverUri, endpointUrl));

    ReverseConnectTargetHandle target =
        server.addReverseConnectTarget(
            ReverseConnectTarget.builder()
                .setClientListenerUrl(listenerUrl)
                .setEndpointUrl(endpointUrl)
                .setRegistrationPeriod(uint(1_000))
                .setConnectTimeout(uint(5_000))
                .build());

    try {
      client.connectAsync().get(10, TimeUnit.SECONDS);
      DataValue value =
          client.readValue(0.0, TimestampsToReturn.Both, NodeIds.Server_ServerStatus_CurrentTime);
      if (!value.statusCode().isGood()) {
        throw new UaException(value.statusCode());
      }
      return value;
    } finally {
      try {
        client.disconnectAsync().get(10, TimeUnit.SECONDS);
      } finally {
        target.remove().get(10, TimeUnit.SECONDS);
      }
    }
  }
}
```

The client and server share one process only to make this example reproducible. In deployment they normally run separately. The server gets a client listener URL it can reach. The client keeps the expected server URI, endpoint selection, and security configuration. A loopback listener is reachable only from the same host, so choose the deployment address deliberately. In a reverse-only network, the client need not be able to dial the advertised server endpoint.

## Select, claim, and discover

A selector matches pending candidate metadata. A successful claim consumes the candidate and its one-shot registration. Manager-and-selector transports rearm as needed. Raw registrations and preclaimed connections do not form a reusable connection pool.

If no matching server arrives, the connection stays pending. `Future.get(timeout)` only ends the caller's wait. Cancelling the `OpcUaClient.connectAsync()` future does not reach the transport. Neither removes the selector, so a later matching server can still be claimed and open a Session.

When your deadline passes or a connection fails, call `OpcUaClient.disconnectAsync()` to remove the selector and stop rearming. A matching server that arrives after disconnect stays pending and unclaimed. Closing the manager releases the listener port.

`registerSelector` returns a `ReverseConnectRegistration`. Cancelling its `connectionFuture()` or completing it exceptionally, including through `orTimeout`, removes the selector and closes any claim that can no longer be delivered. The `CLAIMED` state records an ownership reservation, so wait for the connection future before using the connection.

You own a delivered `ReverseConnectConnection`. Pass it to `OpcUaClient.createReverseConnect(config, connection)` or close it. To abandon a registration, cancel its future and close any connection it already delivered. `ReverseConnectRegistration.close()` removes only an unmatched selector. A racing claim can still deliver a connection afterward, which you must use or close.

A discovery-first workflow consumes its first reverse channel to run GetEndpoints, then opens the production Session on the next matching reverse connection. Use `setDiscoverySelector`, `setEndpointSelector`, and `setClientConfig` to override the defaults and select the intended peer, secured endpoint, identity, and trust. The server must keep making attempts after the discovery connection closes. Do not try to turn a consumed discovery socket into the production Session.

To abandon a discovery-first attempt, cancel the future returned by `DiscoveryFirstReverseConnectClient.connectAsync()`. Use explicit cancellation to enforce a deadline. Applying `orTimeout` to this future completes it exceptionally without running its cancellation cleanup. A successful cancellation closes the discovery registration and any claimed discovery connection, and disconnects any production client the helper created. If the future already delivered a client, you own and must disconnect it.

By default, the discovery-first client and the acceptor:

- accept any candidate
- select a None endpoint that allows anonymous activation
- create an anonymous client with Session endpoint validation disabled

Deployments must override these defaults and set `setSessionEndpointValidationEnabled(...)` deliberately.

For a shared listener, use the acceptor's hooks for candidate selection, client configuration, and deduplication. Its default server-URI key is an admission key, not an authenticated identity. Track accepted client lifecycles, and handle duplicate and failed candidates. Stop acceptance before shutting down clients and the listener.

## Configure server targets and retries

Use `OpcUaServerConfigBuilder.addReverseConnectTarget` or `setReverseConnectTargets` before startup, or `server.addReverseConnectTarget` at runtime. The target endpoint URL must match a configured opc.tcp endpoint by full URL or path. An unusable endpoint or duplicate target ID throws `IllegalArgumentException`. Adding a target after the target manager shuts down throws `IllegalStateException`.

A target has these settings:

- client listener URL
- server endpoint URL advertised in ReverseHello
- connect timeout, default `uint(5_000)` (5 seconds)
- registration period, default `uint(30_000)` (30 seconds)
- enabled and paused state, default enabled and unpaused
- retry policy, default `registrationPeriod()`

`setRegistrationPeriod`, `setConnectTimeout`, and `fixedDelay` take `UInteger` milliseconds. `updateReverseConnectTarget` keeps the target's ID, cancels in-flight work, and leaves active channels open.

The target manager owns retries and keeps at most one in-flight attempt per target. The returned handle supports `pause`, `resume`, `trigger`, `snapshot`, and `remove`. Await asynchronous control operations when later work depends on them. Pausing cancels scheduled and in-flight attempts but leaves existing channels open. Removal also closes tracked active channels. `trigger` is ignored while disabled, paused, stopped, or already pending.

A return from `addReverseConnectTarget` does not mean a Session was opened. Report actual progress from snapshots and `addReverseConnectTargetListener` events, including CONNECTING, HANDOFF, CLIENT_ERROR, FAILED, CANCELLED, and CLOSED.

Do not create a second application retry loop that races the target manager. The built-in retry policies are `registrationPeriod()` and `fixedDelay(UInteger)`. Exponential backoff requires a custom `ReverseConnectRetryPolicy`. Choose delays that limit network pressure while the listener is down. The connect timeout, candidate hold timeout, SecureChannel timeout, Session activation, and application wait deadline each describe a different failure stage.

## Security and shutdown

Reverse Connect changes who dials TCP, not who trusts whom. Keep validating:

- server certificate chains
- host and application identity under the selected endpoint policy
- client application identity
- Session user permissions

A socket accepted through a firewall is not an authorization decision.

To shut down:

1. Stop accepting new application work.
2. Disconnect owned clients.
3. Remove server targets that should not reconnect.
4. Shut down the manager or acceptor you own.

A shared manager outlives any one client, so that client's ordinary cleanup must not close it. Manager shutdown does not close claimed channels. Perform timeout and cancellation cleanup explicitly.

Validate interoperability and routing for each peer and network deployment.

## Examples and reference

- [ReverseConnectExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReverseConnectExample.java): discovery-first against the local ExampleServer, with a localhost:48060 listener and None endpoint.
- [Shared-listener example](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReverseConnectSharedListenerExample.java): two local ExampleServers on 12686/12687 share an acceptor keyed by ServerUri.

- [Sample source: FeatureSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/FeatureSnippets.java)

- [ReverseConnectManager listener and candidate lifecycle](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/reverse/ReverseConnectManager.java)
- [Discovery-first client](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/reverse/DiscoveryFirstReverseConnectClient.java)
- [Shared acceptor](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/reverse/ReverseConnectAcceptor.java)
- [Server target configuration](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/reverse/ReverseConnectTarget.java)
- [Server target controls](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/reverse/ReverseConnectTargetHandle.java)
- [Transport architecture and contributor details](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/docs/features/reverse-connect.md)

## Related pages

[Client SDK](Client) · [Server SDK](Server) · [Client security](Client-Security) · [Server security](Server-Security)
