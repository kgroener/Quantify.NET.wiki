# Inductance

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Inductance is the tendency of an electrical conductor to oppose a change in the electric current flowing through it.

**SI unit:** `H`

### Practical use

Use `Inductance` for inductors, coils, and magnetic circuit calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `ElectricCurrent * Inductance` | `MagneticFlux` |
| `Inductance * ElectricCurrent` | `MagneticFlux` |
| `MagneticFlux / Inductance` | `ElectricCurrent` |

### Defined units

**Unit type:** `InductanceUnit`

**Base unit:** `BaseUnit` (`H`; henry)

**SI base unit:** `SIBaseUnit` (`kg·m²·s⁻²·A⁻²`; kilogram meter squared per second squared ampere squared)

Composite factories: `CreateFrom(MassUnit, LengthUnit, TimeUnit, ElectricCurrentUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Henry` | `H` | henry | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
