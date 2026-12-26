# ThermalResistivity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Thermal resistivity is the reciprocal of thermal conductivity.

**SI unit:** `K.m.W^-1`

### Practical use

Use `ThermalResistivity` for material resistance to heat conduction.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Length * ThermalResistivity` | `ThermalInsulance` |
| `ThermalResistivity * Length` | `ThermalInsulance` |

### Defined units

**Unit type:** `ThermalResistivityUnit`

**Base unit:** `BaseUnit` (`K·m·W⁻¹`; Kelvin meter per watt)

**SI base unit:** `SIBaseUnit` (`K·m·W⁻¹`; Kelvin meter per watt)

Composite factories: `CreateFrom(TemperatureDifferenceUnit, LengthUnit, PowerUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
