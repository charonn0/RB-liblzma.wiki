# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).LZMAEngine

## Class declaration
```vbnet
 Protected Class LZMAEngine
```

## Remarks

This is an abstract class representing the common ancestor for all the encoder and decoder classes. It supplies the concrete methods for the [Compressor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Compressor) and [Decompressor](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Decompressor) interfaces implemented by its subclasses, but does not implement either interface itself. 

##  Methods

* [AvailIn](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine.AvailIn)
* [AvailOut](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine.AvailOut)
* [LastError](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine.LastError)
* [Perform](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine.Perform)
* [TotalIn](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine.TotalIn)
* [TotalOut](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine.TotalOut)

## Properties
* [IsOpen As Boolean](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine.IsOpen)
* [MemoryLimit As UInt64](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine.MemoryLimit)
* [MemoryUse As UInt64](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAEngine.MemoryUse)

## Subclasses
* [BasicDecoder](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs.BasicDecoder)
* [BasicEncoder](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs.BasicEncoder)
* [LZMADecoder](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs.LZMADecoder)
* [LZMAEncoder](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs.LZMAEncoder)
* [RawDecoder](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs.RawDecoder)
* [RawEncoder](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs.RawEncoder)
* [XZDecoder](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs.XZDecoder)
* [XZEncoder](https://github.com/charonn0/RB-liblzma/wiki/LZMA.Codecs.XZEncoder)