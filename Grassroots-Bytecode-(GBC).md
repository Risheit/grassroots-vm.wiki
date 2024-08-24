# Specifications

The purpose of this document is to detail the schematics of a GBC file.


- The first 8 bytes of the file specify the file signature. 
```
01 19 47 42 43 0d 0a 0a
       G  B  C \r \n \n
```

See [PNG File Signature Rationale](http://www.libpng.org/pub/png/spec/1.2/PNG-Rationale.html#R.PNG-file-signature) for more details about this type of file signature.

