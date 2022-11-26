# [LZMA](https://github.com/charonn0/RB-liblzma/wiki/LZMA).IsXZCompressed

## Method Signature
```realbasic 
 Function IsXZCompressed(Extends TargetFile As FolderItem) As Boolean
 Function IsXZCompressed(Extends Target As MemoryBlock) As Boolean
```

## Remarks
Checks the XZ magic number. Returns True if the target is likely a XZ stream