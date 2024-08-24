# Specifications
Grassroots Assembly (GA) is a little endian assembly language based on a 32-bit architecture.

The goals of this sheet is to inform the bytecode details of the language and to act as a reference for the different instructions and registers.

## Example GA file that prints "Hello World!"
```
.data:
    .STRING greeting   "Hello World!"

.main:
    la -f3 greeting
    lui -t1 0x1000
    call -t1
```

# Code Section

The code section, defined by the instructions under `.main:`, specify the details about the instructions to be executed by the program. 

## Registers

We define 32 usable registers.

- `-z0` is a reserved register defined as being entirely zeroes.
- `-ra` is the reserved return address register. 
- `-f1` to `-f2` are reserved registers that should be used when defining function arguments or return values.
- `-f3` to `-f8` are reserved registers that should be used when defining function arguments.
- `-hi` is a reserved register that is written to when a calculation overflow. If the overflow flag `O` is set in `-cond`, then the value of
        `-hi` contains the overflow result.   
- `-pc` is the reserved program counter.
- `-sp` is the reserved stack pointer.
- `-cond` is the reserved register storing condition flags. Only 7 of these bits are in use.
- `-aa` is a register reserved for the assembler.
- `-16` to `-20` are reserved registers that may be used in the future. Software should avoid referencing these registers.
- `-s1` to `-s4` are read and write saved registers. These registers are expected to remain the same before and after a function call.
- `-t1` to `-t7` are read and write temporary registers. These registers may be mutated during a function call.  

## Conditions

Each bit in the `-cond` register acts as a flag. These flag values are
| Flag | Meaning |
|--|--|
| O | The result of the previous calculation resulted in overflow. |
| N | The result of the previous instruction is negative. |
| P | The result of the previous instruction is positive. |
| S | The result of the previous syscall instruction is successful. |
| F | The result of the previous syscall instruction is a failure. |

## R-Type Instructions

```
       rd | funct |    rsr |    rsl |    instr | opcode
    00000 | 00000 |  00000 |  00000 |  0000000 |  00000
```
- `opcode` determines that this instruction is an R-Type. It is always set to 0. 
- `instr` is used to determine the operation performed.
- `rsl` and `rsr` are registers determining the left and right operands of the instruction respectively. 
  Some operations only have a left operand. In these cases, `rsr` is set to `00000`.
- `funct` is a reserved extra section who's use is specific to the instruction. 
- `rd` determines the destination register that the instruction result is stored in.

### Instruction set

