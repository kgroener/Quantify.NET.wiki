# TemperatureGradient

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Temperature gradient is the change of temperature per unit of length.

**SI unit:** `K.m^-1`

### Practical use

Use `TemperatureGradient` for temperature changes along a length.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Length * TemperatureGradient` | `TemperatureDifference` |
| `TemperatureGradient * Length` | `TemperatureDifference` |
| `TemperatureGradient * ThermalConductivity` | `HeatFlux` |
| `ThermalConductivity * TemperatureGradient` | `HeatFlux` |
| `HeatFlux / TemperatureGradient` | `ThermalConductivity` |

### Defined units

**Unit type:** `TemperatureGradientUnit`

**Base unit:** `BaseUnit` (`K·m⁻¹`; Kelvin per meter)

**SI base unit:** `SIBaseUnit` (`K·m⁻¹`; Kelvin per meter)

Composite factories: `CreateFrom(TemperatureDifferenceUnit, LengthUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
