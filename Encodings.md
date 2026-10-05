<a id="encodings"></a>

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

Encode and decode OPC UA values with a context that supplies the matching namespace tables, limits, and codecs. An encoding module does not select a network transport or supply an HTTP, WebSocket, or PubSub runtime.

For stored data:

1. Choose a context with the matching model and namespace tables.
2. Select the encoding explicitly.
3. Encode the value and retain its format version and namespace identities.
4. Decode it with the matching context and check the result before relying on the stored representation.

## Modules and contexts

Use the same Milo version for `milo-stack-core` (Binary), `milo-encoding-xml` (XML), and `milo-encoding-json` (JSON). The separate `codec-json` project is an incubating experiment, not the `milo-encoding-json` module documented here. See [Getting started](Getting-Started) for version alignment.

An `EncodingContext` supplies the `DataTypeManager`, `EncodingManager`, namespace and server tables, XML namespace mappings, and `EncodingLimits`. `DefaultEncodingContext` starts with namespace 0 and uses the shared JVM-wide `OpcUaDataTypeManager` singleton. Use it for standard-type examples, but do not install application codecs into that singleton. For application-defined types, use a client or server context with the matching model metadata. A namespace index is meaningful only against that context's table.

`UaEncoder` and `UaDecoder` define the shared primitive, array, Matrix, enum, and structure operations. Binary encoding serves the normal OPC TCP transport. The `transport-https` and `transport-websocket` modules are incubating and unpublished. WebSocket subprotocol negotiation does not provide a JSON message codec.

## Round-trip an ExtensionObject

An `ExtensionObject` records an encoded structure and its encoding or type identity. In this fragment, `context` is `new DefaultEncodingContext()` and `encoding` is one of `OpcUaDefaultBinaryEncoding.getInstance()`, `OpcUaDefaultXmlEncoding.getInstance()`, or `OpcUaDefaultJsonEncoding.getInstance()`:

```java
Range original = new Range(0.0, 100.0);
ExtensionObject encoded = ExtensionObject.encode(context, original, encoding);
Range decoded = (Range) encoded.decode(context, encoding);
```

All three encodings reconstruct the Range with Low 0.0 and High 100.0. Binary and XML ExtensionObjects identify their encoding node, while JSON uses the DataType NodeId. The overload of `ExtensionObject.encode(...)` without an encoding argument uses Binary. The selected encoding module and codec must exist. If a required JSON or XML module is absent, decoding fails with `Bad_EncodingError` and "encoding not registered".

An ExtensionObject caches the first successful `decode`, even if later calls pass a different context or encoding. Use a fresh ExtensionObject, such as a new read result, after changing contexts or registrations. `transcode(...)` catches a serialization failure, logs it, and returns the original object. Check its result instead of assuming the conversion succeeded.

When you use a Binary encoder or decoder directly, the application owns the Netty ByteBuf and must release it. Close XML and JSON encoders, and any streams or writers you own. Closing a JSON encoder also closes the supplied Writer. Closing an XML encoder closes its XMLStreamWriter, but the application still owns the underlying Writer.

Do not share mutable encoder or decoder instances across concurrent operations. The high-level ExtensionObject path hides intermediate buffers, but the application still owns external input and output resources.

## Current JSON representation

The 1.2 mapping follows the OPC UA 1.05 representation, with differences that include those noted below. Valid JSON syntax alone does not make a valid OPC UA value, because type identity and field rules still apply. The encoder and decoder both default to COMPACT. For VERBOSE input, call `decoder.setEncoding(OpcUaJsonEncoder.Encoding.VERBOSE)` before decoding.

The decoder does not detect the mode. Match it to the encoder for structures with optional fields, unions, or enums. COMPACT writes enum fields as numbers, and VERBOSE writes named enums as `Name_Value` strings. A mismatch in either direction can raise `Bad_DecodingError` for unexpected members or incompatible enum tokens.

With a standard `EncodingContext`, this fragment writes and reads a scalar Int32 DataValue. It belongs inside a method that declares or catches `Exception`, because the encoder's `close()` declares it:

```java
String json;
try (var encoder = new OpcUaJsonEncoder(context)) {
  encoder.encodeDataValue(null, DataValue.valueOnly(new Variant(42)));
  json = encoder.getOutputString();
}
DataValue decoded = new OpcUaJsonDecoder(context, json).decodeDataValue(null);
```

