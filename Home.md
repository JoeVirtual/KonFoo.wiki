# KonFoo Wiki

**KonFoo** is a Python library for decoding byte streams. KonFoo helps you to decode a byte stream retrieved from any data provider (data source) into a meaningful representation by just declaring how the different parts of a byte stream should be represented (mapped to fields). You can store the representation as an `.ini` file to analyse the byte stream data. The built-in decoder hook `decode(buffer=bytes(), index=Index(), **option)` allows you to adapt the representation during the decoding on the fly. The built-in decoding-reader (pointer) `read_from(provider, ...)` is able to follow nested absolute or relative pointers to retrieve the byte stream from the data provider necessary for its referenced data object and to decode (map) it. After decoding (reading) the byte stream provided by the data provider the built-in encoding-writer (pointer) `write_to(provider, member, ...)` is able to manipulate the value of any field or fields in the representation and transfer it back to the data provider to write it into the data source.


## KonFoo Enhancement Proposals

* [KEP 0: KonFoo Enhancement Proposals](https://github.com/JoeVirtual/KonFoo/wiki/KEP-0:-KonFoo -Enhancement-Proposals)

