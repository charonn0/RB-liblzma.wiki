# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[LZMAOptions](https://github.com/charonn0/RB-liblzma/wiki/LZMAOptions).Constructor

## Method Signatures
```realbasic
 Sub Constructor(Preset As UInt32)
 Sub Constructor(FromData As MemoryBlock)
```

## Parameters
### `Constructor(UInt32)`
|Name|Type|Comment|
|----|----|-------|
|Preset|UInt32|The preset level (0-9).|

### `Constructor(MemoryBlock)`
|Name|Type|Comment|
|----|----|-------|
|FromDate|MemoryBlock|A block of LZMA options.|

## Remarks

Constructs a new LZMAOptions object from the specified block of option data, or a generic options object for a given compression preset.

