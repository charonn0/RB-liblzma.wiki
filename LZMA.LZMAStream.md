# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).LZMAStream

## Class Declaration
```realbasic
 Protected Class LZMAStream
 Implements Readable,Writeable
```

## Remarks
This represents a LZMA stream. Depending on the initialization options this class can read/write streams compressed using LZMA1, LZMA2, raw lzma, or XZ.

A LZMAStream has a reference to a `Writeable` object to which all compressed output is ultimately written; this is the "output stream". A corresponding `Readable` object is the ultimate source for all compressed input; this is the "input stream".

Typically, when compressing you only specify the output stream and when decompressing only the input stream. However both may be used simultaneously. This can be useful if you need to read and write both compressed and uncompressed bytes from a single stream, or to create one end of a (de)compressed "pipe" by using two distinct streams.

This class implements the [Readable](http://docs.xojo.com/index.php/Readable) and [Writeable](http://docs.xojo.com/index.php/Writeable) class interfaces.

## Methods
* [Close](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Close)
* [Constructor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Constructor)
* [EOF](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.EOF)
* [Flush](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Flush)
* [Lookahead](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Lookahead)
* [Read](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Read)
* [ReadError](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.ReadError)
* [Write](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Write)
* [WriteError](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.WriteError)

## Properties
* [BufferedReading As Boolean](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.BufferedReading)
* [Compressor As LZMA.Compressor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Compressor)
* [Decompressor As LZMA.Decompressor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Decompressor)
* [IsReadable As Boolean](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.IsReadable)
* [IsWriteable As Boolean](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.IsWriteable)
* [LastError As ErrorCodes](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.LastError)
* [TotalIn As UInt64](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.TotalIn)
* [TotalOut As UInt64](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.TotalOut)

## Shared Methods
* [Create](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Create)
* [Open](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Open)

## Example
This example creates an in-memory compression stream by calling [Constructor(MemoryBlock)](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Constructor), and writes some data that will be compressed using GZip at maximum compression:

```realbasic
  Dim output As New MemoryBlock(0)
  Dim compressor As New LZMA.LZMAStream(output)
  compressor.Write("Hello, world!")
  compressor.Close
```
