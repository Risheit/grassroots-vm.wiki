| Name | `opcode` | Description | Notes |
|--|--|--|--|
| `addi rx2 rx1 imm` | 0x02 | `rx2 = rx1 + SE(imm)` | signed |
| `subi rx2 rx1 imm` | 0x03 | `rx2 = rx1 - SE(imm)` | signed |
| `adui rx2 rx1 imm` | 0x04 | `rx2 = rx1 + ZE(imm)` | unsigned |
| `sbui rx2 rx1 imm` | 0x05 | `rx2 = rx1 - ZE(imm)` | unsigned |
| `blti rx2 rx1 imm` | 0x06 | `rx2 = rx1 <<(imm)` | `imm` is read unsigned |
| `abri rx2 rx1 imm` | 0x07 | `SE(rx2) = rx1 >>(imm)` | `imm` is read unsigned |
| `zbri rx2 rx1 imm` | 0x08 | `ZE(rx2) = rx1 >>(imm)` | `imm` is read unsigned |
| `andi rx2 rx1 imm` | 0x09 | `rx2 = rx1 & ZE(imm)` | |
| `ori rx2 rx1 imm`  | 0x0A | `rx2 = rx1 \| ZE(imm)` | |
| `xori rx2 rx1 imm` | 0x0B | `rx2 = rx1 ^ ZE(imm)` | |
| `lw rx2 rx1` | 0x0C | read word from memory pointed to by `rx1` into `rx2` | |
| `lh rx2 rx1` | 0x0D | read half-word from memory pointed to by `rx1` into lower 16 bits of `rx2` | Sets upper 16 bits of `rx2` to 0 |
| `lb rx2 rx1` | 0x0E | read byte from memory pointed to by `rx1` into lower 8 bits of `rx2` | Sets upper 24 bits of `rx2` to 0 |
| `sw rx2 rx1` | 0x0F | store the value of `rx1` into word of memory pointed to by `rx2` | |
| `sh rx2 rx1` | 0x10 | store the lower 16 bits value of `rx1` into half-word of memory pointed to by `rx2` | |
| `sb rx2 rx1` | 0x11 | store the lower 8 bits value of `rx1` into byte of memory pointed to by `rx2` | |
| `adfi rx2 rx1 imm` | 0x12 | `rx2 = rx1 + ZE(imm)` | floating point |
| `sbfi rx2 rx1 imm` | 0x13 | `rx2 = rx1 - ZE(imm)` | floating point |