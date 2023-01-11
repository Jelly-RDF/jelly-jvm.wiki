## Serialization and deserialization

The `jelly-core` module (...)

### Example: Apache Jena

### Example: RDF4J

## Implementing conversions for other libraries

Currently converters for the two most popular RDF JVM libraries are implemented – RDF4J and Jena. But it is possible to implement your own converters and adapt the Jelly serialization code to any RDF library with little effort.

To do this, you will need to implement three traits (interfaces in Java) from the `jelly-core` module: `ProtoEncoder`, `ProtoDecoderConverter`, and `ConverterFactory`.

### ProtoEncoder (serialization)

You can skip implementing this trait if you don't need serialization.

TODO

### ProtoDecoderConverter (deserialization)

You can skip implementing this trait if you don't need deserialization.

TODO

### ConverterFactory

TODO
