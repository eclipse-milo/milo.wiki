<a id="gds-client"></a>

Use a Global Discovery Server to register an application, request its certificates, and retrieve trust lists. Milo provides typed GDS client operations; the application drives the Pull workflow.

> Milo **1.2.0-SNAPSHOT**, Java 17. Source baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

## Dependency and connection

Add `org.eclipse.milo:milo-sdk-client-gds:1.2.0-SNAPSHOT` using the repository and version alignment in [Getting started](Getting-Started). The module depends on the client SDK; the separate `milo-sdk-client-gds-testing` artifact adds server-backed test facilities and belongs in test scope. The generated GDS information-model classes in the core SDK do not by themselves implement a production GDS or an automatic Pull engine.

Connect an ordinary `OpcUaClient` to the GDS with explicit application trust and an authorized user identity. Call `GdsClient.create(client)` after connection. It resolves the GDS namespace URI, registers the necessary codecs/types, and locates Directory. It refreshes the namespace array once if needed and fails with `Bad_NotFound` when the server lacks the GDS namespace. Do not hard-code that namespace index. The wrapper is thread-safe and reusable for one connection. Recreate it if the client is repointed to a different GDS.

## Register or find the application

An `ApplicationRecordDataType` includes the ApplicationUri, application type, localized names, product URI, discovery URLs, and server capability identifiers as appropriate. Use a null NodeId for an unassigned ApplicationId. The URI must describe the same application that will request and use the certificate; it is not the GDS's own URI.

This helper reuses an existing record, creates one only when none exists, and refuses an ambiguous result. The caller supplies a connected GDS client connection and its complete record.

```java
static NodeId findOrRegister(OpcUaClient client, ApplicationRecordDataType record)
    throws UaException {
  GdsClient gds = GdsClient.create(client);
  ApplicationRecordDataType[] found = gds.findApplications(record.getApplicationUri());

  if (found.length == 0) {
    return gds.registerApplication(record);
  } else if (found.length == 1) {
    return found[0].getApplicationId();
  } else {
    throw new IllegalStateException("Ambiguous application URI");
  }
}
```

Persist the returned ApplicationId with the GDS identity and record configuration. This short helper does not compare the returned record beyond ApplicationUri. Check its application type and product URI against the intended application before adopting it; use `updateApplication` for an authorized change. Avoid concurrent first-registration attempts from several instances without coordination. Authentication/authorization failures remain `UaException`/`UaMethodException`, not a signal to keep registering new identities.

## Request, poll, and install a certificate

1. Call `getCertificateGroups(applicationId)` and map each returned GDS group to the application's intended local certificate group. These are different NodeId domains. Not every group issues application certificates.
2. Select a concrete certificate type and call `resolveCertificateTypeId(groupId, desiredTypeId)`. An exact match returns that type. When all advertised non-null types are compatible abstract ancestors, it returns null. Pass that returned value, including null, unchanged to `getCertificateStatus` and `startSigningRequest`. Keep the intended local certificate type for installation. `Bad_NotSupported`, for example on a user-token group, means skip signing that group but still pull its trust list. Non-namespace-zero types match exactly only.
3. Use `getCertificateStatus` in the enrollment or renewal policy. Generate a CSR with `CertificateUtil.generateCsr(keyPair, subject, applicationUri, dnsNames, ipAddresses, signatureAlgorithm)`. Submit it with `startSigningRequest` and persist the RequestId before it can be lost. A CSR URI that differs from the registered record can fail with `Bad_CertificateUriInvalid`. `startNewKeyPairRequest` instead asks the GDS to generate private-key material; Milo has no helper to decode its PFX or PEM result.
4. Call `finishRequest` on later scheduled attempts. Operation failures arrive as `UaMethodException`. Only `Bad_NothingToDo` means the request is still pending; handle other statuses as described below. Use an overall deadline and bounded polling, and resume persisted requests after restart.
5. Decode the issued certificate and chain. `GdsClient.verifyIssuedCertificate` rejects a public-key mismatch with `Bad_CertificateInvalid` and an ApplicationUri mismatch with `Bad_CertificateUriInvalid`. Also validate the chain to the designated GDS CA using `issuerCertificates()` or the pulled IssuerCertificates, certificate validity, and intended key usage. A signing request normally has no new private-key output; the wrapper normalizes empty key output to null.
6. Persist the key/certificate material and install it through the intended local `CertificateGroup.updateCertificate`. Coordinate channels/Sessions and reconnection under the application's certificate-rotation policy. Receiving a certificate does not install it automatically or make every peer trust it.

