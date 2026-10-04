<a id="troubleshooting"></a>

Find the part of the connection or service operation that failed, then use its result and logs
to investigate.

> Outline for Milo 1.2.0-SNAPSHOT. Detailed diagnosis steps are being written.

## Planned coverage

| Symptom | Related guide |
| --- | --- |
| Discovery or connection fails | [Connecting](Client-Connecting), [server configuration](Server-Configuration) |
| Certificate or security-policy rejection | [Client security](Client-Security), [server security](Server-Security), [policies](Security-Policies) |
| Authentication or access denied | [Connecting](Client-Connecting), [access control](Server-Access-Control) |
| Read or write returns a bad status | [Reading](Client-Reading), [writing](Client-Writing), [data types](Data-Types) |
| Subscription values or events do not arrive | [Subscriptions](Client-Subscriptions), [sampling](Server-Sampling), [events](Server-Events) |
| Recovery stalls or requests exceed limits | [Recovery and limits](Client-Recovery-and-Limits) |

## Collecting evidence

Record the Milo version, endpoint security settings, operation, status code, and relevant logs.
[Diagnostics and Wireshark](Diagnostics-and-Wireshark) links to the current key-logging guide and
example. Remove credentials and private key material before sharing a report.

## Getting help

Ask usage questions in [GitHub Discussions](https://github.com/eclipse-milo/milo/discussions).
Report reproducible bugs in [GitHub Issues](https://github.com/eclipse-milo/milo/issues).
