# Information

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Information is the amount of (digital) data, expressed in bits, bytes, octets or their metric (kB) and binary (KiB) multiples.

**SI unit:** `b`

### Practical use

Use `Information` for digital data sizes, bits, bytes, and storage calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Information / InformationRate` | `Time` |
| `Information / Time` | `InformationRate` |

### Defined units

**Unit type:** `InformationUnit`

**Base unit:** `BaseUnit` (`b`; bit)

**SI base unit:** `SIBaseUnit` (`b`; bit)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Bit` | `b` | bit | yes |  |
| `Byte` | `B` | byte | yes |  |
| `Hartley` | `Hart` | hartley | no |  |
| `Nat` | `nat` | natural unit of information | no |  |
| `Nibble` | `nibble` | nibble | no |  |
| `Octet` | `o` | octet | yes |  |
| `Shannon` | `Sh` | shannon | no |  |

### Non-standard behavior and API

Supports bit, byte, octet, nibble, Shannon, nat, and Hartley units, plus binary prefixes such as `InformationUnit.Kibi.Byte` (`KiB`) and `InformationUnit.Mebi.Byte` (`MiB`).

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
