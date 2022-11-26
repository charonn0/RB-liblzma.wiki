# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[Codecs](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs).[LZMAEncoder](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs.LZMAEncoder).Constructor

## Method Signature
```realbasic 
 Sub Constructor(Preset As UInt32, Options As LZMA.LZMAOptions = Nil)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Preset|`UInt32`|The compression level to use (0-9).|
|Options|[LZMAOptions](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAOptions)|Optional. An `LZMAOptions` object.|


## Remarks
Constructs an encoder for the original LZMA1 algorithm.