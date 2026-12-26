# ThermalResistance

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Thermal resistance is the temperature difference required to drive one unit of heat flow.

**SI unit:** `K.W^-1`

### Practical use

Use `ThermalResistance` for temperature difference required for a heat flow.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Power * ThermalResistance` | `TemperatureDifference` |
| `ThermalResistance * Power` | `TemperatureDifference` |
| `TemperatureDifference / ThermalResistance` | `Power` |

### Defined units

**Unit type:** `ThermalResistanceUnit`

**Base unit:** `BaseUnit` (`K·W⁻¹`; Kelvin per watt)

**SI base unit:** `SIBaseUnit` (`K·W⁻¹`; Kelvin per watt)

Composite factories: `CreateFrom(TemperatureDifferenceUnit, PowerUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
