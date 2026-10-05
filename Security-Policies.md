<a id="security-policies"></a>

> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

Choose a policy that both applications can execute with their installed certificates and cryptographic providers. A recognized URI alone does not establish that a peer supports the same policy or that your runtime can use it. Configure trust as described in [Client security](Client-Security) and [Server security](Server-Security) before connecting.

<a id="planned-coverage"></a>

## Policy, mode, and identity

`SecurityPolicy` identifies the policy URI. `SecurityPolicyProfile` describes its certificate, authentication, key agreement, and message-protection requirements. Use `getProfile()` when application code needs those details; `isLegacy()` and the optional `find...Algorithm()` accessors help distinguish legacy algorithm availability. Enhanced profiles do not populate all legacy algorithm getters; do not iterate the enum and dereference those getters unconditionally.

The endpoint's `MessageSecurityMode` is a separate selection. `Sign` authenticates applications and protects message integrity without confidentiality. `SignAndEncrypt` also protects confidentiality. ECC and RSA-DH policies accept only these two modes; `EndpointConfig` rejects other pairings at build time. `None` supplies no channel confidentiality or integrity. The loopback tutorials use it only to introduce the SDK without provisioning certificates. For a deployed application, choose a secured endpoint that meets your security requirements and configure validation; silently falling back to None changes the application's security.

## Available families

The certificate types below are constants in `NodeIds`. Select the exact advertised policy URI and a mode supported by both applications.

| Policy or family | Application certificate type | Cryptographic requirements |
| --- | --- | --- |
| `None` | No application certificate required by the channel | No channel security; token policies can still require a server certificate |
| `Basic128Rsa15`, `Basic256` | `RsaSha256ApplicationCertificateType` or `RsaMinApplicationCertificateType` | Legacy RSA policies deprecated by OPC UA |
| `Basic256Sha256`, `Aes128_Sha256_RsaOaep`, `Aes256_Sha256_RsaPss` | `RsaSha256ApplicationCertificateType` | RSA identity and matching legacy policy algorithms |
| `ECC_nistP256` / `ECC_nistP384`, with `_AesGcm` or `_ChaChaPoly` | `EccNistP256ApplicationCertificateType` / `EccNistP384ApplicationCertificateType` | ECDSA identity on the corresponding NIST curve, matching key agreement and AEAD primitives |
| `ECC_brainpoolP256r1` / `ECC_brainpoolP384r1`, with either suffix | `EccBrainpoolP256r1ApplicationCertificateType` / `EccBrainpoolP384r1ApplicationCertificateType` | Matching Brainpool ECDSA identity; Milo's Bouncy Castle provider profile |
| `ECC_curve25519` / `ECC_curve448`, with either suffix | `EccCurve25519ApplicationCertificateType` / `EccCurve448ApplicationCertificateType` | Ed25519 / Ed448 application certificate and matching key agreement and AEAD primitives |
| `RSA_DH_AesGcm` / `RSA_DH_ChaChaPoly` | `RsaSha256ApplicationCertificateType` | RSA identity, ffdhe3072 key agreement, HMAC-SHA256, and the selected AEAD cipher |

