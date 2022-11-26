# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[LZMAStream](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream).Create

## Method Signatures
```realbasic 
 Shared Function Create(OutputStream As Writeable, Preset As UInt32, Checksum As LZMA.ChecksumType = LZMA.ChecksumType.CRC32) As LZMA.LZMAStream
 Shared Function Create(OutputStream As FolderItem, Preset As UInt32, Checksum As LZMA.ChecksumType = LZMA.ChecksumType.CRC32, Overwrite As Boolean = False) As LZMA.LZMAStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OutputStream|`Writeable`, `FolderItem`|Compressed output will be written to this object|
|Preset|UInt32|The compression level for the stream. Valid levels are `1`(fast) to `9`(best)|
|Checksum|[ChecksumType](https://github.com/charonn0/RB-liblzma/wiki/LZMA.ChecksumType)|The type of checksum to use.|
|Overwrite|Boolean|Optional. If `True`, the `OutputStream` FolderItem is overwritten if it exists.|

## Return value
A new instance of LZMAStream, or Nil on error

## Remarks
Creates a new XZ stream for writing. Compressed data will be written to the `OutputStream` object.

## See also
* [LZMAStream](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream).[Write](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Write)
* [LZMAStream](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream).[Open](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Open)