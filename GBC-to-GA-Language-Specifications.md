# Specifications
Grassroots Assembly (GA) is a big endian assembly language based on a 32-bit architecture.

The goals of this sheet is to inform the bytecode details of the language and to act as a reference for the different instructions and registers.

## Example

> [!WARNING]
> This example is out-of-date. While it functions for illustrative purposes, the GBC displayed is inaccurate.

The following GA file prints "Hello World!" To standard out.
```
+greeting "Hello World!\n"        ; Define a null-terminated string 

.main
    la 'srg $greeting        ; Load the starting address of the string into 'srg
    sys PRINT                ; Print syscall that prints the null-terminated string at 'srg
    zero 'srg                ; Set 'srg to 0.
    sys EXIT                 ; Syscall to end the program and return the code in 'srg
```
This maps into the GBC: (We're displaying extra memory address numbers, line breaks and adding additional comments in [..] for readability. These values won't be in the raw file. Note that the GA commands might not translate exactly into this bytecode, depending on optimizations.)

```
...Previous File Metadata...                       [See the GBC File Specifications doc for more info]
0x0100: 01001000 01100101 01101100 01101100        [0x0100 to 0x0111 stores the "Hello World!\n" string]
0x0104: 01101111 00100000 01010111 01101111
0x0108: 01110010 01101100 01100100 00100001
0x010C: 00001010 00000000 00000000 00000000        [The string is kept word-aligned]

.....                                              [Skipping to code section]

0x1000: 00111100 00110011 00000000 00000000        [load upper 16 bits of 0x0100 (0x0000) into 'srg, first part of la instruction]
0x1004: 00101010 01110011 00000001 00000000        [OR the lower 16 bits of 0x100 (0x0100) into 'srg, second part of la instruction]
0x1008: 00111101 00000000 00000000 00000001        [sys PRINT. Print will read starting from 0x0100 until it hits a 0x0000 character]
0x100C: 11111100 11110011 00000000 00000000        [zero 'srg]
0x1010: 11111101 00000000 00000000 00000000        [sys EXIT. The virtual machine will stop reading here]
...Further File Metadata...
```


# Data Section and Related

## Terminology

- Links are breakpoints prefixed with a period on creation (`.link`), and referenced with a hash (`#link`). These are resolved by the assembler into the memory address of the following instructions.
- Variables are prefixed with `+` on creation (`+var`) and loaded before the main section, and referenced with a $ (`$var`). These are resolved by the assembler into the memory address marking the start of that variable.
- Macros are prefixed with a `!` on creation (`!DEFINE`). These are resolved by the assembler into their definitions.

Links, variables, and macros must begin with an alphabetic character, and can only contain alpha-numeric characters and `_`. 

## Numerical types

The following numeric literal types exist, repesented using prefixes:
- The `0d` prefix or no prefix (`0d10`, `10`) represents an decimal integer type
- The `0x` prefix represents a hex type
- The `0b` prefix represents a binary type
- The `0f` prefix represents a floating point type

Anywhere where a numeric literal or immediate is accepted, any literal type can be used.

## Variables 

Define a variable through `+varname`. The next value after a space is the value of that block of memory. Variable definitions must occur before the start of the code section.

The possible data values are:
- `+var "string"` defines a null-terminated string with the initial value given.
- `+var w19`,  defines a 32 bit word. In this case with either the decimal 19.
- `+var h19`, `+var h0xAA`, `+var h0b110` define a 16 bit half-word.
- `+var t19`, `+var t0xAA`, `+var t0b110` define a byte.
- `+var a24`  allocates 24 bytes of empty space (initialized to 0).

## Links

Links mark sections of code, and can be jumped to using `j`, `jc`, or `jcx`. 
```
.main
    zero 'a            ; Whether a register is initialized as 0 implementation-defined by the VM. For explicitness we're doing it here.
    load 'b 0xFFFE
.repeat
    add 'a 'a 1        ; Increment 'a by 1
    gt 'a 'b
    jc #repeat          ; Jump to [repeat] until 'a > 0xFFFE
.end
    zero 'srg
    sys EXIT           ; Exit with code 0
```
The only reserved link name is `main`, which marks the beginning of the code section.

## Comments

Comments are marked by a `;`. All content after a `;` on a line is ignored by the parser.

## Macros

Macros are inlined (replaced with their definitions) by the assembler. Macros can be defined anywhere, but cannot be redefined, and references to a macro must come after its definition in a file.


Some macros are system defined to a specific value, see [[GA Instructions ‐ Assembler Macros]] for a list.

```
!PI 0f3.14

.main
    load 'a PI        ; Inlined into [load 'a 0f3.14]
    ...
```

# Code Section

The code section, defined by the instructions under `.main`, specify the details about the instructions to be executed by the program. 

## Registers

Registers are defined with 5 bit addresses, giving us 32 total possible registers.

- `'ax` (0x01) to `'hx` (0x08), the named registers. These are caller saved free-use registers.
- `'sax` (0x09) to `'sdx` (0x0C), the saved registers. These are callee saved free-use registers.
- `'ret` (0x0D) is the return argument register. Functions should save return values here.
- `'up` (0x0E) is the overflow register. Any calculation overflow is stored here.
- `'0` (0x0F) is the null register. This register is always read as 0, and any writes to it are thrown away.
When being read by an instruction, any non-zero value inside is considered 'true'.
- `'if` (0x10) is the cond register. This register is set to all ones if a conditional instruction returns true, and set to all 0s otherwise. When being read by an instruction, any non-zero value inside is considered 'true'.
- `'tg` (0x11) is the target register. This is the register that contains the address that a jump command will jump to.
- `'sp` (0x12) is the stack pointer register. 
- `'srg` (0x13) the system argument register. If a syscall takes in an argument, it is taken from here. If a syscall returns an argument it is stored here.
- `'asm` (0x14) is reserved for the assembler for internal use.
- `'pc` (0x15) is the program counter register.
- Further register definitions are reserved.


## Instruction Set

### Code 3 Instructions
```
 32    27    22    17    14     6       0
| rx3 | rx2 | rx1 | 000 | func | opcode |
```

All code 3 instructions have an opcode of 0x00.
See [[GA Instructions ‐ Code 3]] for a list.

### Code 2 Instructions

```
 32                16    11    6       0
| immediate (imm) | rx2 | rx1 | opcode |
```

See [[GA Instructions ‐ Code 2]] for a list.

### Code 1 instructions

```
 32                16    11     6       0
| immediate (imm) | rx1 | func | opcode |
```

All code 1 instructions have an opcode of `0x3F`.
See [[GA Instructions ‐ Code 1]] for a list.

### Pseudo-Instructions

Pseudo instructions exist for developer ease-of-use, and are resolved by the assembler into their constituent instructions.
See [[GA Instructions ‐ Pseudo‐Instructions]] for a list.