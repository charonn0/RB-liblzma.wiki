# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[Codecs](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs).[XZDecoder](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs.XZDecoder).Constructor

## Method Signature
```realbasic 
 Sub Constructor(MemoryLimit As UInt64, Flags As UInt32)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|MemoryLimit|`UInt64`|The maximum memory use limit. Specify zero to disable the limit.|
|Flags|`UInt32`|Optional decoder flags. (See remarks)|


## Remarks
Constructs a decoder that decodes the XZ format.

`Flags` may be zero or more of the following module constants OR'd together:
* `LZMA_TELL_NO_CHECK`
* `LZMA_TELL_UNSUPPORTED_CHECK`
* `LZMA_TELL_ANY_CHECK`
* `LZMA_IGNORE_CHECK`
* `LZMA_CONCATENATED`
