# ElectricDipoleMoment

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

The electric dipole moment is a measure of the separation of positive and negative electrical charges within a system: that is, a measure of the system's overall polarity.

**SI unit:** `C.m`

### Practical use

Use `ElectricDipoleMoment` for polar molecules and electric dipole calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `ElectricDipoleMoment / ElectricCharge` | `Length` |
| `ElectricDipoleMoment / Length` | `ElectricCharge` |

### Defined units

**Unit type:** `ElectricDipoleMomentUnit`

**Base unit:** `BaseUnit` (`C·m`; coulomb meter)

**SI base unit:** `SIBaseUnit` (`m·s·A`; meter second ampere)

Composite factories: `CreateFrom(ElectricChargeUnit, LengthUnit)`, `CreateFrom(LengthUnit, TimeUnit, ElectricCurrentUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Debye` | `D` | debye | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
