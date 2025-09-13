> [!note]
> All code 1 instructions have an opcode of 0x3F.

| Name | `func` | Description | Notes |
|--|--|--|--|
| `ldu rx1 imm` | 0x01 | set upper 16 bits of value to `imm`. Set lower 16 bits to 0. | |
| `jr`  | 0x02 | jump to `'tg` | |
| `jrc` | 0x03 | jump to `'tg` if `'if` | |
| `jrcx rx1` | 0x04 | jump to `'tg` if `rx1` | |
| `push rx1` | 0x05 | store the value of `rx1` into memory pointed to by `'sp`, then increment it by a word. | |
| `pop rx1` | 0x06 | decrement `'sp` by a word, then read the word pointed to by `'sp` into `rx1` | |
| `zero rx1` | 0x07 | set value of `rx1` to 0 | |
| `sys imm` | 0x08 | Run a syscall with code imm | |