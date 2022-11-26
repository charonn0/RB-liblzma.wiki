# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[FilterList](https://github.com/charonn0/RB-liblzma/wiki/FilterList).Insert

## Method Signature
```realbasic
 Sub Insert(Index As Integer, FilterID As UInt64, Options As LZMA.LZMAOptions)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index to insert at.|
|FilterID|UInt64|The filter ID number.|
|Options|[LZMAOptions](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAOptions)|The options for the filter.|

## Remarks

Inserts the `FilterID` and `Options` into the list at the specified `Index`. Existing filters are shifted down. If `Index` is outside the current list, or if insertion would increase the number of filters beyond four, then an exception will be raised.
