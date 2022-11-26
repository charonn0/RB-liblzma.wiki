# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[Codecs](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs).[XZEncoder](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs.XZEncoder).Constructor

## Method Signature
```realbasic 
 Sub Constructor(Preset As UInt32, Filters As LZMA.FilterList, Checksum As LZMA.ChecksumType)
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|Preset|`UInt32`|The compression preset level (0-9).|
|Filters|[FilterList](https://github.com/charonn0/RB-liblzma/wiki/LZMA.FilterList)|The list of filters to use.|
|Checksum|[ChecksumType](https://github.com/charonn0/RB-liblzma/wiki/LZMA.ChecksumType)|The type of checksum to use.|

## Remarks
Constructs a XZEncoder. 