| Name | `instr` | Description | Condition flags |
|--|--|--|--|
| `add` | 0000100 | Computes `rsl + rsr` for integers, sign-extending as needed and stores the result in `rd`. | `O`, `N`, `P` |
| `fadd` | 0000101 | Computes `rsl + rsr` for floats, storing the result in `rd`. | `O`, `N`, `P` |
| `sub` | 0001000 | Computes `rsl - rsr` for integers, sign-extending as needed and stores the result in `rd`. | `O`, `N`, `P` |
| `fsub` | 0001001 | Computes `rsl - rsr` for floats, storing the result in `rd`. | `O`, `N`, `P` |
| `mul` | 0001100 | Computes `rsl * rsr` for signed integers and stores the results in `rd` and `-hi`. | `O`, `N`, `P` |
| `umul` | 0001101 | Computes `rsl * rsr` for unsigned integers and stores the results in `rd` and `-hi`. | `O`, `N`, `P` |
| `fmul` | 0001101 | Computes `rsl * rsr` for floats and stores the results in `rd` and `-hi`. | `O`, `N`, `P` |
| `lft` | 0010000 | Define either `rsr` or `funct`. Shifts the `rsl` register left by the value of `rsr` or by `funct` digits and stores the result in `rd`. | `O`, `N`, `P` | 
| `rhtl` | 0010100 | Define either `rsr` or `funct`. Shifts the `rsl` register right logically by the value of `rsr` or by `funct` digits and stores the result in `rd`. | `O` |
| `rhta` | 0010110 | Define either `rsr` or `funct`. Shifts the `rsl` register right arithmetically by the value of `rsr` or by `funct` digits and stores the result in `rd`. | `O`, `N`, `P` |
| `lftr` | 0011000 | Define either `rsr` or `funct`. Rotates the `rsl` register left by the value of `rsr` or by `funct` digits and stores the result in `rd`. | `N`, `P` |
| `rhtr` | 0011010 | Define either `rsr` or `funct`. Rotates the `rsl` register right by the value of `rsr` or by `funct` digits and stores the result in `rd`. | `N`, `P` |
| `and` | 0011100 | Computes `rsl & rsr` and stores the result in `rd`. | |
| `nand` | 0011101 | Computes `~(rsl & rsr)` and stores the result in `rd`. | | 
| `or` | 0100000 | Computes `rsl \| rsr` and stores the result in `rd`. | |
| `nor` | 0100001 | Computes `~(rsl \| rsr)` and stores the result in `rd`. | |
| `xor` | 0100010 | Computes `rsl ^ rsr` and stores the result in `rd`. | |
| `xnor` | 0100011 | Computes `~(rsl ^ rsr)` and stores the result in `rd`. | |
| `not` | 0100100 | Computes `~rsl` and stores the result in `rd`. | |

## I-Type Instructions

```
                imm |     rd |    rsl | fcode | opcode
0000 0000 0000 0000 |  00000 |  00000 |     0 |  00000
```
- `opcode` and `fcode` are used to determine the operation performed.
- `rsl` is a register determining the left operand of the instruction. 
- `rd` determines the destination register that the instruction result is stored in.
- `imm` is used as a 16-bit static number passed into the right operand of the instruction.

### Instruction set

| Name | `opcode` | `fcode` | Description | Condition flags |
|--|--|--|--|--|
| `lui` | 00001 | 0 | Loads `imm` into the upper 16 bits of `rd`. Sets the lower 16 bits to 0. | |\
| `addi` | 00010 | 0 | Computes `rsl + imm` for integers, sign-extending as needed and stores the result in `rd`. | `O`, `N`, `P` |
| `zaddi` | 00010 | 1 | Computes `rsl + imm` for integers, zero-extending as needed and stores the result in `rd`. | `O`, `N`, `P` |
| `faddi` | 00100 | 0 | Computes `rsl + imm` for floats, storing the result in `rd`. | `O`, `N`, `P` |
| `subi` | 00101 | 0 | Computes `rsl - imm` for integers, sign-extending as needed and stores the result in `rd`. | `O`, `N`, `P` |
| `zsubi` | 00101 | 1 | Computes `rsl - imm` for integers, zero-extending as needed and stores the result in `rd`. | `O`, `N`, `P` |
| `fsubi` | 00110 | 0 | Computes `rsl - imm` for floats, storing the result in `rd`. | `O`, `N`, `P` |
| `muli` | 00111 | 0 | Computes `rsl * imm` for signed integers and stores the results in `rd` and `-hi`. | `O`, `N`, `P` |
| `umuli` | 00111 | 1 | Computes `rsl * imm` for unsigned integers and stores the results in `rd` and `-hi`. | `O`, `N`, `P` |
| `andi` | 01000 | 0 | Computes `rsl & SE(imm)` and stores the result in `rd`. | |
| `zandi` | 01000 | 1 | Computes `rsl & ZE(imm)` and stores the result in `rd`. | |
| `ori` | 01001 | 0 | Computes `rsl \| SE(imm)` and stores the result in `rd`. | |
| `zori` | 01001 | 1 | Computes `rsl \| ZE(imm)` and stores the result in `rd`. | |
| `xori` | 01010 | 0 | Computes `rsl ^ SE(imm)` and stores the result in `rd`. | |
| `zxori` | 01010 | 1 | Computes `rsl ^ ZE(imm)` and stores the result in `rd`. | |

