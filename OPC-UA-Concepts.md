<a id="opc-ua-concepts"></a>

> Applies to Milo **1.2.0-SNAPSHOT**. Source baseline [7faaf4f05](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e), 2026-10-04.

An OPC UA client uses services to inspect and interact with a server's address space. Start here before [Your first client](First-Client) or [Your first server](First-Server). You do not need to implement the wire protocol to use Milo's SDKs.

<a id="planned-coverage"></a>

## Nodes, attributes, and references

A Node represents an object, Variable, Method, type, or other modeled entity. Attributes describe that Node. A Variable's Value attribute carries the process value; its DataType, ValueRank, and ArrayDimensions describe the value's shape. A display name is a label, not an identifier.

References connect Nodes. `Organizes` commonly groups Nodes into folders, `HasComponent` describes components, and `HasTypeDefinition` connects an instance to its type. Browsing follows these references. A folder is not a filesystem directory, and browsing its children does not read their Values. [Address space](Server-Address-Space) explains the server side; [Browsing](Client-Browsing) explains navigation from a client.

## Identifiers and namespaces

A `NodeId` consists of a namespace index and a numeric, string, GUID, or opaque identifier. For example, `ns=2;s=Temperature` means string identifier `Temperature` in namespace index 2. This is an illustrative identifier, not a Node promised by every server. Namespace 0 contains standard OPC UA definitions, exposed as Milo's `NodeIds` constants.

Indexes belong to a server's current namespace table. Persist the namespace URI and identifier in application configuration, then resolve the URI through the connected client's `NamespaceTable`. Do not copy an index from another server or assume it survives a server reconfiguration. If the URI is absent, fail with a useful configuration error rather than silently using namespace 0.

An `ExpandedNodeId` can carry a namespace URI and server index. `ExpandedNodeId.toNodeId(NamespaceTable)` returns the local `NodeId` as an `Optional`, or an empty result when its namespace URI is unknown. A reference to another server may require a separate connection. A `QualifiedName` is a namespace-qualified browse name. A browse path follows reference and browse-name steps; it is neither a NodeId string nor a filesystem path, and translation can return multiple or partial matches.

## Channels, Sessions, and services

A SecureChannel carries messages. With a secured policy, `Sign` authenticates the applications and protects message integrity; `SignAndEncrypt` also protects confidentiality. Security policy and message security mode are separate choices; see [Policy, mode, and identity](Security-Policies#policy-mode-and-identity). A Session represents a client interaction and its user identity. An application certificate identifies the application; an anonymous, username, or X.509 user identity authenticates the user. These are separate decisions.

An ApplicationUri is the persistent identity of an application instance and must match the URI in its application certificate. Discovery returns endpoint descriptions: server connection URLs with the server identity, transport, security policy/mode, and supported user-token policies. A user-token policy identifies an accepted identity-token type and its protection policy. The client selects a transport, security policy, message security mode, and compatible user-token policy, then connects. `connect()` blocks; `connectAsync()` returns a future. Read, Write, Browse, Call, and subscription services operate through that connection. See [Connecting](Client-Connecting) and [Security policies](Security-Policies).

A service can fail as a whole, or succeed while individual operations fail. A completed future is not proof that every requested operation succeeded. Preserve per-operation status, input order, and diagnostics when reporting errors.

## Values, quality, and time

A `Variant` holds a typed scalar, array, or matrix. A `DataValue` combines a Variant, StatusCode, and optional source/server timestamps. Check the StatusCode before using the payload. Good, Uncertain, and Bad have different meanings; an application must decide whether an Uncertain value is usable for its purpose. Null payloads and absent timestamps are legal in some results.

The source timestamp describes the source's value time; the server timestamp describes the server's handling of the value. Neither a successful Read nor a new server timestamp alone proves fresh device acquisition. See [Reading](Client-Reading), [Data types](Data-Types), and [Data access](Server-Data-Access).

## Sampling and publishing

A MonitoredItem watches an attribute or events. For data items, the sampling interval governs acquisition; the publishing interval governs when a Subscription sends queued notifications. The server may revise requested intervals and queue sizes. Read the revised values rather than treating requested values as guarantees.

Filters and queue policies affect which changes are delivered. A notification stream is not automatically a lossless event log or historian. Check each item's status. `StatusCode.isOverflowSet()` identifies the overflow bit on data-item values; also handle subscription notifications of unrecovered data loss. Creating an item does not guarantee permission to read its value. Applications must delete items/subscriptions they no longer need and stop their clients during shutdown. See [Subscriptions](Client-Subscriptions), [Sampling](Server-Sampling), and [Historical access](Client-Historical-Access).

## Examples and reference

The [first client](First-Client) resolves a namespace URI, reads a Variable, checks its status and Java type, and disconnects. The [first server](First-Server) supplies the corresponding namespace and browsable Variable.

- [NodeId source and Javadoc](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/types/builtin/NodeId.java)
- [DataValue source and Javadoc](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/types/builtin/DataValue.java)

## Related pages

[Getting started](Getting-Started) · [Client SDK](Client) · [Server SDK](Server) · [Data types](Data-Types)
