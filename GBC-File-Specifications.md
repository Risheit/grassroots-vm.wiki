> [!IMPORTANT]
> This reflects GBC 1.1.0 Language specification. 
> For previous versions, see [[Legacy Language Specifications]].

# Specifications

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


## Guard (`guard`)

The first 4 bytes of a GBC file must be:
```
0a 0d 0d 0a
\n \r \r \n
```

See [PNG File Signature Rationale](http://www.libpng.org/pub/png/spec/1.2/PNG-Rationale.html#R.PNG-file-signature) for inspiration and more details about this type of file signature.

## File Identifier (`magic`)

Bytes tagging this file as GBC. Along with the `guard`, this is used to to identify the binary file as a GBC file. These must be:
```
47 42 43 4F
 G  B  C  O
```

## Versioning (`major`, `minor`, `patch`)
These three provide the semantic versioning number of the current binary file. This version corresponds to a GA version they can be compiled from.
For the GVM, all semantic versioning rules apply.

## Instruction Start Address (`instr_start`)

Identifies the virtual memory offset (relative to the beginning of the file at virtual address 0) at which the code section begins.

## Data Section (`data`)

Contains static memory data in bytes. See [[GA 1.0.0 Language Specifications]] for more information on data fields in GA.

## Code Section (`instr`)

Contains series of 32-bit instructions. See [[GA 1.0.0 Language Specifications]] for more information on instruction types in GA.

### Bytecode reference for instructions
#### Code 1

```
 32                16    11     6       0
| immediate (imm) | rx | func | opcode |
```

> [!important]
> All code 1 instructions have an opcode of `0x3F`.

| Name | `func` |
|--|--|
| `ldu rx imm` | 0x01 |
| `jr`  | 0x02 |
| `jrc` | 0x03 |
| `jrcx rx` | 0x04 |
| `push rx` | 0x05 |
| `pop rx` | 0x06 |
| `zero rx` | 0x07 |
| `sys imm` | 0x08 |

#### Code 2

```
 32                16    11    6       0
| immediate (imm) | rx1 | rx2 | opcode |
```

| Name | `opcode` |
|--|--|
| `addi rx2 rx1 imm` | 0x02 |
| `subi rx2 rx1 imm` | 0x03 |
| `bli rx2 rx1 imm` | 0x06 |
| `bri rx2 rx1 imm` | 0x07 |
| `briu rx2 rx1 imm` | 0x08 |
| `andi rx2 rx1 imm` | 0x09 |
| `ori rx2 rx1 imm`  | 0x0A |
| `xori rx2 rx1 imm` | 0x0B |
| `lw rx2 rx1` | 0x0C |
| `lh rx2 rx1` | 0x0D |
| `lb rx2 rx1` | 0x0E |
| `sw rx2 rx1` | 0x0F |
| `sh rx2 rx1` | 0x10 |
| `sb rx2 rx1` | 0x11 |
| `eq rx3 rx1` | 0x12 |
| `gt rx3 rx1` | 0x13 |
| `lt rx3 rx1` | 0x14 |


#### Code 3

```
 32    27    22    17    14     6       0
| rx2 | rx1 | rx3 | 000 | func | opcode |
```

> [!important]
> All code 3 instructions have an opcode of 0x00.

| Name | `func` |
|--|--|
| `add rx3 rx1 rx2` | 0x01 |
| `sub rx3 rx1 rx2` | 0x02 |
| `mul rx3 rx1 rx2` | 0x03 |
| `mulu rx3 rx1 rx2` | 0x04 |
| `div rx3 rx1 rx2` | 0x05 |
| `blx rx3 rx1 rx2` | 0x09 |
| `brx rx3 rx1 rx2` | 0x0A |
| `brxu rx3 rx1 rx2` | 0x0B |
| `and rx3 rx1 rx2` | 0x0C |
| `or rx3 rx1 rx2`  | 0x0D |
| `xor rx3 rx1 rx2` | 0x0E |
| `eqx rx3 rx1 rx2` | 0x0F |
| `gtx rx3 rx1 rx2` | 0x10 |
| `ltx rx3 rx1 rx2` | 0x11 |
| `addf rx3 rx1 rx2` | 0x12 |
| `subf rx3 rx1 rx2` | 0x13 |
| `mulf rx3 rx1 rx2` | 0x14 |
| `mulfu rx3 rx1 rx2` | 0x15 |
| `divf rx3 rx1 rx2` | 0x16 |

#### Code 4


```
 32    27    22    17    14     6       0
| rx2 | rx1 | rx3 | 000 | func | opcode |
```

