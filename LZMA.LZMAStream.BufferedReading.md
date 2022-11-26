# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[LZMAStream](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream).BufferedReading

## Property declaration
```realbasic 
 Dim BufferedReading As Boolean
 ```

## Remarks
When `False`, [LZMAStream.Read(Count)](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Read) will read `Count` **compressed** bytes and return zero or more (possibly _a lot_ more) **decompressed** bytes. The decompressor will emit zero bytes if no output can be generated without further input; users should continue reading until [`EOF=True`](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.EOF) even if zero bytes are returned.

When `True` (default), `LZMAStream.Read(Count)` will return either exactly `Count` **decompressed** bytes, buffering any leftovers in memory until the next call to `LZMAStream.Read(Count)`; or, fewer than `Count` bytes if there is not enough bytes left to read from the stream.

## See also
* [LZMAStream.Lookahead](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream.Lookahead)