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

Contains static memory data in bytes. See [[GBC to GA Language Specifications]] for more information on data fields.

## Code Section (`instr`)

Contains series of 32-bit instructions. See [[GBC to GA Language Specifications]] for more information on instruction types.





