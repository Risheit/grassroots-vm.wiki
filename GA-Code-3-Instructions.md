- `SE(..)` is short form for a result that is sign extended into its register.
- `ZE(..)` is short form for a result that is zero-extended into its register.

| Name | `func` | Description | Notes |
|--|--|--|--|
| `add rx3 rx1 rx2` | 0x01 | `rx3 = rx1 + rx2` | signed |
| `sub rx3 rx1 rx2` | 0x02 | `rx3 = rx1 - rx2` | signed |
| `mul rx3 rx1 rx2` | 0x03 | `up:rx3 = rx1 * rx2` | signed |
| `div rx3 rx1 rx2` | 0x04 | `up:rx3 = rx1 / rx2` | signed |
| `addu rx3 rx1 rx2` | 0x05 | `rx3 = rx1 + rx2` | unsigned |
| `subu rx3 rx1 rx2` | 0x06 | `rx3 = rx1 - rx2` | unsigned |
| `mulu rx3 rx1 rx2` | 0x07 | `up:rx3 = rx1 * rx2` | unsigned |
| `divu rx3 rx1 rx2` | 0x08 | `up:rx3 = rx1 / rx2` | unsigned |
| `blt rx3 rx1 rx2` | 0x09 | `rx3 = rx1 <<(rx2)` | `rx2` is read unsigned |
| `abr rx3 rx1 rx2` | 0x0A | `SE(rx3) = rx1 >>(rx2)` | `rx2` is read unsigned |
| `zbr rx3 rx1 rx2` | 0x0B | `ZE(rx3) = rx1 >>(rx2)` | `rx2` is read unsigned |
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
| `mulf rx3 rx1 rx2` | 0x17 | `up:rx3 = rx1 * rx2` | floating point |
| `divf rx3 rx1 rx2` | 0x18 | `up:rx3 = rx1 / rx2` | floating point |