[Part 12 FinishRequest](https://reference.opcfoundation.org/specs/OPC-10000-12/7.9.5) defines these operation results:

| Status | Meaning and response |
| --- | --- |
| `Bad_NothingToDo` | Still pending. Keep the RequestId and poll later. |
| `Bad_RequestNotAllowed` | The GDS rejected the request. Get the reason from its administrator or server logs; `GdsClient` does not expose the GDS diagnostic text. |
| `Bad_NotFound` | ApplicationId is not registered. Correct the registration. |
| `Bad_InvalidArgument` | RequestId is invalid for this application. Stop polling that ID. |
| `Bad_UserAccessDenied` | The Session user lacks the required rights. Correct authorization. |
| `Bad_SecurityModeInsufficient` | The channel is not encrypted. Correct its security mode. |

`FakeGdsNamespace` differs from this table: an unknown, mismatched, or already-finished RequestId returns `Bad_NotFound`, which it also uses for an unregistered ApplicationId. Its local tests cannot distinguish those cases or validate the specified `Bad_InvalidArgument` lost-completion recovery branch. Test those branches against the intended GDS.

A non-pending operation failure ends normal polling; correct the cause and submit a new request when needed. After a lost completion response, the next call can return `Bad_InvalidArgument` even though the request finished. For a signing request, `getCertificates` can recover the issued certificate when the GDS supports that method; verify it before installation. A new-key-pair request must be restarted in that case.

Classify any other `UaException` by its cause. Retain the RequestId and retry transient connection or service failures within the deadline. Across `GdsClient` operations, Milo raises `Bad_UnexpectedError` for an invalid result count or output shape and `Bad_DecodingError` for undecodable structures. FinishRequest returns ByteStrings rather than structures; its output validation uses `Bad_UnexpectedError`. Stop and diagnose those malformed responses instead of blindly retrying. An interrupted blocking call also becomes `Bad_UnexpectedError` and preserves the thread's interrupt flag; honor cancellation.

The GDS protocol requires an encrypted channel for certificate request and completion operations; the server must enforce that requirement. FinishRequest must use the same client application certificate as its corresponding start request. Keep renewal configuration stable enough to finish outstanding requests before rotating that connection. Server-specific enrollment permissions and approval processes remain external requirements.

The following bounded helper demonstrates a local CA that issues after one pending response. Its caller supplies the CSR for `keyPair`, the intended ApplicationUri, the CA certificate that directly issued the leaf, which the application already trusts, and an application-owned group. It verifies the leaf signature against that CA and installs the issued certificate with the caller's key pair. The fixture checks the installed certificate and encoded public/private key material. Imports and group construction are in the linked fixture.

```java
static X509Certificate requestAndInstall(
    GdsClient gds,
    NodeId applicationId,
    NodeId groupId,
    KeyPair keyPair,
    String applicationUri,
    ByteString csr,
    X509Certificate issuingCa,
    DefaultCertificateGroup group)
    throws Exception {
  NodeId requestType =
      gds.resolveCertificateTypeId(groupId, NodeIds.RsaSha256ApplicationCertificateType);
  NodeId requestId = gds.startSigningRequest(applicationId, groupId, requestType, csr);

  GdsClient.FinishRequestResult issued;
  try {
    issued = gds.finishRequest(applicationId, requestId);
  } catch (UaMethodException e) {
    if (e.getStatusCode().value() != StatusCodes.Bad_NothingToDo) {
      throw e;
    }
    // Bad_NothingToDo means the request is still pending. This example retries once;
    // production code persists the RequestId and polls on a schedule.
    issued = gds.finishRequest(applicationId, requestId);
  }

  X509Certificate certificate =
      CertificateUtil.decodeCertificate(issued.certificate().bytesOrEmpty());
  GdsClient.verifyIssuedCertificate(certificate, keyPair.getPublic(), applicationUri);
  certificate.checkValidity();
  certificate.verify(issuingCa.getPublicKey());

  group.updateCertificate(
      NodeIds.RsaSha256ApplicationCertificateType,
      keyPair,
      new X509Certificate[] {certificate, issuingCa});
  return certificate;
}
```

The helper retries only once and does not persist RequestId or schedule delays. Another pending response or transport failure propagates. A production enrollment worker must retain the RequestId before polling and apply its scheduling, complete path validation, key-usage, and persistence policies before installation. The CA signature check above assumes direct issuance by the supplied CA; it is not a general PKIX chain builder.

## Read and apply a trust list

This helper retrieves the selected GDS group's trust list and applies it to an application-owned `TrustListManager`. Configure that manager in the group passed to `OpcUaClientConfigBuilder.setCertificateGroup(...)`. The group validator must read the same manager that receives the pulled update. `setCertificateValidator(...)` overrides the group validator; an override backed by another manager will not see this trust update. Use `setCertificateGroup`, not the simple `setCertificateIdentity` shortcut, for GDS-managed trust. The connection and manager must already be trusted and configured; no trust decision is taken from an arbitrary discovery response.

```java
static void pullTrustList(
    OpcUaClient client, NodeId applicationId, NodeId groupId, TrustListManager trust)
    throws UaException {
  GdsClient gds = GdsClient.create(client);
  NodeId trustListId = gds.getTrustList(applicationId, groupId);
  TrustListDataType update = TrustListReader.read(client, trustListId);
  TrustListApplier.apply(update, trust);
}
```

`TrustListReader` owns the remote FileType handle. It opens, reads chunks, attempts to close after success or failure, and decodes the bare Binary `TrustListDataType`. A close failure after a complete read is logged; the body is still decoded, and decoding failures still propagate. If reading also fails, the read failure is primary and the close failure is suppressed. It considers the optional MaxByteStringLength and client message limits when choosing chunks. Truncated or trailing bytes fail decoding before application. Chunk limits are not a total-file-size cap: the reader continues until a short chunk, so the connected GDS controls the total size.

`TrustListApplier` replaces the lists selected by `SpecifiedLists`; it does not append everything to the current trust store. It decodes all entries first, then applies the selected lists through the manager's snapshot update. Unspecified lists remain unchanged. A malformed certificate fails with `Bad_CertificateInvalid`; a malformed CRL fails with `Bad_DecodingError`. Either leaves the manager unchanged. A selected list with an empty or null array clears that local list, so keep manual trust separate from GDS-managed lists. The fixture replaces a different trusted certificate, keeps an unspecified issuer list unchanged, checks file-handle cleanup, and rejects a malformed file body without changing those lists.

Use `readTrustListInfo` for LastUpdateTime and optional UpdateFrequency when scheduling refreshes. Part 12 recommends checking again within twice UpdateFrequency. Persist the last successful application state and update it only after application/persistence succeeds. A client pulling trust should configure a real certificate group; the simple identity shortcut is not a place to manage a GDS-controlled trust list.

## Own the workflow and deployment policy

The application owns enrollment authorization, schedules, retries, durable IDs, private-key storage, request deadlines, installation, and rollout. `GdsClient` does not own or close the supplied `OpcUaClient`. Disconnect the connection after pending work stops and close stores/executors you supplied according to their contracts.

`FakeGdsNamespace` is an in-memory namespace added to an application-owned `OpcUaServer`, not a standalone server. Construct it with that server, call `startup()` before starting the server, call `reset()` between tests, and `shutdown()` during teardown. `setRegisterApplicationAccess` and `setCertificateDirectoryAccess` accept `MethodAccess.ANYONE`, `CREDENTIALED`, or `NOBODY`; the credentialed check uses the identity token type. `setPollsBeforeIssued`, `setRejectRequests`, `preRegister`, and `setApplicationCertificateTypes` configure enrollment cases. Its `TrustListFile` offers `setTrustList`, `setBody`, `failReadAfter`, `openHandles`, and `calls` for success, malformed data, I/O failure, and cleanup assertions.

The fixtures exercise registration, signing/polling/installation, and trust-list behavior over real local service calls. FakeGdsNamespace accepts signing calls on a None channel and does not enforce the encrypted-channel requirement. These tests cannot detect that deployment error. They are not production GDS or vendor interoperability evidence; validate enrollment policy, encryption, mutual trust, CA, key formats, and approval with the intended peer.

`getCertificates`, `checkRevocationStatus`, and `revokeCertificate` require GDS NodeSet 1.05.07; older servers can return `Bad_MethodInvalid` or `Bad_NodeIdUnknown`. KeyCredential management, AuthorizationServices, and GDS audit events have generated model classes only. Unexpected method output shapes fail with `Bad_UnexpectedError`.

## Examples and reference

[GdsPullExample](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/GdsPullExample.java) targets an external GDS selected by `gds.endpoint`, `gds.username`, and `gds.password` (defaults `opc.tcp://localhost:58810/GlobalDiscoveryServer`, `appadmin`, and `demo`). It requires enrollment rights and mutual certificate trust. It requests a certificate for a throwaway key pair, verifies and prints the issued certificate without installing it, and applies the pulled trust list to its file-based group. It polls at most 30 times, two seconds apart. The exact `run` body has local FakeGdsNamespace success and rejection tests; the launcher, external defaults, and vendor GDS are not validated.

- [GDS contributor guide and model regeneration](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/docs/features/gds-client.md)

- [Runnable fixture: WikiFeatureGdsTest](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/gds/WikiFeatureGdsTest.java)

- [GdsClient operations and output validation](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client-gds/src/main/java/org/eclipse/milo/opcua/sdk/client/gds/GdsClient.java)
- [TrustListReader](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client-gds/src/main/java/org/eclipse/milo/opcua/sdk/client/gds/TrustListReader.java)
- [TrustListApplier](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client-gds/src/main/java/org/eclipse/milo/opcua/sdk/client/gds/TrustListApplier.java)
- [Pull workflow example](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/GdsPullExample.java)
- [FakeGdsNamespace test implementation](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client-gds-testing/src/main/java/org/eclipse/milo/opcua/sdk/client/gds/testing/FakeGdsNamespace.java)

## Related pages

[Client SDK](Client) · [Client security](Client-Security) · [Server security](Server-Security) · [Recovery and limits](Client-Recovery-and-Limits)
