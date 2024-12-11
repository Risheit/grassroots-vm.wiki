- `MEM(var)` is short form for the memory address of a variable name. This is deduced to an immediate by the assembler.
- `XX:..` is short form for the first `XX` bits of a word.
- `..:XX` is short form for the last `XX` bits of a word.

The following is a list of GA pseudo instructions and their definitions:

`la 'a $var`
```
ldu 'a 16:MEM(var)
ori 'a 'a MEM(var):16
```

`load 'a imm_32`
```
ldu 'a 16:imm_32
ori 'a 'a imm_32:16
```

`lwv 'a $var`, `lhv 'a $var`, `lbv 'a $var`
```
ldu 'asm 16:MEM(var)
ori 'asm 'asm MEM(var):16
[lw | lh | lb] 'a 'asm
```

`swv 'a $var`, `shv 'a $var`, `sbv 'a $var`
```
ldu 'asm 16:MEM(var)
ori 'asm 'a MEM(var):16
[sw | sh | sb] 'asm 'a
```

`j #link`, `jc #link`, `jcx 'a #link`
```
ldu 'tg 16:MEM(link)
ori 'tg 'tg MEM(link):16
[jr | jrc | jrcx 'a ]
```