## J-Type Instructions:

```
    mask |    rsr |   rsl |    rsj | instr | opcode
00 FSPNO |  00000 | 00000 |  00000 | 00000 |  00000
```
- `opcode` determines that this instruction is an J-Type. It is always set to 10000. 
- `instr` is used to determine the operation performed.
- `rsj` is the register who's address the instruction jumps to.
- `rsl` and `rsr` are registers determining the left and right operands of the instruction respectively. 
  Some operations only have a left operand. In these cases, `rsr` is set to `00000`.
- `mask` is used as a 12-bit static mask used to check condition flags. Each letter corresponds to a byte

For better readability, creating the condition mask for jc instructions can be done using the literal condition letters. For example the instruction
```
jc -t1 PS
```
will jump to the address at `-t1` if `P` or `S` flags are active (the literal mask is `0000 000 01100`).

| Name | `instr` | Description |
|--|--|--|
| `j` | 00001 | Unconditional jump to address stored at `rsj`. |
| `jc` | 00010 | Jump to `rsj` if `-cond & ZE(cond) > 0`. |
| `jeq` | 00011 | Jump to `rsj` if `rsl` and `rsr` are equal. |

## Syscall

```
                  ign |  rsid | opcode
0 0000 0000 0000 0000 | 00000 |  00000
```

- `opcode` determines that this instruction is an syscall. It is always set to 11000. 
- `rsid` uses its stored value to identify the syscall type.
- `ign` are ignored bits.

Syscalls return control back to the operating system. Values from `-f3` to `-f8` may be taken in depending on what the syscall does. Syscalls set the `S` flag on their success, and `F` on their failure.
Syscalls are always called using the `call` instruction.

| rsid | Registers taken | Description |
|--|--|--|
| 0x10000000 | `-f3` | Prints the values in `-f3` to the system |

## Pseudo-Instructions

Instructions that translate directly to other instructions.

- `jt`
Jumps to a defined tag.
```
    ...
tag:   # at address 0xAAAABBBB
    add -t1 -t1 -t2
    ja tag
```
translates to

```
tag:
    add -t1 -t1 -t2
    lui -aa 0xAAAA
    ori -aa -aa 0xBBBB
    jt -aa
```

- `la`
Loads the address of a variable into a register. If the value is a string or array, it loads the address of the first element.
```
.data:
    .BYTE byte 1
    .DOUBLE val 42   # at address 0x1000004

.main:
    la -t1 val
```
translates to
```
.data:
    .DOUBLE val 42

.main:
    lui -aa 0x1000
    ori -t1 -aa 0x0004
```

# Data Section

The data section, defined by the instructions under `.data:`, specify the details global variables and heap allocated space to be reserved before the program begins.

Data storage instructions are represented in two parts:

A 1-byte identifier that represent how to read the data into memory, and data bytes of variable length that will be stored in memory. 
Memory storage begins at the virtual memory address 0x10, or 16 bytes into the reserved memory. 

These come of the types:

| Name | Code | Description |
|--|--|--|
| `.CHAR` | 0x01 | Read the next byte into memory. |
| `.WORD` | 0x02 | Read the next 4 bytes into memory. |
| `.DOUBLE` | 0x05 | Read the next 8 bytes into memory. |
| `.STRING` | 0x03 | Represented as a char array, this reads bytes into memory until it reaches a NULL (0x00) byte. |
| `.BYTES` | 0x04 Reserves the given number of bytes in memory. This does not initialize any of these bytes. |

As an example, the bytecode (represented in hex)
```
 02 00 00 01 1A 03 48 65 6C 6C 6F 20 57 6F 72 6C 64 21 00 
```
Is represented as 
```
.WORD var1 282
.STRING var2 "Hello World!"
```

