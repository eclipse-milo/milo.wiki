<a id="diagnostics-and-wireshark"></a>

Diagnose failures at the service, Session, SecureChannel, and network layers without losing the context that connects them.

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Collect evidence and select logs

Record the exact Milo and JDK versions, endpoint URL, security policy and mode, application URIs, user-token type, timing, and a small reproduction. Keep exception causes, the whole-service status, and per-operation results. Note whether the failure happens during discovery, channel creation, Session activation, a service call, sampling, or recovery. A successful TCP connection does not prove a Session exists.

Milo logs through SLF4J, so the application's logging implementation and configuration decide what is recorded. Start with DEBUG for the narrow affected component, and restore ordinary levels after the capture.

| Category | Useful evidence |
| --- | --- |
| `org.eclipse.milo.opcua.sdk.client.SessionFsm` | Session creation, activation, recovery, Session service failures, and keep-alive failures. |
| `org.eclipse.milo.opcua.sdk.client.subscriptions` | Subscription and monitored-item synchronization and publishing behavior. |
| `org.eclipse.milo.opcua.sdk.server.sampling` | SDK sampling coordination. A group logs failures, stalled turns, and overruns under its concrete implementation class. For a custom group such as `DeviceSamplingGroup`, enable that application class's logger. |
| `org.eclipse.milo.opcua.stack.client.ChannelFsm` | Client channel connect, reconnect, and disconnect transitions. |
| `org.eclipse.milo.opcua.stack.transport` | Transport handler traffic, handshake processing, and transport errors. |
| `org.eclipse.milo.opcua.stack.core.security` | Certificate validation causes, including errors masked on the wire. |
| `org.eclipse.milo.opcua.stack.core.util.validation.CertificateValidationUtil` | Certificate path construction and suppressed-check warnings. |
| `org.eclipse.milo.opcua.stack.core.channel.WiresharkKeyLogWriter` | Key-file I/O failures. |

Correlate the two peers by request timing and by channel and Session identifiers. High-volume transport logging can change timing and contain application data. Collect the smallest useful interval. Before sharing, redact user identities, credentials, payloads, and private environment details. Never paste key-log contents into an issue or an ordinary application log.

## Server and Session diagnostics

The standard ServerDiagnostics subtree exposes summary counters plus Session and subscription diagnostics. `Server.ServerDiagnostics.EnabledFlag` starts false and gates the diagnostic values under ServerDiagnostics. While it is false, static diagnostics Variables stay browsable and readable but return `Bad_OutOfService`. Per-Session diagnostic Objects and array entries exist only while the flag is true.

Enabling the flag creates entries for existing Sessions and Subscriptions, and disabling it removes them. A Write to the flag takes effect before the Write returns, so browse again after changing it. Summary counters keep counting while the flag is false, so enabling it later exposes totals since the server started.

This helper takes the running `OpcUaServer` and a connected `OpcUaClient`. It enables diagnostics through the managed ServerDiagnostics node, reads CurrentSessionCount through the client, and checks the Read status before using the value. The count includes the client doing the Read. Imports are `ServerDiagnosticsTypeNode` from `sdk.server.model.objects`, the built-in `DataValue` and `unsigned.UInteger`, and the usual client and server API classes. The owning application must restore its intended EnabledFlag after collecting evidence.

<!-- snippet: snippets/FeatureSnippets.java#diagnostics-enable -->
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

