# Specifications
GA is a little endian assembly language based on a 32-bit architecture.

The goals of this sheet is to inform the bytecode details of the language and to act as a reference for the different instructions and registers.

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
- `-cond` is the reserved register storing condition flags.
- `-15` to `-20` are reserved registers that may be used in the future. Software should avoid referencing these registers.
- `-s1` to `-s4` are read and write saved registers. These registers are expected to remain the same before and after a function call.
- `-t1` to `-t7` are read and write temporary registers. These registers may be mutated during a function call.  

## Conditions

Each bit in the `-cond` register acts as a flag. These flag values are
| Flag | Meaning |
|--|--|
| O | The result of the previous calculation resulted in overflow. |
| N | The result of the previous instruction is negative. |
| P | The result of the previous instruction is positive. |
| S | The result of the previous C-Type instruction is successful. |
| F | The result of the previous C-Type instruction is a failure. |

## R-Type Instructions

```
       rd | funct |    rsr |    rsl |    instr | opcode
    00000 | 00000 |  00000 |  00000 |  0000000 | 00000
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
| `lft` | 0010000 | Shifts the `rsl` register left by `funct` digits and stores the result in `rd`. | `O`, `N`, `P` | 
| `lftv` | 0010001 | Shifts the `rsl` register left by the value of `rsr` and stores the result in `rd`. | `O`, `N`, `P` | 
| `rhtl` | 0010100 | Shifts the `rsl` register right logically by `funct` digits and stores the result in `rd`. | `O` |
| `rhtlv` | 0010101 | Shifts the `rsl` register right logically by the value of `rsr` and stores the result in `rd`. | `O` |
| `rhta` | 0010110 | Shifts the `rsl` register right arithmetically by `funct` digits and stores the result in `rd`. | `O`, `N`, `P` |
| `rhtav` | 0010111 | Shifts the `rsl` register right arithmetically by the value of `rsr` and stores the result in `rd`. | `O` |
| `lftr` | 0011000 | Rotates the `rsl` register left by `funct` digits and stores the result in `rd`. | `N`, `P` |
| `lftrv` | 0011001 | Rotates the `rsl` register left by the value of `rsr` and stores the result in `rd`. | `N`, `P` |
| `rhtr` | 0011010 | Rotates the `rsl` register right by `funct` digits and stores the result in `rd`. | `N`, `P` |
| `rhtrv` | 0011011 | Rotates the `rsl` register right by the value of `rsr` and stores the result in `rd`. | `N`, `P` |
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
           imm |     rd |    rsl | instr | opcode
0000 0000 0000 |  00000 |  00000 | 00000 |  00000
```
- `opcode` determines that this instruction is an R-Type. It is always set to 10000. 
- `instr` is used to determine the operation performed.
- `rsl` is a register determining the left operand of the instruction. 
- `rd` determines the destination register that the instruction result is stored in.
- `imm` is used as a 12-bit static number passed into the right 

## C-Type Instructions:


```
           imm |     rd |    rsl | instr | opcode
0000 0000 0000 |  00000 |  00000 | 00000 |  00000
```
- `opcode` determines that this instruction is a C-Type. It is always set to 10001.
- `instr` is used to determine the operation performed.
- `rsl` is a register determining the left operand of the instruction. 
- `rd` determines the destination register that the instruction result is stored in.
- `imm` is used as a 12-bit static number passed into the right 

C-Type instructions are Trap codes that pass control back to the operating system.

| Name | `instr` | Description | Condition flags |
|--|--|--|--|
| print | 00001 | Prints the value in `rsl` as an ascii character. | S |
