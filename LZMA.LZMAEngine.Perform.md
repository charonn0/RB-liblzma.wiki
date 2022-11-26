# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[LZMAEngine](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine).Perform

## Method Signature
```realbasic
 Function Perform(ReadFrom As Readable, WriteTo As Writeable, Action As LZMA.EncodeAction, ReadCount As Int64) As Boolean Implements Compressor.Perform, Decompressor.Perform
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|ReadFrom|Readable|The stream from which to read data.|
|WriteTo|Writeable|The stream to which data will be written.|
|Action|[EncodeAction](https://github.com/charonn0/RB-liblzma/wiki/LZMA.EncodeAction)|The action to perform.|
|ReadCount|Int64|The number of  bytes to read. Specify `-1` to read until `ReadFrom.EOF`.|

## Return value
Returns `True` if the operation succeeded.

## Remarks

Performs compression or decompression depending on the subclass it's called on.

## See also

* [Compressor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Compressor) interface
* [Decompressor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Decompressor) interface