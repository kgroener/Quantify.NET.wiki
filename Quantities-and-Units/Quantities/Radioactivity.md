# Radioactivity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Radioactivity is the number of nuclear decays per unit of time.

**SI unit:** `Bq`

### Practical use

Use `Radioactivity` for nuclear decay rates and radioactivity measurements.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Radioactivity * Time` | `double` |
| `Time * Radioactivity` | `double` |

### Defined units

**Unit type:** `RadioactivityUnit`

**Base unit:** `BaseUnit` (`Bq`; becquerel)

**SI base unit:** `SIBaseUnit` (`Bq`; becquerel)

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Becquerel` | `Bq` | becquerel | yes |  |
| `Curie` | `Ci` | curie | yes |  |
| `Rutherford` | `Rd` | rutherford | no |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