The server-side setter bypasses client authorization. A remote Write to EnabledFlag requires a RoleMapper that grants ConfigureAdmin or SecurityAdmin, or an equivalent configured node permission. In the default RESTRICTED mode, Session security diagnostics require SecurityAdmin and a SignAndEncrypt channel. Configure identities through [server role mapping](Server-Access-Control#identity-roles-and-effective-attributes).

| Result | Meaning and action |
| --- | --- |
| `Bad_OutOfService` | Diagnostics are disabled. An authorized application or user must enable them before reading their values. |
| `Bad_UserAccessDenied` | The Session lacks the required role. Encryption alone does not authorize a read or write. |
| `Bad_SecurityModeInsufficient` | The channel does not meet signing and encryption restrictions. This check precedes role checks, so both None and Sign-only fail for security diagnostics. |

`OpcUaServerConfigBuilder.setSessionSecurityDiagnosticsAccessMode(LEGACY)` lets every Session read security diagnostics and toggle EnabledFlag, subject to AccessRestrictions. That exposes other Sessions' user identities and client certificates, so prefer RESTRICTED mode with an authorized diagnostic identity.

`SamplingIntervalDiagnosticsArray` is removed at startup and is not available. The [server diagnostics contracts](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/diagnostics/objects/package-info.java) describe the role and lifecycle rules above. To see trends across restarts, persist selected metrics externally.

## Opt in to a key log

A packet capture usually shows transport framing, but secured service payloads stay encrypted. `WiresharkKeyLogWriter` exports symmetric channel keys in Wireshark's OPC UA key-log format. Key export is off unless a `SecurityKeysListener` is configured. A None-policy channel does not derive these keys.

This helper selects a Basic256Sha256 endpoint with SignAndEncrypt and reads CurrentTime with key logging. Provide:

- a fresh, private `keyLogPath` whose parent directory exists
- a reachable discovery URL
- the application key pair and certificate chain
- a configured server certificate validator, as in [Client security](Client-Security)

The writer does not set file permissions. On POSIX systems, create an owner-only directory or pre-create an owner-only file. Otherwise the process umask controls the file mode, which may allow other users to read it. `Path`, `TimeUnit`, and the Java security types come from the JDK. The linked sample source has all Milo imports.

<!-- snippet: snippets/FeatureSnippets.java#key-log -->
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

The helper awaits the client disconnect before the outer resource scope closes the writer. On a server, likewise stop channel activity and await shutdown before closing its key writer.

A timeout reports failed cleanup but does not cancel arbitrary in-flight transport work. If disconnect times out, the writer can close while the channel is still open and silently drop later renewal keys. Treat that capture as possibly incomplete. In this simple helper, a cleanup exception can also replace the original exception.

The writer appends to an existing file and flushes each keyset. Prefer one fresh file per capture so channel and token identifiers from unrelated runs do not mix. Handshakes and renewals can add records, so pair the file with its capture and keep the writer open for the entire interval.

A client writer records both directions for its channel. A server writer records both directions for every secured client channel while configured, which can expose traffic beyond the connection under investigation. The writer never writes an application private key, but the exported symmetric keys can reveal captured payloads and credentials.

Listener callbacks run synchronously during channel processing. A slow listener delays the handshake and other channels on the same Netty event-loop thread. A listener that throws fails the channel open or renewal and closes the connection. Custom listeners must be thread-safe, return promptly, contain their own errors, and avoid unbounded I/O. The built-in writer logs I/O failures, so a successful Session alone does not prove the file was written.

`OpcUaClient.create` can throw `UaException` during discovery or endpoint selection. It retries discovery at a URL ending in `/discovery`, so the retry's error can hide the original failure. If selection still finds no matching endpoint, the result is `Bad_ConfigurationError`. Connection failures and timeouts propagate from the waits. The writer opens first, so a discovery failure such as `Bad_ConnectionRejected` leaves an empty key file.

## Capture and inspect

1. Before connecting, start a capture on the interface that carries the traffic. A client and server on one host need a loopback capture. Filter on the configured OPC TCP port to keep the capture focused.
2. Run the secured operation with the key writer attached. Check the operation's status independently of the capture.
3. Disconnect the client or shut down the server, close the writer, and stop the capture. Keep the packet and key files paired.
4. Inspect with the matching key file and the correct server port. In TShark 4.4.19, the relevant preferences are `opcua.debug_file` (labeled "OPCUA debug file") and `opcua.tcp.port`. Decode As alone selects the dissector but does not set the port used to tell client keys from server keys.
5. Confirm the service request, the matching response, and both service and operation statuses. Valid-looking key lines alone do not prove decryption.

The following complete command uses TShark 4.4.19. The `-V` option prints the decoded protocol fields, not only frame summaries. Replace the two file paths under `/capture` and the port with your own.

```sh
tshark -r /capture/opcua.pcap -o opcua.tcp.port:12689 -o opcua.debug_file:/capture/opcua.keys -Y opcua -V
```

The client issues other Reads during initialization, so match the CurrentTime NodeId (`i=2258`) and the RequestHandle to find this Read. None-policy discovery appears as a separate plaintext stream. OpenSecureChannel frames use asymmetric cryptography, so they stay encrypted even when the symmetric service traffic decrypts.

With the key file, the command decodes the CurrentTime ReadRequest and matching ReadResponse. The response has a Good service result and a DateTime DataValue whose omitted StatusCode means Good. Without the key file, the same packets stay encrypted. Neither decode reports malformed OPC UA packets.

Decryption was tested only with a client-side writer, Basic256Sha256, SignAndEncrypt, and TShark 4.4.19. Server-side writers, renewals, Reverse Connect, and the Wireshark GUI are untested. Milo's support for the enhanced ECC and RSA-DH policies does not mean your Wireshark release can decrypt them. Record the capture-tool version, policy, and decoded result with your evidence.

If requests decode but responses appear as ServiceId 0 or malformed packets, check the server-port preference first. Then check:

- whether the capture is complete, since packet loss and truncated snap lengths can prevent reassembly
- whether the key file contains the channel's current token
- whether a reconnect or renewal happened after the writer closed

Distinguish a decoder or dissector limitation from a Milo service failure.

## Handle capture resources

Restrict the capture, key log, and decoded output to the people performing the diagnosis. The verbose output can include Session authentication tokens, user identities, and application data. `WiresharkKeyLogWriter` sets no access-control or retention policy, so create the owner-only location described above before writing.

Do not commit keys, captures, or decoded output to source control, copy them into support logs, or upload them as ordinary issue attachments. Remove them when the investigation's retention requirement is met.

The configuration is immutable and has no API to remove the listener. To stop key export, close the writer, which silently drops future keysets, or rebuild the client or server without the listener. Neither action revokes copies already made.

The source `KeyLogExample` prints key-log contents to the console as a demonstration. To capture without printing keys, use the scoped helper above.

## Examples and reference

The key-writer Javadoc and demonstration links below point to the corrected instructions in [an unmerged documentation PR](https://github.com/eclipse-milo/milo/pull/2094). Those instructions document the tested TShark preferences and port setting. The repository guide covers callback placement, key-log format, threading, and writer tests for contributors.

- [Sample source: FeatureSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/FeatureSnippets.java)

- [Key writer contract](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/channel/WiresharkKeyLogWriter.java)
- [Security listener contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/channel/SecurityKeysListener.java)
- [Diagnostics authorization modes](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/diagnostics/SessionSecurityDiagnosticsAccessMode.java)
- [Source key-log guide and contributor details](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/docs/features/wireshark-key-log.md)
- [Demonstration KeyLogExample](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/KeyLogExample.java)

## Related pages

[Troubleshooting](Troubleshooting) · [Reference](Reference) · [Client security](Client-Security) · [Server access control](Server-Access-Control)
