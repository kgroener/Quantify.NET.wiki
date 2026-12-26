# ThermalInsulance

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Thermal insulance (R-value) is the temperature difference required to drive one unit of heat flux.

**SI unit:** `m^2.K.W^-1`

### Practical use

Use `ThermalInsulance` for insulation R-values and thermal resistance per unit area.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `HeatFlux * ThermalInsulance` | `TemperatureDifference` |
| `ThermalInsulance * HeatFlux` | `TemperatureDifference` |
| `TemperatureDifference / ThermalInsulance` | `HeatFlux` |
| `ThermalInsulance / Length` | `ThermalResistivity` |

### Defined units

**Unit type:** `ThermalInsulanceUnit`

**Base unit:** `BaseUnit` (`m²·K·W⁻¹`; meter squared Kelvin per watt)

**SI base unit:** `SIBaseUnit` (`m²·K·W⁻¹`; meter squared Kelvin per watt)

Composite factories: `CreateFrom(LengthUnit, TemperatureDifferenceUnit, PowerUnit)`, `CreateFrom(AreaUnit, TemperatureDifferenceUnit, PowerUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
