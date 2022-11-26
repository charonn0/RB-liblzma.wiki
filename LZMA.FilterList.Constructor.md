# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[FilterList](https://github.com/charonn0/RB-liblzma/wiki/FilterList).Constructor

## Method Signature
```realbasic
 Sub Constructor(Preset As UInt32 = 0, FilterID As UInt64 = LZMA.LZMA_FILTER_LZMA2)
 Sub Constructor(CopyFrom As LZMA.FilterList)
```

## Parameters
### `Constructor(UInt32, UInt64)`
|Name|Type|Comment|
|----|----|-------|
|Preset|UInt32|Optional. If specified, the compression preset level (0-9).|
|FilterID|UInt64|Optional. If specified, the compression filter ID number (ignored if `Preset=0`).|

### `Constructor(FilterList)`
|Name|Type|Comment|
|----|----|-------|
|CopyFrom|`FilterList`|An instance of `FilterList` to duplicate.|

## Remarks
Constructs or duplicates a basic filter list. If `Preset` is specified then the list is prepopulated for LZMA1 or LZMA2, as indicated by the `FilterID` parameter.