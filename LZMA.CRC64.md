# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).CRC64

## Method Signature
```realbasic 
 Protected Function CRC64(Data As MemoryBlock, LastCRC As UInt64 = 0, DataSize As UInt32 = 0) As UInt64
```

## Remarks
Calculate the CRC64 checksum for the Data. Pass back the returned value to continue processing. 

```realbasic
  Dim crc As UInt64
  Do
    crc = CRC64(NextData, crc)
  Loop
```

If `Data.Size` is not known (`-1`) then specify the size as `DataSize`.