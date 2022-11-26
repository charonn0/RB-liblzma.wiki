# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).IsChecksumTypeAvailable

## Method Signature
```realbasic 
 Protected Function IsChecksumTypeAvailable(Type As LZMA.ChecksumType) As Boolean
```

## Remarks
Returns `True` if the installed version of liblzma supports the specified [ChecksumType](https://github.com/charonn0/RB-liblzma/wiki/LZMA.ChecksumType). Decoding of streams with an unsupported checksum type is still possible by specifying the `LZMA_IGNORE_CHECK` flag when creating the decoder.