<a id="diagnostics-and-wireshark"></a>

Diagnose failures at the service, Session, SecureChannel, and network layers without losing the context that connects them.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Collect evidence and select logs

Record the exact Milo and JDK versions, endpoint URL, security policy and mode, application URIs, user-token type, timing, and a small reproduction. Preserve exception causes, whole-service status, and per-operation results. Note whether the failure occurs during discovery, channel creation, Session activation, a service call, sampling, or recovery. A successful TCP connection does not prove a Session exists.

Milo uses SLF4J; the application's logging implementation and configuration decide what is recorded. Start with DEBUG for the narrow affected component and restore ordinary levels after capture.

| Category | Useful evidence |
| --- | --- |
| `org.eclipse.milo.opcua.sdk.client.SessionFsm` | Session creation, activation, recovery, Session service failures, and keep-alive failures. |
| `org.eclipse.milo.opcua.sdk.client.subscriptions` | Subscription and monitored-item synchronization and publishing behavior. |
| `org.eclipse.milo.opcua.sdk.server.sampling` | SDK sampling coordination. A group logs failures, stalled turns, and overruns under its concrete implementation class, so enable that application class's logger for a custom group such as `DeviceSamplingGroup`. |
| `org.eclipse.milo.opcua.stack.client.ChannelFsm` | Client channel connect, reconnect, and disconnect transitions. |
| `org.eclipse.milo.opcua.stack.transport` | Transport handler traffic, handshake processing, and transport errors. |
| `org.eclipse.milo.opcua.stack.core.security` | Certificate validation causes, including errors masked on the wire. |
| `org.eclipse.milo.opcua.stack.core.util.validation.CertificateValidationUtil` | Certificate path construction and suppressed-check warnings. |
| `org.eclipse.milo.opcua.stack.core.channel.WiresharkKeyLogWriter` | Key-file I/O failures. |

Use request timing and channel and Session identifiers to correlate the two peers. High-volume transport logging can affect timing and contain application data. Collect the smallest useful interval and redact user identities, credentials, payloads, and private environment details before sharing. Do not paste key-log contents into an issue or ordinary application logs.

## Server and Session diagnostics

The standard ServerDiagnostics subtree exposes summary counters and Session and subscription diagnostics. `Server.ServerDiagnostics.EnabledFlag` starts false and gates diagnostic values under ServerDiagnostics. Static diagnostics Variables remain browsable and readable, but return `Bad_OutOfService` while disabled. Per-Session diagnostic Objects and array entries exist only while enabled. Enabling creates entries for existing Sessions and Subscriptions; disabling removes them. A Write takes effect before returning, so browse again after changing the flag. Summary counters accumulate from server construction, including while the flag is false. Enabling later exposes totals since startup.

This helper receives the running `OpcUaServer` and a connected `OpcUaClient`. It unwraps the managed node, enables diagnostics on the server, and checks the remote CurrentSessionCount Read before using the value. Use `ServerDiagnosticsTypeNode` from `sdk.server.model.objects`, the usual client and server API imports, and built-in `DataValue` and `unsigned.UInteger`. The returned count includes the client performing the Read. The owning application must restore its intended EnabledFlag after collecting evidence.

```java
static UInteger enableAndReadSessionCount(OpcUaServer server, OpcUaClient client)
    throws UaException {
  var diagnostics =
      (ServerDiagnosticsTypeNode)
          server
              .getAddressSpaceManager()
              .getManagedNode(NodeIds.Server_ServerDiagnostics)
              .orElseThrow();
  diagnostics.setEnabledFlag(true);
  DataValue count =
      client.readValue(
          0,
          TimestampsToReturn.Neither,
          NodeIds.Server_ServerDiagnostics_ServerDiagnosticsSummary_CurrentSessionCount);
  if (!count.statusCode().isGood()) {
    throw new UaException(count.statusCode());
  }
  return (UInteger) count.value().value();
}
```

