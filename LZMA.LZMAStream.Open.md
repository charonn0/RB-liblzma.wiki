# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[LZMAStream](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream).Open

## Method Signatures
```realbasic 
 Shared Function Open(InputStream As Readable, Codec As LZMA.Codec = LZMA.Codec.Detect) As LZMA.LZMAStream
 Shared Function Open(InputStream As FolderItem, Codec As LZMA.Codec = LZMA.Codec.Detect) As LZMA.LZMAStream
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|InputStream|Readable, FolderItem|The existing deflate stream to open|
|Codec|[Codec](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codec)|Optional. The type of compression.|

## Return value
A new instance of LZMAStream, or Nil on error

## Remarks
Opens an existing compressed file or readable stream for decompression.

## See also
* [LZMAStream](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream).[Read](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Read)
* [LZMAStream](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream).[Create](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Create)
