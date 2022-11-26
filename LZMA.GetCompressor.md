# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).GetCompressor

## Method Signature
```realbasic 
 Protected Function GetCompressor(Codec As LZMA.Codec, Preset As UInt32, Checksum As LZMA.ChecksumType) As LZMA.Compressor
```

## Remarks
Returns an instance of a subclass of [LZMAEngine](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine) which implements the [Compressor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Compressor) interface. The returned object may be passed to [LZMAStream.Constructor(Compressor, Writeable)](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Constructor) or may be used directly.

The `Codec` parameter specifies what sort of container format should be used. `Codec.Detect` is equivalent to `Codec.XZ`.

The `Preset` parameter may be between `0` and `9` (LZMA2, XZ) or `1` and `9` (LZMA1). A `Preset` value greater than `9` is interpreted as level `9` with the `LZMA_PRESET_EXTREME` flag; values greater than `9` are not supported for LZMA1. Additionally, LZMA1 supports only [ChecksumType.CRC32](https://github.com/charonn0/RB-liblzma/wiki/LZMA.ChecksumType).
