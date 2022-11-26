# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[LZMAStream](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream).Constructor

## Method Signatures
```realbasic 
 Sub Constructor(Source As MemoryBlock, Preset As UInt32 = 6, MemoryLimit As UInt64 = 0, Checksum As LZMA.ChecksumType = LZMA.ChecksumType.CRC32)
 Sub Constructor(Source As BinaryStream, Preset As UInt32 = 6, MemoryLimit As UInt64 = 0, Checksum As LZMA.ChecksumType = LZMA.ChecksumType.CRC32)
 Sub Constructor(Engine As LZMA.Compressor, Destination As Writeable)
 Sub Constructor(Engine As LZMA.Decompressor, Source As Readable)

```
## Parameters

### `Constructor(MemoryBlock, UInt32, UInt64, ChecksumType)`
### `Constructor(BinaryStream, UInt32, UInt64, ChecksumType)`
|Name|Type|Comment|
|----|----|-------|
|Source|`MemoryBlock`, `BinaryStream`|A zero-length MemoryBlock or BinaryStream to use for output, or a >0 length MemoryBlock or BinaryStream to use for input|
|Preset|Integer|Optional. The compression level for the output. Valid levels are `1`(fast) to `9`(best)|
|MemoryLimit|UInt64|Optional. The memory limit.|
|Checksum|[ChecksumType](https://github.com/charonn0/RB-liblzma/wiki/LZMA.ChecksumType)|Optional. The type of checksum to use.|

### `Constructor(Compressor, Writeable)`
|Name|Type|Comment|
|----|----|-------|
|Engine|[Compressor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Compressor)|A subclass of [LZMAEngine](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine) that implements the `Compressor` interface.|
|Destination|`Writeable`|The stream to which compressed bytes should be written.|

### `Constructor(Decompressor, Readable)`
|Name|Type|Comment|
|----|----|-------|
|Engine|[Decompressor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Decompressor)|A subclass of [LZMAEngine](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine) that implements the `Decompressor` interface.|
|Source|`Readable`|The stream from which compressed bytes should be read.|


## Remarks
Constructs a LZMAStream. If the `Source` as a MemoryBlock has a `Size` of zero, or as a BinaryStream its `Length` is equal to its `Position`, then compressed data will be written to the `Source`; otherwise, the `Source` will be used as input to be decompressed.

## Example
This example creates a LZMAStream from a zero-length MemoryBlock and writes(compresses) as string into it, then it creates a second LZMAStream for reading the compressed string:

```realbasic
  Dim data As New MemoryBlock(0)
  Dim z As New zlib.LZMAStream(data)
  z.Write("Hello, world!")
  z.Close
  z = New zlib.LZMAStream(data)
  MsgBox(z.Read(64))
```
