<a id="troubleshooting"></a>

> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

Find the first failed boundary, whether discovery, transport, SecureChannel, Session activation, service dispatch, or individual operation. `UaException.extractStatusCode(Throwable)` walks the exception cause chain, including future wrappers. `StatusCodes.lookup(long)` returns the symbolic name and description when available. Also keep the numeric code and full cause chain. A successful connection does not prove that a Node exists or that the user may access it.

<a id="planned-coverage"></a>

## Diagnose the observed failure

| Symptom | Check | Next action |
| --- | --- | --- |
| Discovery times out or connection is refused | Address, TCP port, listener, DNS, firewall, discovery versus advertised URL | Test reachability from the actual client host. Compare `OpcUaServer.getBoundEndpoints()` with configured and advertised endpoints, and inspect `OpcUaServer` binding logs. Correct the advertised endpoint or intentional client-side address mapping. See [Connecting](Client-Connecting) and [Server configuration](Server-Configuration). |
| No endpoint matches; `Bad_ConfigurationError` ("no endpoint selected"), or `Bad_TcpEndpointUrlInvalid` naming `/discovery` | Discovered policies, modes, and token policies versus client selector, plus server certificate and provider configuration | The URL factory retries discovery at `<url>/discovery` and reports that retry's error, which can hide the initial selection failure. Inspect `DiscoveryClient.getEndpoints(url)` and the selector, or use the exact advertised URL. Require the intended policy explicitly, and check `OpcUaServer` WARN "Omitting endpoint advertisement" messages for the reason. Do not add a silent None fallback. See [First client failures](First-Client#failures-and-next-operations) and [Security policies](Security-Policies). |
| Certificate rejected | Trust and issuer chain, validity, ApplicationUri, hostname, certificate type, revocation configuration | Inspect the rejected peer certificate and validator diagnostics. Approve trust through the application's administrative process only after verifying identity. See [Client security](Client-Security) and [Server security](Server-Security). |
| `Bad_SecurityChecksFailed` | Exception cause chain, client rejected-certificate store, and peer validation logs | Either side can produce this status, including a client with an empty trust list. Check the client's cause chain and quarantine first. On the server, enable DEBUG for `DefaultServerCertificateValidator` to see the certificate cause the returned status hides. |
| Session activation fails: `Bad_UserAccessDenied`, `Bad_IdentityTokenInvalid`, `Bad_IdentityTokenRejected`, or `Bad_SecurityPolicyRejected` | Username and password, token shape and matching policy, user certificate acceptance, token-policy protection rules | A wrong username or password can produce `Bad_UserAccessDenied` or `Bad_IdentityTokenInvalid`, depending on the validator and token-protection path. The standard legacy encrypted username path returns `Bad_IdentityTokenInvalid` for rejected credentials. Invalid, unsupported, or unmatched tokens can also produce that status. A rejected X.509 user, or no compatible certificate policy, can produce `Bad_IdentityTokenRejected`. Incompatible protection policies can produce `Bad_SecurityPolicyRejected`. Fix authentication separately from application trust. See [Connecting](Client-Connecting) and [Client security](Client-Security). |
| `Bad_NodeIdUnknown` | Namespace URI-to-index mapping, identifier kind and value, current server address space | Resolve the URI after connecting and browse the expected parent. Do not assume a namespace index from another server. |
| `Bad_TypeMismatch` on a write | DataType, ValueRank, ArrayDimensions, unsigned wrappers, scalar or array shape | Construct the exact Java or Milo type the Node expects, and inspect every Write result. See [Writing](Client-Writing) and [Data types](Data-Types). |
| `Bad_NotReadable` / `Bad_NotWritable` | Node's access bits | The Node disallows that operation for every user. Change the Node model only if the application should allow it. |
| `Bad_UserAccessDenied` on Read, Write, Call, or Publish | Effective user attributes, roles, AccessController, and cached read-access invalidation | Test with the intended user, and update or invalidate application permission inputs. See [Access control](Server-Access-Control). |
| Service call completed but values are unusable | Per-operation statuses, DataValue payload and status, source timestamps | Preserve Bad and Uncertain quality in application logic. A normal return or completed future does not mean every result is Good. See [Reading](Client-Reading). |
| `Bad_TooManyOperations`, `Bad_EncodingLimitsExceeded`, `Bad_RequestTooLarge`, `Bad_ResponseTooLarge`, or `Bad_TcpMessageTooLarge` | `OpcUaClient.getOperationLimits()`, request count, payload sizes and encoding limits | Partition requests and correlate results. A local override does not increase the server's limit. See [Recovery and limits](Client-Recovery-and-Limits). |
| `Bad_Timeout` after Write or Call | Whether the request reached the server and whether it executed | Treat the outcome as unknown. Use application idempotency or state reconciliation before retrying side effects. |
| Recovery stalls, reconnect loops after certificate rotation, or subscriptions are not restored | Endpoint resolver, new certificate trust, keep-alive settings, and subscription status-change notifications | Config-based clients need an explicit `setEndpointResolver(...)`. URL factories install one. Check `setKeepAliveInterval(...)`, `setKeepAliveTimeout(...)`, and `setKeepAliveFailuresAllowed(...)`. A `Bad_Timeout` StatusChangeNotification means the server deleted that Subscription. See [Connection and subscription recovery](Client-Recovery-and-Limits#recover-connections-sessions-and-subscriptions), [Certificate rotation](Client-Recovery-and-Limits#refresh-an-endpoint-after-certificate-rotation), and [Timeouts](Client-Recovery-and-Limits#timeouts-and-operation-limit-overrides). |

## Missing subscription data or events

Confirm that:

- the Subscription was created
- publishing is enabled
- the desired items were synchronized
- each synchronization result succeeded

For item failures, inspect `MonitoredItemSynchronizationException` from `synchronizeMonitoredItems()`. Check revised sampling and publishing intervals and queue parameters. Register listeners before operations that can produce notifications, and keep callbacks short.

For data, inspect the item's DataValue status. A created item can publish `Bad_UserAccessDenied` or `Bad_NotReadable`, because creation does not prove read permission. Recovery requires a refreshed access result. The default per-cycle policy checks every cycle. The cached policy needs `AccessControlManager.invalidateReadAccess(...)`. A custom sampler that never refreshes can keep its create-time result.

Also check data-change filters, actual source changes, monitoring mode, and server sampling. See [Subscriptions](Client-Subscriptions) and [Sampling](Server-Sampling).

For events, check:

- event-item creation status and filter result
- monitored Node's EventNotifier attribute
- event's SourceNode and its HasNotifier or HasEventSource path

A missing SubscribeToEvents bit produces `Bad_AttributeIdInvalid`. An absent event filter produces `Bad_MonitoredItemFilterInvalid`. Register the area with `ManagedNamespace.registerEventNotifier(...)` and create both directions of each routing reference. Organizes and HasComponent do not establish event routing. If events arrive on the Server object but not an area object, inspect that hierarchy. See [Events](Server-Events).

After a reconnect, verify Session and subscription recovery, and detect missing data where correctness depends on continuity. A recovered connection does not recreate every application side effect or fill every notification gap.

## Collecting evidence

Record:

- Milo artifact versions, Java version, and application revision
- endpoint URL, security policy, and mode
- identity type
- operation and Node identifiers
- full StatusCode and relevant logs
- requested and revised limits
- smallest reproducible workflow

Enable DEBUG for the failing component, such as `DefaultServerCertificateValidator` for server certificate causes or `OpcUaServer` for binding and endpoint omission. Describe which side stopped first and whether reconnect, peer restart, or certificate rotation occurred.

[Diagnostics and Wireshark](Diagnostics-and-Wireshark) explains logs, server diagnostics, and optional capture decryption. Remove credentials, private keys, and session secrets before sharing a report. Never attach key logs or decrypted captures to a public issue.

## Getting help

Ask usage questions in [GitHub Discussions](https://github.com/eclipse-milo/milo/discussions). Report reproducible bugs in [GitHub Issues](https://github.com/eclipse-milo/milo/issues), with the version and evidence above. Report security vulnerabilities privately to [security@eclipse-foundation.org](mailto:security@eclipse-foundation.org), as described by the [Eclipse security process](https://www.eclipse.org/security/). Do not report them in public issues or discussions.