A Milo client using Reverse Connect does not supply the SecureChannel thumbprint required by ECC or RSA-DH Session signatures (`ReverseTcpClientTransport`). Use client-initiated (forward) OPC TCP for those policies at this baseline. See [Reverse Connect](Reverse-Connect#choose-a-connection-shape).

Milo bundles `bcprov-jdk18on`; applications do not need to register Bouncy Castle to use these policies. The default resolver prefers the bundled provider for enhanced policies and falls back to JDK primitives when available. Brainpool requires Bouncy Castle on the classpath. Its certificate-path validation also registers BC at the lowest JVM provider precedence, a process-wide side effect. The server uses a fixed resolver at this baseline; it exposes no application setting for provider preference.

A SHA-1-signed RSA application certificate is classified as RsaMin. A client selecting it for Basic256Sha256 fails locally with `Bad_ConfigurationError`; choosing an RSA key alone does not establish certificate compatibility.

The full URI prefix is `http://opcfoundation.org/UA/SecurityPolicy#`. For example, the NIST P-256 AES-GCM policy is `http://opcfoundation.org/UA/SecurityPolicy#ECC_nistP256_AesGcm`. Milo does not recognize the suffix-less `#ECC_nistP256` URI. Two products advertising different URIs have no common ECC policy even if both use P-256 cryptography. The table describes this source baseline, not a vendor-interoperability or certification result.

## Configure and verify an endpoint

1. Provision the key pair and certificate chain in a `CertificateManager` group. Match the certificate type to the policy and the certificate ApplicationUri to the application configuration.
2. Set the server `EndpointConfig` builder's `setSecurityPolicy`, `setSecurityMode`, and `setEndpointCertificateConfig` for managed certificate selection. Resolution checks the security provider for every secured endpoint. Managed selection also requires a compatible identity; enhanced policies additionally check the compatibility of a fixed certificate. If one of these checks fails, the endpoint is neither advertised nor bound; inspect the WARN message "Omitting endpoint advertisement" and its reason. With `setCertificate` and no selection request, a legacy policy advertises the fixed certificate without managed identity checks after provider resolution succeeds. Verify the actual handshake.
3. Discover endpoints and require the intended policy and mode. Configure the client with `setCertificateGroup` or `setCertificateIdentity`, and use `setCertificateTypeId` when selecting a specific type. Configure its validator and user identity separately.
4. Establish a Session, perform an authorized operation, and test rejection with an untrusted peer and an unauthorized user. GetEndpoints tests discovery, not authentication or data access.

For example, an RSA certificate paired with a NIST ECC endpoint cannot authenticate that channel. Correct the certificate/profile pairing; do not resolve this by disabling validation. An endpoint omitted from discovery requires inspecting server configuration and provider/certificate diagnostics before changing the client selector.

## User-token compatibility

Application certificates and user certificates serve different roles. `UsernameProvider` and `X509IdentityProvider` choose from advertised user-token policies that their identity can use. A secure channel alone does not make every token policy compatible.

On a secured channel, a username token policy with an explicit non-None securityPolicyUri must use the channel's RSA or ECC public-key family. Legacy RSA token policies on ECC channels fail with `Bad_SecurityPolicyRejected`. An inherited policy uses the channel policy. The server convenience constant `OpcUaServerConfig.USER_TOKEN_POLICY_USERNAME` explicitly selects Basic256Sha256, so it is not suitable for an ECC channel.

An explicit None policy is exempt and leaves the password unencrypted at the token layer. An inherited policy on a None endpoint does the same. On a Sign-only or None channel, that password crosses the wire in cleartext. By default, `UsernameProvider` chooses the first usable advertised username policy; explicit None counts as usable and can be selected ahead of encrypted policies without a warning. Select a SignAndEncrypt endpoint with certificate validation, or supply a `policyChooser` that selects a compatible encrypted token policy and rejects the connection if none meets your requirements.

In either case, validate the server certificate. On a None endpoint, supply a validating `CertificateValidator`, such as `DefaultClientCertificateValidator`, to `UsernameProvider`; the validator configured with `setCertificateValidator` (or the certificate group's validator by default) is skipped for policy None in channel and CreateSession checks. See [UsernameProvider](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/identity/UsernameProvider.java) and [Client connecting](Client-Connecting#authenticate-the-session).

Enhanced secret-protection policies require a secured channel. An enhanced certificate-token policy cannot run on a legacy secured channel; a client with no compatible certificate-token policy fails with `Bad_IdentityTokenRejected`.

Milo has no built-in client issued-token provider. A server application can override `AbstractIdentityValidator.validateIssuedIdentityToken(...)`; its default rejects tokens with `Bad_IdentityTokenInvalid`. This path does not invoke `UserTokenSecurityPolicyRules`, despite that helper's broad Javadoc wording. The application override owns the issued token's policy compatibility, protection, signature, and identity validation. See [the server validation entry point](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/identity/AbstractIdentityValidator.java).

A None endpoint offering encrypted username tokens under an RSA token policy needs a server certificate. Without one, the server warns when resolving the endpoint at startup, and a Milo client fails locally with `Bad_ConfigurationError` before sending the encrypted token. Provision the certificate before advertising this combination; do not rely on server-side token rejection to detect the misconfiguration. See [Endpoints and user token policies](Release-Notes-1.2.0#endpoints-and-user-token-policies) for migration details.

## Examples and reference

The guide's secured fixtures execute Basic256Sha256. The pinned project tests [EccSessionIntegrationTest](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/session/EccSessionIntegrationTest.java), [X509PolicySelectionTest](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/test/java/org/eclipse/milo/opcua/sdk/client/identity/X509PolicySelectionTest.java), and [UserTokenSecurityPolicyRulesTest](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/test/java/org/eclipse/milo/opcua/sdk/client/identity/UserTokenSecurityPolicyRulesTest.java) provide additional policy and token coverage. They are source evidence, not a claim that this guide's validation ran every policy or established vendor interoperability.

Use the [client security](Client-Security) and [server security](Server-Security) workflows for identity and trust setup. Keep private keys, trust stores, and certificate-group resources under application ownership and close their watchers after all users have stopped.

- [Security policy and certificate contracts](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/security/package-info.java)
- [Policy profiles and certificate types](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/security/SecurityPolicyProfiles.java)
- [Provider resolution](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/security/SecurityProviderResolver.java)
- [SecurityPolicy](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/security/SecurityPolicy.java)
- [Server endpoint resolution](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-server/src/main/java/org/eclipse/milo/opcua/sdk/server/OpcUaServer.java)

## Related pages

[Reference](Reference) · [Client security](Client-Security) · [Server security](Server-Security) · [Troubleshooting](Troubleshooting)
