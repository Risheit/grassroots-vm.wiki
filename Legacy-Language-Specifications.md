# Legacy GA Specifications
<details>
    <summary>GA 1.0.0 Language Specification</summary>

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

See the end of this page for a list of system-defined macros.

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
- `'if` (0x10) is the cond register. This register is set to all ones if a conditional instruction returns true, and set to all 0s otherwise. When being read by an instruction, any non-zero value inside is considered 'true'.
- `'tg` (0x11) is the target register. This is the register that contains the address that a jump command will jump to.
- `'sp` (0x12) is the stack pointer register. 
- `'srg` (0x13) the system argument register. If a syscall takes in an argument, it is taken from here. If a syscall returns an argument it is stored here.
- `'asm` (0x14) is reserved for the assembler for internal use.
- `'pc` (0x15) is the program counter register.
- Further register definitions are reserved.


## Instruction Set
### Code 1 instructions

```
 32                16    11     6       0
| immediate (imm) | rx1 | func | opcode |
```

> [!important]
> All code 1 instructions have an opcode of `0x3F`.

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

### Code 2 Instructions

```
 32                16    11    6       0
| immediate (imm) | rx2 | rx1 | opcode |
```

| Name | `opcode` | Description | Notes |
|--|--|--|--|
| `addi rx2 rx1 imm` | 0x02 | `rx2 = rx1 + SE(imm)` | |
| `subi rx2 rx1 imm` | 0x03 | `rx2 = rx1 - SE(imm)` | |
| `bli rx2 rx1 imm` | 0x06 | `rx2 = rx1 <<(imm)` | `imm` is read unsigned |
| `bri rx2 rx1 imm` | 0x07 | `SE(rx2) = rx1 >>(imm)` | `imm` is read unsigned |
| `briu rx2 rx1 imm` | 0x08 | `ZE(rx2) = rx1 >>(imm)` | `imm` is read unsigned |
| `andi rx2 rx1 imm` | 0x09 | `rx2 = rx1 & ZE(imm)` | |
| `ori rx2 rx1 imm`  | 0x0A | `rx2 = rx1 \| ZE(imm)` | |
| `xori rx2 rx1 imm` | 0x0B | `rx2 = rx1 ^ ZE(imm)` | |
| `lw rx2 rx1` | 0x0C | read word from memory pointed to by `rx1` into `rx2` | |
| `lh rx2 rx1` | 0x0D | read half-word from memory pointed to by `rx1` into lower 16 bits of `rx2` | Sets upper 16 bits of `rx2` to 0 |
| `lb rx2 rx1` | 0x0E | read byte from memory pointed to by `rx1` into lower 8 bits of `rx2` | Sets upper 24 bits of `rx2` to 0 |
| `sw rx2 rx1` | 0x0F | store the value of `rx1` into word of memory pointed to by `rx2` | |
| `sh rx2 rx1` | 0x10 | store the lower 16 bits value of `rx1` into half-word of memory pointed to by `rx2` | |
| `sb rx2 rx1` | 0x11 | store the lower 8 bits value of `rx1` into byte of memory pointed to by `rx2` | |

### Code 3 Instructions
```
 32    27    22    17    14     6       0
| rx3 | rx2 | rx1 | 000 | func | opcode |
```

> [!important]
> All code 3 instructions have an opcode of 0x00.

- `SE(..)` is short form for a result that is sign extended into its register.
- `ZE(..)` is short form for a result that is zero-extended into its register.

