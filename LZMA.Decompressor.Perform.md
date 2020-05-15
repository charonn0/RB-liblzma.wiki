# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[Decompressor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Decompressor).Perform

## Method Signature
```vbnet
 Function Perform(ReadFrom As Readable, WriteTo As Writeable, Action As LZMA.EncodeAction, ReadCount As Int64) As Boolean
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

* [LZMAEngine.Perform](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine.Perform)