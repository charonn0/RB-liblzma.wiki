# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).GetDecompressor

## Method Signature
```realbasic 
 Protected Function GetDecompressor(Codec As LZMA.Codec, MemoryLimit As UInt64, Flags As UInt32) As LZMA.Decompressor
```

## Remarks
Returns an instance of a subclass of [LZMAEngine](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine) which implements the [Decompressor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Decompressor) interface. The returned object may be passed to [LZMAStream.Constructor(Decompressor, Readable)](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Constructor) or may be used directly. The `Codec` parameter specifies what sort of container format was used. `Codec.Detect` can detect XZ and LZMA2, but not LZMA1. 

The `MemoryLimit` parameter determines how much memory the Decompressor may use. A `MemoryLimit` of zero means no limit. 

The `Flags` parameter may be zero or more of the following flags (constants located in the `LZMA` module):

* `LZMA_TELL_NO_CHECK`
* `LZMA_TELL_UNSUPPORTED_CHECK`
* `LZMA_TELL_ANY_CHECK`
* `LZMA_IGNORE_CHECK`
* `LZMA_CONCATENATED`