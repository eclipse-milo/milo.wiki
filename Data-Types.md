<a id="data-types"></a>

> Milo **1.2.0-SNAPSHOT**, Java 17. API baseline [7faaf4f0516c](https://github.com/eclipse-milo/milo/tree/7faaf4f0516ca3f286c4205c0250a40cc190b11e).

<a id="planned-coverage"></a>

OPC UA values carry a declared type and shape, and sometimes a quality and timestamp envelope. Choose Java values that match all three, because a numerically similar Java type is not automatically interchangeable on the wire. See [Getting started](Getting-Started) for dependencies and [OPC UA concepts](OPC-UA-Concepts) for NodeId and namespace identity.

## Built-in mappings and unsigned values

| OPC UA type | Typical Milo/Java representation |
| --- | --- |
| Boolean | `Boolean` |
| SByte, Int16, Int32, Int64 | `Byte`, `Short`, `Integer`, `Long` |
| Byte, UInt16, UInt32, UInt64 | `UByte`, `UShort`, `UInteger`, `ULong` |
| Float, Double | `Float`, `Double` |
| String, Guid | `String`, `UUID` |
| DateTime | `DateTime` |
| ByteString, XmlElement | `ByteString`, `XmlElement` |
| NodeId, ExpandedNodeId, QualifiedName, LocalizedText | The correspondingly named Milo types |
| StatusCode, DataValue, Variant | The correspondingly named Milo wrappers |
| A structured value in a Variant | Usually an `ExtensionObject`, decoded using a matching context |
| Enumeration on the generic wire path | An Int32 value. Typed codecs can expose enum classes. JSON VERBOSE uses named enum strings in structure fields. |

The factories in `org.eclipse.milo.opcua.stack.core.types.builtin.unsigned.Unsigned` distinguish numeric conversion from bit reinterpretation. `ubyte(byte)`, `ushort(short)`, `uint(int)`, and `ulong(long)` preserve the supplied bits, so `uint(-1)` is 4,294,967,295. The wider numeric and text overloads, such as `uint(long)` and `ulong(BigInteger)`, reject out-of-range magnitudes with `NumberFormatException`. Inspect UInt32 with `longValue()` and UInt64 with `toBigInteger()`. `ULong.longValue()` returns the raw signed bits.

`Variant` infers its wire type from the Java value. `new Variant(42)` is Int32 and `new Variant(42L)` is Int64. A Java `byte[]` is an SByte array. Use `ByteString.of(bytes)` for a ByteString.

The constructor does not validate its argument. Prefer typed factories such as `ofUInt32`, `ofStruct`, and `ofMatrix`, or `Variant.of(...)`, which rejects unsupported classes, scalar nested Variants, DiagnosticInfo, and multidimensional Java arrays. Variant arrays are allowed, but a Variant directly containing another Variant is not.

## Arrays, Matrix, and DataValue

A one-dimensional array and a scalar have different ValueRanks. A `Matrix` holds a multidimensional value as flattened elements, dimensions, and element-type metadata. Prefer a nested-array factory such as `Matrix.ofUInt32(UInteger[][])` when possible.

With a flat constructor, the application must make the element count equal the dimension product. Constructors use Java assertions for basic shape and type checks and do not check that product. Binary Variant encoding can write a count mismatch that fails only at decode time, with `Bad_DecodingError`.

Binary decoding produces boxed arrays. JSON decoding produces primitive arrays for Boolean, SByte, Int16, Int32, Int64, Float, and Double, in both Variant arrays and flattened Matrix elements. Unsigned and object types remain object arrays. For example, the same Int32 matrix has `Integer[]` elements after Binary decoding and `int[]` after JSON decoding. Inspect `Matrix.getElementType()` or access elements with `java.lang.reflect.Array` instead of assuming one array class. This difference also exists in 1.1.7.

`Matrix.ofNull()` represents a null Matrix, which `isNull()` detects. In 1.2, Binary Matrix field decoders return that object, where 1.1 returned Java null. Inside a Binary Variant, `Matrix.ofNull()` instead becomes a null Variant whose Java payload is null. Encoding an empty Matrix inside a Variant can change its dimensions, as described in [encoding boundaries](Encodings#limits-malformed-input-and-unsupported-combinations).

This fragment uses `uint(...)` from `Unsigned` and `Instant` from `java.time`:

```java
Matrix grid =
    new Matrix(
        new UInteger[] {uint(1), uint(2), uint(3), uint(4_000_000_000L)},
        new int[] {2, 2},
        OpcUaDataType.UInt32);
DataValue sample =
    new DataValue(
        new Variant(grid),
        StatusCode.GOOD,
        new DateTime(Instant.parse("2026-01-01T00:00:00Z")));
```

The 2-by-2 matrix ends with the UInt32 value 4,000,000,000. A round trip through the current JSON mapping preserves that magnitude, the dimensions, and both timestamps. This three-argument `DataValue` constructor sets **both source and server time** to the supplied value. Use `DataValue.valueOnly(...)` for no timestamps, or `DataValue.newValue()` to set them independently.

Check `DataValue.statusCode()` before using its payload. A successful service response can still contain a DataValue with bad quality. Java null, a null Matrix, an empty array, a null or empty ByteString, an absent optional member, and a bad DataValue with no usable value are distinct states.

## Discover and decode a custom structure

A client can use a registered Java codec or discover definitions from the server. The usual read workflow is:

1. Connect and resolve the Variable NodeId using the server's namespace URI.
2. Read the DataValue and check its status.
3. Decode its ExtensionObject with the connected client's matching encoding context.
4. Inspect the returned structure type and fields before using them.

The type-tree and dynamic-manager factories both default to eager discovery. The first `getDynamicEncodingContext()` call builds the tree and codecs with network I/O. Lazy factories instead resolve custom metadata on demand. Configure factories before discovery. Discovery must succeed within the Session's access and operation limits. A lazy resolution failure stays cached until `clearFailedResolutions()` on the lazy manager or the next Session reset.

Every Session establishment resets the client's type tree, dynamic manager, and dynamic context. Fetch the dynamic context again after reconnecting. Retained decoded values still refer to their previous metadata. Use `getStaticEncodingContext()` with registered codecs when you need generated or application Java classes.

Given a connected `OpcUaClient` and a Variable NodeId resolved from the server's namespace URI, this helper checks quality and decodes an ExtensionObject:

```java
static UaStructuredType readStructure(OpcUaClient client, NodeId variableId) throws UaException {
  DataValue value = client.readValue(0, TimestampsToReturn.Both, variableId);
  if (!value.statusCode().isGood()) {
    throw new UaException(value.statusCode());
  }
  if (!(value.value().value() instanceof ExtensionObject encoded)) {
    throw new IllegalArgumentException("Expected a structured value");
  }
  return encoded.decode(client.getDynamicEncodingContext());
}
```

For the fixture's `TestNamespace` matrix structure, the helper returns a `DynamicStructType` whose `getMembers()` map includes `BuiltinMatrix`, `EnumMatrix`, and `StructMatrix`. `BuiltinMatrix` is a 2-by-2 matrix of Int32 values 0 through 3.

A missing Variable raises `Bad_NodeIdUnknown` before decoding. A scalar Variable raises the helper's `IllegalArgumentException`. Decode failures propagate as unchecked `UaSerializationException`. Check the actual structure type instead of casting every result to `DynamicStructType`.

The namespace table, definitions, encoding IDs, and codecs must describe the same model generation. `ExtensionObject.decode(...)` caches its first successful result **per object**, regardless of later context or encoding arguments. A second call cannot switch a dynamically decoded value to an application class. Read a fresh ExtensionObject after changing registrations or contexts, and handle retained values explicitly across model changes.

An unknown codec typically raises `Bad_DecodingError`. A missing JSON or XML encoding module raises `Bad_EncodingError` with "encoding not registered".

## Optional fields, unions, and subtypes

`DynamicStructType.getMembers()` is keyed by declared field names. For a StructureWithOptionalFields, the presence of a map key selects the optional field. Omitting the key omits the field. Including the key with a null value selects the field and passes null to its encoder, which works only for field types that accept null. Do not infer absence from `map.get(...) == null` alone.

Field names are not validated. Unknown keys are ignored, an optional-field typo omits the field, and a required-field typo supplies null. Build keys from `getDataTypeDefinition().getFields()`, and keep required fields and declared scalar and array ranks consistent.

`DynamicUnionType` carries at most one `UnionValue(fieldName, fieldValue)`. A null UnionValue means no member is selected. A selected nullable member with a null payload is a different state. `getValue()` and `is(fieldName)` expose the selection. Unknown names fail encoding, and an invalid wire switch value fails decoding.

Subtype-enabled fields must identify the actual structured type. Dynamic codecs can return `UaStructuredType[]` for subtype-enabled structure arrays and ExtensionObject arrays inside Variant fields. Do not cast those arrays to one concrete dynamic type. Null ExtensionObjects in those arrays become Java null. If an ExtensionObject in a BaseDataType or Variant field fails to decode, the dynamic codec keeps the raw ExtensionObject value or array and logs at debug level. Preserve the array shape independently of each element's subtype.

## Register a codec

Use a `GenericDataTypeCodec<T>` when the application has a stable Java representation. Implement `getType()`, `encodeType(...)`, and `decodeType(...)` with consistent field order and names, and with matching scalar, array, enum, Matrix, and structure calls. The value's `UaStructuredType` identity methods must match the server metadata. Register both the DataType ID and available encoding IDs, resolved against the actual namespace table:

```java
client
    .getStaticDataTypeManager()
    .registerType(dataTypeId, codec, binaryEncodingId, xmlEncodingId, jsonEncodingId);
```

Here `codec` is the application codec. `registerType` overwrites existing type and supplied encoding lookups, including built-in registrations. A null or OPC UA null encoding ID leaves that existing mapping unchanged.

Registration is local. It does not publish a DataType node to the server or make an incompatible peer understand the model.

For a temporary registration, `acquireType(...)` rejects collisions with `IllegalStateException` and returns a `RegistrationHandle`. Keep the handle while the codec is needed, then close it. A custom manager that does not support this method throws `UnsupportedOperationException`.

On a server, publish the DataType, definition, type hierarchy, and encoding relationships, then register the corresponding codec with the server's static manager. See [ExampleNamespace.registerCustomStructType](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/ExampleNamespace.java#L771) for a server registration.

For XML, `XmlDataTypeCodec` supplies declaring-model mappings for inherited fields. The encoding context's `getXmlNamespaceUris()` maps those model URIs to XML schema namespaces. Use `withXmlNamespaceUris(...)` to add authoritative mappings. Without a mapping, the model URI is used as the XML namespace. For JSON optional-field and union headers, use the dedicated encoding-mask and switch-field APIs described in [Encodings](Encodings).

<a id="legacy-dictionaries-and-ownership"></a>

## Legacy dictionaries

The legacy dictionary reader, manager, and corresponding dtd-core packages have been deprecated for removal at package level since 1.0.0, and the GDS dictionary package since 1.2.0. Package-level deprecation does not produce normal compiler warnings. Prefer DataTypeDefinition-based designs for new models.

A client reading from a server that exposes only the older DataTypeDictionary mechanism needs the legacy initializer in `milo-dtd-reader`. Configure `DataTypeManagerFactory.eager(new LegacyDataTypeManagerInitializer(client))` through `setDynamicDataTypeManagerFactory(...)` before discovery, as the linked legacy example does. This is an explicit alternative to the default DataTypeDefinition mechanism, not an automatic fallback, and it does not guarantee support for every vendor dictionary.

That example targets an external Unified Automation demo server and a vendor-specific Variable. Its hardcoded address and namespace indexes are not local tutorial defaults. Supply your own reachable server, trust and identity configuration, model, and resolved NodeIds, then validate dictionary parsing, reads, and writes there. The example body was tested against a local Milo BSD dictionary fixture, not the vendor server.

## Ownership

Scope each codec registry to the client or server whose tables it uses. `DefaultEncodingContext` starts with only namespace 0 and returns the JVM-wide `OpcUaDataTypeManager.getInstance()`. Do not register one application's model in that shared singleton.

Keep I/O out of encode and decode callbacks. Discover metadata beforehand, or let the configured client resolver own it. Disconnect owned clients, and dispose of application buffers and writers at the end of their lifetimes.

If encoding fails before a Write is sent, the call performs no server write. Successful encoding says nothing about whether the server accepts the value.

## Examples and reference

- [Runnable fixture: WikiDataTypesTest](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiDataTypesTest.java)
- [Runnable fixture: WikiEncodingGuidesTest](https://github.com/eclipse-milo/milo/blob/d5d248e52e085606948f01ca308f2c007f759859/opc-ua-sdk/integration-tests/src/test/java/org/eclipse/milo/opcua/sdk/client/WikiEncodingGuidesTest.java)

- [Custom Java codec read/write example](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReadWriteCustomDataTypeNodeExample.java)
- [Legacy dictionary example and external prerequisite](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/LegacyDataTypeDictionaryExample.java)
- [Custom structure codec](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/types/CustomStructType.java)
- [Client type metadata lifecycle](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-client/src/main/java/org/eclipse/milo/opcua/sdk/client/typetree/package-info.java)
- [Dynamic structure codec](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-core/src/main/java/org/eclipse/milo/opcua/sdk/core/types/codec/DynamicStructCodec.java)
- [Dynamic union codec](https://github.com/eclipse-milo/milo/blob/7faaf4f0516ca3f286c4205c0250a40cc190b11e/opc-ua-sdk/sdk-core/src/main/java/org/eclipse/milo/opcua/sdk/core/types/codec/DynamicUnionCodec.java)

## Related pages

[Reference](Reference) · [Encodings](Encodings) · [Client nodes](Client-Nodes) · [Server data access](Server-Data-Access)