The server-side setter bypasses client authorization. Remote writes require a RoleMapper that grants ConfigureAdmin or SecurityAdmin (or an equivalent configured node permission). Session security diagnostics require SecurityAdmin and a SignAndEncrypt channel in the default RESTRICTED mode. Configure identities through [server role mapping](Server-Access-Control#identity-roles-and-effective-attributes).

| Result | Meaning and action |
| --- | --- |
| `Bad_OutOfService` | Diagnostics are disabled. An authorized application or user must enable them before reading their values. |
| `Bad_UserAccessDenied` | The Session lacks the required role. Encryption alone does not authorize a read or write. |
| `Bad_SecurityModeInsufficient` | The channel does not meet signing and encryption restrictions. This check precedes role checks, so both None and Sign-only fail for security diagnostics. |

`OpcUaServerConfigBuilder.setSessionSecurityDiagnosticsAccessMode(LEGACY)` lets every Session read security diagnostics and toggle EnabledFlag, subject to AccessRestrictions. The exposed information includes other Sessions' user identities and client certificates. Prefer RESTRICTED mode with an authorized diagnostic identity. `SamplingIntervalDiagnosticsArray` is removed at startup and is not available.

The local fixture checks disabled reads, an enabled CurrentSessionCount, encrypted anonymous denial for SessionSecurityDiagnosticsArray, and insufficient security on a None channel. The role and lifecycle rules above also follow the [server diagnostics contracts](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/diagnostics/objects/package-info.java). Persist selected metrics externally for trends across restarts.

## Opt in to a key log

A packet capture usually exposes transport framing while secured service payloads remain encrypted. `WiresharkKeyLogWriter` exports symmetric channel keys in Wireshark's OPC UA key-log format. It is disabled unless a `SecurityKeysListener` is configured. A None-policy channel does not derive these keys.

This helper selects Basic256Sha256 with SignAndEncrypt and performs a CurrentTime Read with key logging. Provide a fresh private `keyLogPath`, reachable discovery URL, application key pair and certificate chain, and a configured server certificate validator as in [Client security](Client-Security). The parent directory must exist. On POSIX systems, create an owner-only directory or pre-create an owner-only file; the writer appends and does not set file permissions. Otherwise the process umask controls the mode, which may allow other users to read it. `Path`, `TimeUnit`, and Java security types use their standard JDK packages. The complete fixture linked below supplies all Milo imports.

```java
static DataValue readWithKeyLog(
    Path keyLogPath,
    String discoveryUrl,
    KeyPair keyPair,
    X509Certificate[] certificateChain,
    CertificateValidator validator)
    throws Exception {
  try (var writer = new WiresharkKeyLogWriter(keyLogPath)) {
    OpcUaClient client =
        OpcUaClient.create(
            discoveryUrl,
            endpoints ->
                endpoints.stream()
                    .filter(
                        e ->
                            SecurityPolicy.Basic256Sha256.getUri()
                                .equals(e.getSecurityPolicyUri()))
                    .filter(e -> e.getSecurityMode() == MessageSecurityMode.SignAndEncrypt)
                    .findFirst(),
            transport -> {},
            config ->
                config
                    .setCertificateIdentity(keyPair, certificateChain)
                    .setCertificateValidator(validator)
                    .setSecurityKeysListener(writer));
    try {
      client.connectAsync().get(10, TimeUnit.SECONDS);
      return client.readValue(
          0, TimestampsToReturn.Both, NodeIds.Server_ServerStatus_CurrentTime);
    } finally {
      client.disconnectAsync().get(10, TimeUnit.SECONDS);
    }
  }
}
```

The client disconnect is awaited before the outer resource scope closes the writer. The same ordering applies on a server: stop channel activity and await shutdown before closing its key writer. A timeout reports failed cleanup; it does not cancel arbitrary in-flight transport work. If disconnect times out, the writer can close while the channel is still open and silently drop later renewal keys. Treat that capture as possibly incomplete. A cleanup exception can also replace the original exception in this simple helper.

The writer appends to an existing file and flushes each keyset. Prefer one fresh file per capture to avoid mixing channel and token identifiers from unrelated runs. Handshakes and renewals can add records; match the file to the capture and keep it open for the entire interval. A client writer records both directions for its channel. A server writer records both directions for every secured client channel while configured, which can expose traffic beyond the connection under investigation. No application private key is written, but the exported symmetric keys can reveal captured payloads and credentials.

Listener callbacks execute synchronously in channel processing. A slow listener delays the handshake and other channels on the same Netty event-loop thread. A throwing listener fails channel opening or renewal and closes the connection. Custom listeners must be thread-safe and return promptly; contain their errors and avoid unbounded I/O. The built-in writer logs I/O failures, so a successful Session alone does not prove the file was written.

`OpcUaClient.create` can throw `UaException` during discovery or endpoint selection. It retries discovery at a URL ending in `/discovery`, so a retry error can hide the original failure. If selection still finds no matching endpoint, the result is `Bad_ConfigurationError`. Connection failures and timeouts propagate from the waits. Since the writer opens first, discovery failure leaves an empty key file; the fixture verifies this for `Bad_ConnectionRejected`.

## Capture and inspect

1. Start a capture on the interface that carries the traffic before connecting. A local fixture needs loopback capture. Filter the configured OPC TCP port to keep the capture focused.
2. Run the secured operation with the key writer attached. Check the operation's status independently of the capture.
3. Disconnect the client or shut down the server, close the writer, and stop the capture. Keep the packet and key files paired.
4. Inspect with the matching key file and the correct server port. In TShark 4.4.19 the relevant preferences are `opcua.debug_file` (labeled "OPCUA debug file") and `opcua.tcp.port`. Decode As alone selects the dissector but does not set the port used to distinguish client keys from server keys.
5. Confirm the service request, matching response, and both service and operation statuses. Valid-looking key lines alone do not prove decryption.

The following complete command uses TShark 4.4.19. The `-V` option prints the decoded protocol fields, not only frame summaries. Set the two file paths and port to your capture. The validation mounted its paired files at `/capture`; run this command where those files are accessible. The GUI route was not tested.

```sh
tshark -r /capture/opcua.pcap -o opcua.tcp.port:12689 -o opcua.debug_file:/capture/opcua.keys -Y opcua -V
```

Match the CurrentTime NodeId (`i=2258`) and RequestHandle when inspecting the Read, since the client issues other Reads during initialization. None-policy discovery appears as a separate plaintext stream. OpenSecureChannel frames remain encrypted because they use asymmetric cryptography; successful symmetric service decryption does not decrypt those frames.

The local Basic256Sha256 with SignAndEncrypt capture was checked with tshark 4.4.19. It decoded the CurrentTime ReadRequest and matching ReadResponse, with a Good service result and a DateTime DataValue whose omitted StatusCode has the default Good value. The same packets remained encrypted without the key file, and neither decode reported malformed OPC UA packets. Only a client-side writer with this policy and analyzer combination was capture-validated. Server-side writers, renewals, and Reverse Connect captures were not validated by this run. Enhanced ECC and RSA-DH policy support in Milo does not establish decryption support in the chosen Wireshark release. Keep the capture-tool version, policy, and actual decoded result with your validation evidence.

If requests decode but responses appear as ServiceId 0 or malformed packets, check the server-port preference first. Also check capture completeness, whether the file contains the channel's current token, and whether a reconnect or renewal happened after the writer closed. Distinguish a decoder or dissector limitation from a Milo service failure. Packet loss and truncated capture snap lengths can also prevent reassembly.

## Handle capture resources

Restrict the capture, key log, and decoded output to the people performing the diagnosis. The verbose output can include Session authentication tokens, user identities, and application data. Use an owner-only directory or file before writing; `WiresharkKeyLogWriter` does not establish an access-control or retention policy for you. Do not commit keys, captures, or decoded output to source control, copy them into support logs, or upload them as ordinary issue attachments. Remove them when the investigation's retention requirement is met. There is no API to remove the listener from an existing immutable configuration. Close the writer to silently drop future keysets, or rebuild the client or server without the listener. Neither action revokes copies already made.

The source `KeyLogExample` prints key-log contents for demonstration. Use the scoped helper above for a capture without console key disclosure.

## Examples and reference

The key-writer Javadoc and demonstration links below point to the corrected instructions in [the unmerged documentation PR](https://github.com/eclipse-milo/milo/pull/2094). They document the tested TShark preferences and port setting. The repository guide keeps contributor details about callback placement, key-log format, threading, and writer tests.

- [Runnable fixture: WikiDiagnosticsTest](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiDiagnosticsTest.java)

- [Key writer contract](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/channel/WiresharkKeyLogWriter.java)
- [Security listener contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/channel/SecurityKeysListener.java)
- [Diagnostics authorization modes](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/diagnostics/SessionSecurityDiagnosticsAccessMode.java)
- [Source key-log guide and contributor details](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/docs/features/wireshark-key-log.md)
- [Demonstration KeyLogExample](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/KeyLogExample.java)

## Related pages

[Troubleshooting](Troubleshooting) · [Reference](Reference) · [Client security](Client-Security) · [Server access control](Server-Access-Control)
