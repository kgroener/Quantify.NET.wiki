# Permittivity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Permittivity is a measure of how much electric field is 'permitted' to pass through a material.

**SI unit:** `F.m^-1`

### Practical use

Use `Permittivity` for electric material properties and capacitance calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `ElectricFieldStrength * Permittivity` | `ElectricDisplacementField` |
| `Permittivity * ElectricFieldStrength` | `ElectricDisplacementField` |
| `ElectricDisplacementField / Permittivity` | `ElectricFieldStrength` |

### Defined units

**Unit type:** `PermittivityUnit`

**Base unit:** `BaseUnit` (`F·m⁻¹`; farad per meter)

**SI base unit:** `SIBaseUnit` (`A²·s⁴·kg⁻¹·m⁻³`; ampere squared second to the fourth power per kilogram meter cubed)

Composite factories: `CreateFrom(CapacitanceUnit, LengthUnit)`, `CreateFrom(ElectricCurrentUnit, TimeUnit, MassUnit, LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
