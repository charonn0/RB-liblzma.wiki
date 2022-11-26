# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).[LZMAStream](https://github.com/charonn0/RB-liblzma/wiki/LZMA.LZMAStream).Flush

## Method Signature
```realbasic 
 Private Sub Flush() Implements Writeable.Flush
 Sub Flush(Flushing As LZMA.EncodeAction)
```

## Remarks
Flushes the compression stream according to the `Flushing` parameter. If called on the `Writeable` interface then `EncodeAction.SyncFlush` is used as the `Flushing` parameter.

The `Flushing` parameter may be `EncodeAction.SyncFlush`, `EncodeAction.FullFlush`, `EncodeAction.FullBarrier`, or `EncodeAction.Finish`.