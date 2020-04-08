# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[LZMAStream](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream).Create

## Method Signatures
```vbnet 
 Shared Function Create(OutputStream As Writeable, Preset As UInt32, Checksum As LZMA.ChecksumType = LZMA.ChecksumType.CRC32) As LZMA.LZMAStream
 Shared Function Create(OutputStream As FolderItem, Preset As UInt32, Checksum As LZMA.ChecksumType = LZMA.ChecksumType.CRC32, Overwrite As Boolean = False) As LZMA.LZMAStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OutputStream|`Writeable`, `FolderItem`|Compressed output will be written to this object|
|CompressionLevel|Integer|Optional. The compression level for the stream. Valid levels are `1`(fast) to `9`(best)|
|Overwrite|Boolean|Optional. If `True`, the `OutputStream` FolderItem is overwritten if it exists.|
|[CompressionStrategy](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Deflater.Strategy)|Integer|Optional. The compression strategy for the stream.|
|Encoding|Integer|Optional. The type of compression.|
|MemoryLevel|Integer|Optional. The memory level.|

## Return value
A new instance of LZMAStream, or Nil on error

## Remarks
Creates a new deflate stream for writing. Compressed data will be written to the `OutputStream` object.