The fragment produces this exact output, which its decoder then parses:

```json
{"UaType":6,"Value":42}
```

The type tag and Value share the DataValue object. Status and timestamp fields are siblings when present. A Matrix keeps its dimensions alongside its flattened values. JSON decoders return primitive arrays for several built-in types, as described in [array representations](Data-Types#arrays-matrix-and-datavalue).

In Variant arrays, null String and ByteString entries use JSON null and keep their positions. A String entry decodes as Java null, and a ByteString entry decodes as `ByteString.NULL_VALUE`. Other element types have no common null rule.

For example, in a Milo-to-Milo Variant array round trip, a Java `null` DateTime entry is written as `0001-01-01T00:00:00Z`. It decodes as a DateTime object whose `isNull()` is false. `DateTime.NULL_VALUE` is written as `1601-01-01T00:00:00Z` and decodes back to `DateTime.NULL_VALUE`. This differs from [OPC 10000-6 1.05.07 §5.4.2.6](https://reference.opcfoundation.org/specs/OPC-10000-6/5.4.2.6), which defines `0001-01-01T00:00:00Z` as the null DateTime. Map DateTime nulls explicitly when exchanging JSON with other products, and test that mapping with each peer.

Reject or replace null Boolean and numeric elements before encoding a Variant array. In both JSON modes, Boolean, SByte, Int16, and Int32 nulls encode as JSON null, but decoding them fails with `Bad_DecodingError`. For Byte, UInt16, UInt32, Int64, UInt64, Float, and Double, the encoder throws an unchecked `NullPointerException` instead of `UaSerializationException`. Validate other element types against the representation your application needs. Java null does not imply a JSON-null round trip.

A Binary ExtensionObject, including one read over OPC TCP, becomes a JSON envelope with `UaTypeId`, `UaEncoding` 1, and a base64 `UaBody`. An XML ExtensionObject uses `UaEncoding` 2 and a base64 UTF-8 body. A `UaStructuredType` placed directly in a Variant first takes the Binary path, so it also stays opaque.

For inline fields, explicitly encode the structure as JSON first. Here `context` is `new DefaultEncodingContext()`, `range` is `new Range(0.0, 100.0)`, and the enclosing method declares `throws Exception`:

```java
ExtensionObject jsonStructure =
    ExtensionObject.encode(context, range, OpcUaDefaultJsonEncoding.getInstance());
String inline;
try (var encoder = new OpcUaJsonEncoder(context)) {
  encoder.encodeDataValue(null, DataValue.valueOnly(new Variant(jsonStructure)));
  inline = encoder.getOutputString();
}
```

The resulting JSON includes a `UaTypeId` that identifies the DataType and a `High` field of 100, with no `UaBody` wrapper. It decodes to the same Range.

To convert a received Binary or XML body, decode it with its matching context, then explicitly encode the returned structure as JSON. Wrapping a Binary or XML ExtensionObject in JSON instead preserves the opaque body and does not convert its fields.

Wrapping needs a reverse `getDataTypeId(NodeId)` lookup, and an unresolved DataType ID raises `Bad_EncodingError`. Custom managers must implement the lookup, because its default returns null. The client's `LazyClientDataTypeManager` performs reverse lookup only on registrations already present. It does not discover an unresolved custom type during `getDataTypeId(...)`. For a freshly read custom Binary ExtensionObject, first resolve `manager.getCodec(encoded.getEncodingOrTypeId())` and check for null, or decode the structure before explicitly encoding it as JSON.

## Migrating 1.1 JSON and custom codecs

Keep an explicit format version with persisted JSON. A successful trial decode does not identify its version:

- A bare scalar Int32 Variant from 1.1.7 already uses `UaType` and `Value`, and it decodes unchanged in 1.2. Compatibility depends on the payload, not just the outer Variant shape. The 1.2 decoder also accepts the older `Type` and `Body` aliases for Variant members.
- A 1.1.7 DataValue nests that Variant under `Value`. 1.2 rejects this layout with `Bad_DecodingError`.
- A 1.1.7 JSON-native ExtensionObject wraps fields under `UaBody` and already uses the DataType ID. 1.2 can read its envelope, but decoding the structure then fails because the old wrapper is not unwrapped.
- A 1.1.7 Binary or XML ExtensionObject envelope uses its encoding ID as `UaTypeId`. The 1.2 decoder expects the DataType ID, so it rejects these legacy envelopes with `Bad_DecodingError` before decoding the inner structure. It also rejects a bare Variant containing such an envelope. XML has a second change: 1.1.7 stored XML text in `UaBody`, while 1.2 expects base64 UTF-8. Replacing only the ID is not enough for XML.

The two Milo versions use the same Java package names. Convert in **separate processes or isolated class loaders**, with the old and new codecs each matched to their model:

1. In the old process, read the explicit format version and decode the old JSON. Check quality, value types, and shape before exporting.
2. Write an intermediate format that both versions understand. The fixtures use OPC UA Binary plus a versioned manifest. For application models, record the old process's namespace URI table in index order alongside the intermediate, because Binary NodeIds and encoding IDs carry indexes. Decode JSON and XML ExtensionObject bodies and re-encode them as Binary first. Do not relabel their bytes.
3. In the 1.2 process, restore the namespace table from the recorded URIs in the same index order, and read the intermediate with the matching codecs. Check the results, then explicitly encode them in the current JSON representation. Decode that JSON again and compare semantic results before replacing stored data.

The paired `JsonMigrationTest` fixtures follow this procedure in separate JVMs, one on released 1.1.7 and one on this 1.2 baseline. Run the old project first, and keep its exchange directory until the new project finishes.

The 1.1.7 encoder already collapses a null ByteString into an empty string. The migration preserves the resulting empty bytes but cannot recover the lost null identity. The null Matrix **field** representation also changed: the same Binary bytes decode to Java null in 1.1.7 and to `Matrix.ofNull()` in 1.2.

The fixtures use namespace 0 only. Binary is not a blanket compatibility guarantee. Reject invalid dimensions and count mismatches before export. Separately test application-specific structures, optional fields, unions, empty values, and actual stored records. Keep backups. See [the versioned migration guide](Release-Notes-1.2.0#serialization).

Custom codecs must replace generic UInt32 writes and reads of an EncodingMask or SwitchField with `encodeEncodingMask`, `decodeEncodingMask`, `encodeSwitchField`, and `decodeSwitchField`. The decoder methods take declared field names, so VERBOSE JSON can associate named optional and union fields correctly. A codec that happens to work in Binary is not necessarily valid in VERBOSE JSON. Use the corresponding struct, enum, and Matrix methods instead of hand-encoding each format's representation.

`milo-encoding-xml` no longer brings in JAXB dependencies. Applications that use JAXB must declare it themselves.

XML field namespace mappings follow the declaring model and can differ for inherited fields. These mappings are separate from namespace indexes in NodeIds. Use `XmlDataTypeCodec` for declaring-model mappings and `EncodingContext.withXmlNamespaceUris(...)` to map model URIs to schema namespaces. Without a context mapping, the model URI is used as the XML namespace. Do not strip namespace information to make input appear compatible.

## Limits, malformed input, and unsupported combinations

JSON decoding limits input to MaxMessageSize UTF-16 code units, including whitespace. A value of zero or less still applies the default limit of 2,097,152 code units. MaxRecursionDepth bounds buffered containers and nested ExtensionObject decoding. It does not count the streamed outer DataValue or Variant wrapper. Exceeding either bound raises `Bad_EncodingLimitsExceeded`. These limits are separate from OPC TCP framing and service operation limits.

The decoder accepts JSON object members in any valid order. Structures and buffered Variant and ExtensionObject bodies reject duplicate members. Top-level DataValue and Variant members are not checked for duplicates, and the last occurrence wins. This includes `Value`, `Dimensions`, `Status`, timestamps, and the `UaType` and `Type` aliases. Directly streamed built-in objects such as LocalizedText have the same limitation.

Do not use this decoder as a general duplicate-key validator. If your application needs that guarantee, reject duplicate keys before decoding.

Duplicate members inside a buffered Value object, unexpected DataValue members, and a nested Variant without the required sibling type tag all fail with `Bad_DecodingError`. A truncated Binary Range and an out-of-range XML Int32 also fail with decoding errors. Treat these failures as diagnostics, not as a reason to accept malformed data as a different type.

XML arrays must use the expected direct-child structure. Invalid lexical values, integer overflow, and date-only DateTimes fail with `Bad_DecodingError`. Validate custom codecs for namespaces, optional-field and union headers, empty and null values, and unread extra fields in every format you use.

For a **Matrix inside a Binary Variant**, an empty Matrix with zero or negative dimensions becomes an empty one-dimensional array. A nonempty Matrix fails with `Bad_EncodingError` unless it has at least two dimensions and every dimension is positive. A positive dimension product that differs from the element count can encode successfully but fails decoding with `Bad_DecodingError`.

A **Binary structure-field** `encodeMatrix(...)` preserves nonnegative dimensions such as `[0, 2]`. If any dimension is zero and none is negative, the encoder writes no elements, so a nonempty Matrix silently decodes as empty. With all dimensions positive, only a [Java assertion](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/encoding/binary/OpcUaBinaryEncoder.java#L1376) checks the element count, and the JVM disables assertions by default. The encoder can write a negative dimension, but the field decoder rejects it with `Bad_DecodingError`. Enforce shape and element-count invariants in application code before encoding.

An empty **XML structure-field Matrix** (no elements and a zero or negative dimension) is written as nil and decodes as `Matrix.ofNull()`. Its original dimensions and the empty-versus-null distinction are lost. Account for these format-specific conversions when handling [null and empty values](Data-Types#arrays-matrix-and-datavalue).

On JSON decode, an unknown namespace URI **does not raise an error**. A NodeId becomes a namespace-0 String NodeId containing the original text. A QualifiedName becomes a namespace-0 name containing it. The result does not identify the intended node or browse name.

On encode, a missing namespace index has different consequences. QualifiedName and index-based ExpandedNodeId raise `Bad_EncodingError`. A NodeId instead becomes a namespace-0 String identity containing its original parseable text, so numeric `ns=5;i=1` encodes as `s=ns=5;i=1`. That also changes the node identity. Validate the namespace table before encoding.

The encoder writes a nonzero QualifiedName namespace as `nsu=<uri>;<name>`. A numeric prefix such as `1:Name` decodes as namespace 1, even when that text was the name of a namespace-0 QualifiedName. Such a name does not keep its identity through this string grammar.

An unregistered codec raises `Bad_DecodingError` on decode. Handle `UaSerializationException` and inspect its status and cause, including when the selected encoding does not match the ExtensionObject kind. Validate array elements before encoding, because the [JSON null-element cases](#current-json-representation) can throw an unchecked `NullPointerException`. A successful local round trip proves a representation only for the tested context. Test exchange with each peer product separately.

## Examples and reference

- [Legacy JSON exporter (Milo 1.1.7)](https://github.com/eclipse-milo/milo/blob/d6b1cede65cbd8adfdbd570a372cc7a77e17c0c3/milo-examples/wiki-examples/migration-1.1.7/src/test/java/org/eclipse/milo/examples/migration/JsonMigrationTest.java)
- [Current JSON importer (Milo 1.2.0-SNAPSHOT)](https://github.com/eclipse-milo/milo/blob/d6b1cede65cbd8adfdbd570a372cc7a77e17c0c3/milo-examples/wiki-examples/migration-1.2.0-SNAPSHOT/src/test/java/org/eclipse/milo/examples/migration/JsonMigrationTest.java)
- [Runnable fixture: WikiEncodingGuidesTest](https://github.com/eclipse-milo/milo/blob/d6b1cede65cbd8adfdbd570a372cc7a77e17c0c3/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiEncodingGuidesTest.java)

Encoding contracts and implementation:

- [Stack module list](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/pom.xml)
- [Shared encoder contract](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/encoding/UaEncoder.java)
- [JSON encoder](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/encoding-json/src/main/java/org/eclipse/milo/opcua/stack/core/encoding/json/OpcUaJsonEncoder.java)
- [JSON decoder and limits](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/encoding-json/src/main/java/org/eclipse/milo/opcua/stack/core/encoding/json/OpcUaJsonDecoder.java)
- [XML codec namespace adapter](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/encoding-xml/src/main/java/org/eclipse/milo/opcua/stack/core/encoding/xml/XmlDataTypeCodec.java)
- [ExtensionObject identity and conversions](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-stack/stack-core/src/main/java/org/eclipse/milo/opcua/stack/core/types/builtin/ExtensionObject.java)

## Related pages

[Reference](Reference) · [Data types](Data-Types) · [1.2.0 migration guide](Release-Notes-1.2.0)
