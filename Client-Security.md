<a id="client-security"></a>

Configure the client's application identity and explicitly validate the server before relying on a secure Session. These settings are independent of the Session's user identity.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Separate application and user certificates

The application certificate authenticates the client application during SecureChannel and Session establishment. The matching private key proves possession. The server's certificate identifies the remote application. The configured application URI must match the URI in the application's certificate. If you omit an explicit URI, Milo can derive it from the selected identity.

`X509IdentityProvider` supplies a certificate user token during Session activation. It identifies the user and proves possession of that user's private key. It does not configure the client application certificate, make the server trust the application, or establish client-side server trust. A server can apply separate trust and authorization policies to the two identities.

## Configure an identity and a validator

`setCertificateIdentity(keyPair, certificateChain)` is the simple path for one application identity. The chain is leaf-first, followed by issuers. The builder checks that the key matches the certificate and infers the certificate type. A policy-incompatible identity cannot be selected just because it contains an RSA key.

Use `setCertificateGroup(group)` instead when the application maintains grouped identities and trust material, including material received through a GDS. The two settings replace each other.

A group supplies its validator unless `setCertificateValidator(...)` explicitly overrides it. Without a group validator or an explicit validator, the client does not validate server certificates. An application key and certificate alone are not enough.

The following configuration trusts a server certificate obtained and approved through an independent provisioning process. It selects Basic256Sha256 with SignAndEncrypt, enables all optional validator checks, and enables Session endpoint validation. It returns an unconnected client, which the caller must connect and disconnect using the lifecycle in [Connecting](Client-Connecting).

<!-- snippet: snippets/ClientSnippets.java#security -->
```java
static OpcUaClient secureClient(
    String discoveryUrl,
    KeyPair keyPair,
    X509Certificate[] certificateChain,
    X509Certificate trustedServer)
    throws UaException {
  var trust = new MemoryTrustListManager();
  trust.addTrustedCertificate(trustedServer);
  var quarantine = new MemoryCertificateQuarantine();
  var validator =
      new DefaultClientCertificateValidator(
          trust, ValidationCheck.ALL_OPTIONAL_CHECKS, quarantine);
  return OpcUaClient.create(
      discoveryUrl,
      endpoints ->
          endpoints.stream()
              .filter(
                  e -> SecurityPolicy.Basic256Sha256.getUri().equals(e.getSecurityPolicyUri()))
              .filter(e -> e.getSecurityMode() == MessageSecurityMode.SignAndEncrypt)
              .findFirst(),
      transport -> {},
      config ->
          config
              .setCertificateIdentity(keyPair, certificateChain)
              .setCertificateValidator(validator)
              .setSessionEndpointValidationEnabled(true)
              .setIdentityProvider(new AnonymousProvider()));
}
```

Do not fill `trustedServer` by automatically trusting whatever unauthenticated discovery returns.

## Trust, rejection, and revocation

`MemoryTrustListManager` and `MemoryCertificateQuarantine` suit an example like this one. In production, persist approved trust and rejected-certificate records when operational requirements call for it.

Issuer certificates help build a chain but do not make it trusted. The path must include a certificate from the trusted list. Approve an application's certificate or an appropriate issuing trust anchor through your provisioning policy.

The client validator quarantines chains that fail trusted-path building. It does not quarantine every validation failure.

| Failure | Status | Quarantined? |
| --- | --- | --- |
| PKIX cannot build a trusted path, including an empty trust list | Can report `Bad_SecurityChecksFailed` | Yes |
| A built path contains no trusted certificate | `Bad_CertificateUntrusted` | Yes |
| URI mismatch with `APPLICATION_URI` enabled | `Bad_CertificateUriInvalid` | No |
| Hostname mismatch with `HOSTNAME` enabled | `Bad_CertificateHostNameInvalid` | No |

