# KonFoo Wiki

**KonFoo** is a Python library for decoding byte streams. KonFoo helps you to decode a byte stream from any data provider into a meaningful representation by just declaring how the different parts of a byte stream should be represented (mapped to a field). You can store the representation as an `.ini` file to analyse the byte stream data. The built-in decoder hook `decode(buffer=bytes(), index=Index(), **option)` allows you to adapt the representation during the decoding itself. The built-in decoding-reader `read_from(provider, ...)` is able to follow nested absolute or relative pointers to decode the byte stream requested from the data provider. After decoding (reading) the byte stream provided by the data provider the built-in encoding-writer `write_to(provider, member, ...)` is able to manipulate the value of any field or fields in the representation and write it back to the data provider.


## KonFoo Enhancement Proposals

* [KEP 0: KonFoo Enhancement Proposals](https://github.com/JoeVirtual/KonFoo/wiki/KEP-0:-KonFoo -Enhancement-Proposals)

