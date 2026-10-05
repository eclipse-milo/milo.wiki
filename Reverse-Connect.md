<a id="reverse-connect"></a>

Reverse Connect lets a server open the TCP socket to a listening client. The normal SecureChannel, certificate validation, Session, and user-authentication workflow follows.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Choose a connection shape

The client listener accepts `ReverseHello` containing a server URI and endpoint URL. These fields are unauthenticated routing hints. They select a candidate connection; they do not prove which server connected. Restrict listener exposure and admission, then validate the peer normally when establishing the secured channel and Session.

Milo clients require client-initiated (forward) OPC TCP for ECC or RSA-DH Sessions at this baseline. Of the bundled client transports, only `OpcTcpClientTransport` defers channel-bound request construction and supplies the active channel thumbprint. `ReverseTcpClientTransport` inherits an empty thumbprint, so it does not supply the binding required by enhanced Session authentication. See [Transport extensions](Release-Notes-1.2.0#transport-extensions).

| Client entry point | Use and ownership |
| --- | --- |
| `ReverseConnectManager` plus selector | Known endpoint configuration, supplied by discovery-first or out-of-band provisioning in a reverse-only network; the transport requests a new matching candidate when reconnecting. |
| Preclaimed `ReverseConnectConnection` | An application explicitly claims a pending candidate. The connection is one-shot; later reconnect requires another connection/client. Close an unused claim with `ReverseConnectConnection.close()`. |
| `DiscoveryFirstReverseConnectClient` | Discover endpoints over one reverse connection, select/configure the endpoint, then wait for a later connection for the production Session. |
| `ReverseConnectAcceptor` | Repeat discovery-first handling for several servers on a shared listener, with duplicate/in-flight admission control. |

Supply at least one bind address. `startup()` binds synchronously and throws on a bind failure. Defaults are a 5-second first-message timeout, a 30-second pending hold, 64 pending candidates, 1,024 retained snapshots, and an accept-all ReverseHello verifier. Configure admission deliberately. `registerSelector`, `claim(UUID)`, `reject(UUID, StatusCode, String)`, `addListener`, and `snapshot()` manage candidates; `OpcUaClient.createReverseConnect(...)` accepts either manager/selector or a preclaimed connection. Manager events distinguish socket acceptance, ReverseHello rejection, pending state, and claim. Later SecureChannel or Session failure appears on the client, not the manager snapshot; the manager-backed transport can rearm after failure.

## A complete local connection lifecycle

This helper takes a running local server and a previously selected `OpcUaClientConfig` for that server. It opens an ephemeral loopback listener, adds a server target, reads a standard value over the reverse connection, and closes both sides of the reverse workflow. The fixture supplies an anonymous None endpoint solely for the local test. For deployment, supply certificate identity, explicit trust, an appropriate secured endpoint, and user authentication as in [Client security](Client-Security).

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

The client and server are in one process only to make this example reproducible. In deployment they normally run separately: the server receives the reachable client listener URL, while the client retains the expected server URI, endpoint selection, and security configuration. A loopback listener is reachable only from the same host; choose a deployment address deliberately. The advertised server endpoint need not be directly dialable from the client in a reverse-only network.

## Select, claim, and discover

A selector matches pending candidate metadata. A successful claim consumes the candidate and its one-shot registration. Manager-plus-selector transports rearm as needed; raw registrations and preclaimed connections do not form a reusable connection pool.

If no matching server arrives, connection remains pending. `Future.get(timeout)` only ends the caller's wait, and cancelling the `OpcUaClient.connectAsync()` future does not reach the transport. Neither removes the selector, so a later matching server can still be claimed and open a Session. When your deadline passes or a connection fails, call `OpcUaClient.disconnectAsync()` to remove the selector and stop rearming. The fixture checks that a matching server arriving after disconnect stays pending rather than claimed, and that manager close releases the listener port.

For a `ReverseConnectRegistration` returned by `registerSelector`, cancelling or exceptionally completing `connectionFuture()` (including `orTimeout`) removes the selector and closes a claim that can no longer be delivered. `CLAIMED` records an ownership reservation; wait for the connection future before using the connection.

You own a delivered `ReverseConnectConnection`. Pass it to `OpcUaClient.createReverseConnect(config, connection)` or close it. To abandon a registration, cancel its future and close any connection already delivered. `ReverseConnectRegistration.close()` removes only an unmatched selector; a racing claim can still deliver a connection afterward, which you must use or close.

A discovery-first workflow consumes its first reverse channel to run GetEndpoints. Override `setDiscoverySelector`, `setEndpointSelector`, and `setClientConfig` to select the intended peer, secured endpoint, identity and trust, then wait for the next matching reverse connection to open the production Session. The server must continue making attempts after the discovery connection closes. Do not try to turn a consumed discovery socket into the production Session.

To abandon a discovery-first attempt, cancel the future returned by `DiscoveryFirstReverseConnectClient.connectAsync()`. Use explicit cancellation for a deadline; applying `orTimeout` to this discovery-first future completes it exceptionally without running its cancellation cleanup. Successful cancellation closes the discovery registration and any claimed discovery connection, and disconnects a production client the helper created. If the future has already delivered a client, you own it and must disconnect it.

Discovery-first and acceptor defaults accept any candidate, select a None endpoint allowing anonymous activation, and create an anonymous client with Session endpoint validation disabled. Deployments must override those selectors/configuration and deliberately set `setSessionEndpointValidationEnabled(...)`. For a shared listener, use the acceptor's candidate selection, client configuration, and deduplication hooks. Its default server-URI key is an admission key, not authenticated identity. Track accepted client lifecycles, handle duplicate/failed candidates, and stop acceptance before shutting down clients and the listener.

## Configure server targets and retries

Use `OpcUaServerConfigBuilder.addReverseConnectTarget` or `setReverseConnectTargets` before startup, or `server.addReverseConnectTarget` at runtime. The target endpoint URL must match a configured opc.tcp endpoint by full URL or path. An unusable endpoint or duplicate target ID throws `IllegalArgumentException`; adding after target-manager shutdown throws `IllegalStateException`. A target includes the client listener URL, the server endpoint URL advertised in ReverseHello, connection timeout, registration period, enabled/paused state, and retry policy. Defaults are a 30-second registration period, 5-second connect timeout, enabled and unpaused state, and `registrationPeriod()` retry policy. `setRegistrationPeriod`, `setConnectTimeout`, and `fixedDelay` take `UInteger` milliseconds. The registration-period and connect-timeout defaults are `uint(30_000)` and `uint(5_000)`, respectively. `updateReverseConnectTarget` retains its ID, cancels in-flight work, and leaves active channels open.

The target manager owns retries and keeps at most one in-flight attempt per target. The returned handle supports `pause`, `resume`, `trigger`, `snapshot`, and `remove`; asynchronous control operations should be awaited when subsequent work depends on them. Pause cancels scheduled and in-flight attempts while leaving existing channels open. Removal also closes tracked active channels. `trigger` is ignored while disabled, paused, stopped, or already pending. Use snapshots and `addReverseConnectTargetListener` events, including CONNECTING, HANDOFF, CLIENT_ERROR, FAILED, CANCELLED, and CLOSED, to report actual progress instead of assuming `addReverseConnectTarget` means a Session was opened.

Do not create a second application retry loop that races the target manager. Built-in retry policies are `registrationPeriod()` and `fixedDelay(UInteger)`; exponential backoff requires a custom `ReverseConnectRetryPolicy`. Choose delays that bound network pressure while the listener is down. Connection timeout, candidate hold timeout, SecureChannel timeout, Session activation, and application wait deadline describe different failure stages.

## Security and shutdown

Reverse Connect changes who dials TCP, not who trusts whom. Continue validating server certificate chains, host/application identity under the selected endpoint policy, client application identity, and Session user permissions. A matching server URI in ReverseHello is insufficient. A socket accepted through a firewall is not an authorization decision.

Stop accepting new application work, disconnect owned clients, remove server targets that should not reconnect, and shut down the manager/acceptor you own. A shared manager outlives any one client and must not be closed by that client's ordinary cleanup. Call `ReverseConnectConnection.close()` on preclaimed connections that cannot be used. Manager shutdown does not close claimed channels. Perform timeout and cancellation cleanup explicitly. The local fixture establishes API behavior; each peer and network deployment still needs interoperability and routing validation.

## Examples and reference

- [ReverseConnectExample](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReverseConnectExample.java): discovery-first against the local ExampleServer, with a localhost:48060 listener and None endpoint.
- [Shared-listener example](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReverseConnectSharedListenerExample.java): two local ExampleServers on 12686/12687 share an acceptor keyed by ServerUri.

- [Runnable fixture: WikiFeatureReverseTest](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiFeatureReverseTest.java)

- [ReverseConnectManager listener and candidate lifecycle](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/reverse/ReverseConnectManager.java)
- [Discovery-first client](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/reverse/DiscoveryFirstReverseConnectClient.java)
- [Shared acceptor](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/reverse/ReverseConnectAcceptor.java)
- [Server target configuration](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/reverse/ReverseConnectTarget.java)
- [Server target controls](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/reverse/ReverseConnectTargetHandle.java)
- [Transport architecture and contributor details](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/docs/features/reverse-connect.md)

## Related pages

[Client SDK](Client) · [Server SDK](Server) · [Client security](Client-Security) · [Server security](Server-Security)