If you subclass `FileBasedTrustListManager` or `MemoryTrustListManager`, put custom trust-list reads in a `getSnapshot()` override. Default certificate validators read the snapshot directly, so overrides of individual getters do not affect validation. Derive the snapshot from `super.getSnapshot()` and keep the getters consistent with it. See [trust-list migration](Release-Notes-1.2.0#custom-trust-list-managers).

When subclassing `DefaultClientCertificateValidator`, override its four-argument validation method for custom checks, and call the four-argument `super` method with the same profile. SDK calls bypass an override of only the older three-argument method. The [validator migration note](Release-Notes-1.2.0#server-certificate-groups) explains the delegation. Subclasses of `UsernameProvider`, `X509IdentityProvider`, or `CompositeProvider` must likewise use the [context-based identity method](Release-Notes-1.2.0#security-algorithm-and-policy-apis).

The two-argument `DefaultClientCertificateValidator` constructor enables application-URI checking but omits `HOSTNAME` and the other optional checks. It logs a warning on a hostname mismatch and does not reject for that alone. To enforce the hostname check, enable `ValidationCheck.HOSTNAME`, which `ALL_OPTIONAL_CHECKS` includes. During CreateSession the check uses the selected endpoint URL, so a host override changes which hostname is checked.

Treat quarantine as diagnostic evidence, never as automatic approval. Before changing trust, check the failure status, certificate validity, hostnames, application URI, key usage, chain, and policy compatibility.

For this Basic256Sha256 example, `ALL_OPTIONAL_CHECKS` requires suitable KeyUsage and ExtendedKeyUsage extensions, and usable CRLs for CA-issued certificates. A directly trusted self-signed application certificate has no issuer CRL requirement. A less strict configuration can permit unknown revocation status, but known revocation is still enforced.

Discovery and endpoint certificate refresh never authorize a newly advertised certificate. See [Recovery and limits](Client-Recovery-and-Limits) for rotation behavior.

## Match endpoint and token policies

Filter endpoints explicitly by transport, policy URI, and message security mode. Select a policy that both Milo's configured crypto providers and the peer support. A generated enum value or an advertised endpoint is not evidence that a vendor combination interoperates. See [Security policies](Security-Policies) for supported policies and provider requirements.

An endpoint's user-token policy can specify its own security policy or inherit the endpoint policy. Make sure the chosen identity provider has a compatible token policy and the certificate and key material it needs.

By default, `UsernameProvider` selects the first usable username policy the endpoint advertises. An explicit None policy is usable, and an empty policy URI inherits None on a None endpoint. Milo does not prefer token encryption or warn when this selection leaves the password unencrypted inside the token. On a None or Sign-only channel, the password then crosses the wire in cleartext. SignAndEncrypt protects it with channel encryption.

To avoid this, select SignAndEncrypt, or supply a deterministic `policyChooser`. The chooser should select a compatible encrypted token policy and throw an unchecked exception if none meets your requirements. It receives the usable policies, or the full advertised username list when none is usable. The chooser gets no endpoint argument, so classify inherited policies using the selected endpoint's policy.

Either way, validate the server certificate. On a secured OPC TCP channel, configure the client's certificate validator. On a None endpoint, the validator passed to `UsernameProvider` is the only check of the certificate that encrypts the password. Both two-argument constructors, taking a String password or a `Supplier<byte[]>`, skip that check. When a None endpoint with encrypted tokens is unavoidable, use the matching three-argument overload, or the four-argument overload with a chooser, and pass a real validator.

The `Supplier<byte[]>` overloads call the supplier for each Session activation, including reactivation after reconnect, and zero the returned array afterward. Return a fresh password array on each call. Reusing the same array supplies a zero-filled password on the next activation.

Anonymous authentication provides no user credential even on an encrypted channel. X.509 user-token policies require proof of private-key possession, so a certificate-token policy resolving to None is not usable for that proof.

## Ownership and operational failures

The application owns private-key protection, certificate enrollment and renewal, trust approval, persistence, and store lifecycle. Disconnect clients before closing stores or executors you supplied. Resources shared by several clients need shared ownership.

The in-memory objects in this example hold no file watchers to close. File-backed production implementations can own watchers and must be closed according to their contracts. Never replace validation with an insecure validator to suppress a production connection failure.

## Examples and reference

- [ClientExampleRunner](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ClientExampleRunner.java): Inspect the example harness's certificate and identity setup. Choose production trust explicitly.

- [Sample source: ClientSnippets](https://github.com/eclipse-milo/milo/blob/7f132adc125f120e0761dcccf564aa29afa19d71/milo-examples/wiki-examples/src/main/java/org/eclipse/milo/examples/wiki/snippets/ClientSnippets.java)

- [Identity, group, and validator configuration](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/OpcUaClientConfigBuilder.java)
- [DefaultClientCertificateValidator](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/security/DefaultClientCertificateValidator.java)
- [ValidationCheck semantics](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/util/validation/ValidationCheck.java)
- [X509IdentityProvider](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/identity/X509IdentityProvider.java)
- [Certificate ownership and lifecycle](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/security/package-info.java)

## Related pages

[Client SDK](Client) · [Security policies](Security-Policies) · [Connecting](Client-Connecting) · [GDS client](GDS-Client)
