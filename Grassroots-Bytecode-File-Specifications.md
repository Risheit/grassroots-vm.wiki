# Specifications

The purpose of this document is to detail the schematics of a GBC file.

A GBC file is sectioned into chunks, identified uniquely with 4 byte identifiers. The first byte is either a `99` or an `89`.
 - `99`-lead chunks are essential to the operation of the file. If a `99` chunk identifier is not recognized by a parser, it should fail, or risk failing to read or corrupting the GBC file.
 - `89`-lead chunks are non-essential to the operation of the file. If an `89` chunk identifier is unrecognized, then a parser can safely ignore it, and traverse to the next recognizable chunk.

## File Signature

The first 4 bytes of a GBC file must be:
```
0a 0d 0d 0a
\n \r \r \n
```

See [PNG File Signature Rationale](http://www.libpng.org/pub/png/spec/1.2/PNG-Rationale.html#R.PNG-file-signature) for inspiration and more details about this type of file signature.

## File Header Chunk

The identifier of the file header chunk is used to identify the binary file as a GBC file.

```
99 47 42 43 
    G  B  C 
```

Following bytes represent file metadata details (if/when it is added). Each metadata detail is identified using two bytes. The first bit must be `79`, to represent a new metadata section. The next byte is variable. Metadata sections are non-essential, and unrecognized `79`-lead sections should be allowed to be safely ignored.

If a GBC extension should require additional metadata types, it should be placed in a separate `99`-lead chunk.

## Data Chunk

```
99 44 41 54
    D  A  T
```

Data chunk that defines static values for GBC. This section defines where and how and where to store string literals and other static data types in memory.

## Code Chunk

```
99 4D 43 44
    M  C  D
```

Data chunk that defines the actual code of a GBC program. Code instructions that come after this are 4 bytes long.

## EOF Identifier

```
99 00 00 00
```

The last 4 bytes of a GBC program. When a program counter reaches an EOF identifier, it should end the running program and stop reading.
