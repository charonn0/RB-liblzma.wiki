# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).CompressBound

## Method Signature
```vbnet 
 Protected Function CRC32(Data As MemoryBlock, LastCRC As UInt32 = 0, DataSize As UInt32 = 0) As UInt32
```

## Remarks
Calculate the CRC32 checksum for the Data. Pass back the returned value to continue processing. 

```vbnet
  Dim crc As UInt32
  Do
    crc = CRC32(NextData, crc)
  Loop
```

If `Data.Size` is not known (`-1`) then specify the size as `DataSize`.