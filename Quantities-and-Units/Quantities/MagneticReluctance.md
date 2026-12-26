# MagneticReluctance

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Magnetic reluctance measures the opposition to magnetic flux in a magnetic circuit.

**SI unit:** `H^-1`

### Practical use

Use `MagneticReluctance` for opposition to magnetic flux in magnetic circuits.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `MagneticFlux * MagneticReluctance` | `ElectricCurrent` |
| `MagneticReluctance * MagneticFlux` | `ElectricCurrent` |
| `ElectricCurrent / MagneticReluctance` | `MagneticFlux` |

### Defined units

**Unit type:** `MagneticReluctanceUnit`

**Base unit:** `BaseUnit` (`H⁻¹`; per henry)

**SI base unit:** `SIBaseUnit` (`s²·A²·kg⁻¹·m⁻²`; second squared ampere squared per kilogram meter squared)

Composite factories: `CreateFrom(InductanceUnit)`, `CreateFrom(MassUnit, LengthUnit, TimeUnit, ElectricCurrentUnit)`, `CreateFrom(TimeUnit, ElectricCurrentUnit, MassUnit, LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
