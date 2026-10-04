<a id="data-types"></a>

Map OPC UA values to Java and work with built-in and application-defined types.

> Outline for Milo 1.2.0-SNAPSHOT. The resources below are available while this guide is being written.

## Planned coverage

- Built-in mappings, unsigned values, arrays, and Matrix.
- Variant, DataValue, and ExtensionObject.
- Dynamic type discovery, structures, unions, and optional fields.
- Registering custom codecs and working with legacy dictionaries.

## Examples and reference

- [Custom-type read/write example](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/ReadWriteCustomDataTypeNodeExample.java)
- [Legacy dictionary example](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/client-examples/src/main/java/org/eclipse/milo/examples/client/LegacyDataTypeDictionaryExample.java)
- [CustomStructType](https://github.com/eclipse-milo/milo/blob/d10a0122da823b81918de4c4109da517634575f8/milo-examples/server-examples/src/main/java/org/eclipse/milo/examples/server/types/CustomStructType.java)

## Related pages

- [Reference](Reference)
- [Encodings](Encodings)