| Name | `func` | Description | Notes |
|--|--|--|--|
| `add rx3 rx1 rx2` | 0x01 | `rx3 = rx1 + rx2` | |
| `sub rx3 rx1 rx2` | 0x02 | `rx3 = rx1 - rx2` | |
| `mul rx3 rx1 rx2` | 0x03 | `up:rx3 = rx1 * rx2` | signed |
| `mulu rx3 rx1 rx2` | 0x04 | `up:rx3 = rx1 * rx2` | unsigned |
| `div rx3 rx1 rx2` | 0x05 | `rx3 = rx1 / rx2` | |
| `blx rx3 rx1 rx2` | 0x09 | `rx3 = rx1 <<(rx2)` | `rx2` is read unsigned |
| `brx rx3 rx1 rx2` | 0x0A | `SE(rx3) = rx1 >>(rx2)` | `rx2` is read unsigned |
| `brxu rx3 rx1 rx2` | 0x0B | `ZE(rx3) = rx1 >>(rx2)` | `rx2` is read unsigned |
| `and rx3 rx1 rx2` | 0x0C | `rx3 = rx1 & rx2` | |
| `or rx3 rx1 rx2`  | 0x0D | `rx3 = rx1 \| rx2` | |
| `xor rx3 rx1 rx2` | 0x0E | `rx3 = rx1 ^ rx2` | |
| `eq rx1 rx2` | 0x0F | `'if = rx1 == rx2` | |
| `gt rx1 rx2` | 0x10 | `'if = rx1 > rx2` | |
| `lt rx1 rx2` | 0x11 | `'if = rx1 < rx2` | |
| `eqx rx3 rx1 rx2` | 0x12 | `rx3 = rx1 == rx2` | |
| `gtx rx3 rx1 rx2` | 0x13 | `rx3 = rx1 > rx2` | |
| `ltx rx3 rx1 rx2` | 0x14 | `rx3 = rx1 < rx2` | |
| `addf rx3 rx1 rx2` | 0x15 | `rx3 = rx1 + rx2` | floating point |
| `subf rx3 rx1 rx2` | 0x16 | `rx3 = rx1 - rx2` | floating point |
| `mulf rx3 rx1 rx2` | 0x17 | `up:rx3 = rx1 * rx2` | floating point signed |
| `mulfu rx3 rx1 rx2` | 0x18 | `up:rx3 = rx1 * rx2` | floating point unsigned |
| `divf rx3 rx1 rx2` | 0x19 | `rx3 = rx1 / rx2` | floating point |

### Pseudo-Instructions

Pseudo instructions exist for developer ease-of-use, and are resolved by the assembler into their constituent instructions.

- `MEM(var)` is short form for the memory address of a variable name. This is deduced to an immediate by the assembler.
- `XX:..` is short form for the first `XX` bits of a word.
- `..:XX` is short form for the last `XX` bits of a word.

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

### System-defined Macros
| Macro | Definition | Notes |
|--|--|--|
| EXIT | 0x00 | Used for syscalls |
| PRINT | 0x01 | Used for syscalls |
</details>

# Legacy GBC Specifications
<details>
    <summary>GBC 1.0.0 Language Specification</summary>

## Specifications

The purpose of this document is to detail the schematics of a GBC file.

```
GBC Object {
  u32 guard;
  u32 magic;
  u8 major;
  u8 minor;
  u8 patch;
  u8 __unused;
  u32 instr_start;
  u8 data[];
  instr_info instr[];
}
```


### Guard (`guard`)

The first 4 bytes of a GBC file must be:
```
0a 0d 0d 0a
\n \r \r \n
```

See [PNG File Signature Rationale](http://www.libpng.org/pub/png/spec/1.2/PNG-Rationale.html#R.PNG-file-signature) for inspiration and more details about this type of file signature.

### File Identifier (`magic`)

Bytes tagging this file as GBC. Along with the `guard`, this is used to to identify the binary file as a GBC file. These must be:
```
47 42 43 4F
 G  B  C  O
```

### Versioning (`major`, `minor`, `patch`)
These three provide the semantic versioning number of the current binary file. This version corresponds to a GA version they can be compiled from.
For the GVM, all semantic versioning rules apply.

### Instruction Start Address (`instr_start`)

Identifies the virtual memory offset (relative to the beginning of the file at virtual address 0) at which the code section begins.

### Data Section (`data`)

Contains static memory data in bytes. See [[GA 1.0.0 Language Specifications]] for more information on data fields.

### Code Section (`instr`)

Contains series of 32-bit instructions. See [[GA 1.0.0 Language Specifications]] for more information on instruction types.
</details>