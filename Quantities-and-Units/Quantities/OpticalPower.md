# OpticalPower

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Optical power is the degree to which a lens, mirror, or other optical system converges or diverges light.

**SI unit:** `dpt`

### Practical use

Use `OpticalPower` for lens and optical-system convergence or divergence.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

No additional cross-quantity operators are declared beyond the common generated operations.

### Defined units

**Unit type:** `OpticalPowerUnit`

**Base unit:** `BaseUnit` (`dpt`; diopter)

**SI base unit:** `SIBaseUnit` (`m⁻¹`; per meter)

Composite factories: `CreateFrom(LengthUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Diopter` | `dpt` | diopter | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
