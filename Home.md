# KonFoo Wiki

**KonFoo** is a Python library for decoding byte streams. KonFoo helps you to decode a byte stream retrievable through a data `provider` to any kind of data source into a meaningful representation by just declaring how the different parts of a byte stream should be represented, respectively mapped to `fields`. 

You can store the representation as an `.ini` file to analyse the byte stream data. 

The built-in decoder hook `decode(buffer, index, ...)` available for all `Container` and `Field` classes allows you to adapt even expand or declare the representation during the decoding/reading on the fly.

The built-in deserializer "decoding-reader" provided by the `Pointer` class (called through the `read_from(provider, ...)` method) is able to follow even nested absolute or relative pointers to retrieve the byte stream from the data `provider` necessary for its referenced data object and to decode (map) it.

After decoding (reading) the byte stream provided by the data `provider` the built-in serializer "encoding-writer" provided also by the `pointer` class (called through the `write_to(provider, member, ...)` method) is able to transfer the manipulated values of any `container` or `field` in the representation back to the data `provider` to write it into its data source.

## KonFoo Enhancement Proposals

* [KEP 0: KonFoo Enhancement Proposals](https://github.com/JoeVirtual/KonFoo/wiki/KEP-0:-KonFoo -Enhancement-Proposals)

