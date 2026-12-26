# SpecificHeatCapacity

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Specific heat capacity is the heat required to raise the temperature of a unit mass by one unit of temperature.

**SI unit:** `J.K^-1.kg^-1`

### Practical use

Use `SpecificHeatCapacity` for heat required per unit mass and temperature change.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Mass * SpecificHeatCapacity` | `HeatCapacity` |
| `SpecificHeatCapacity * Mass` | `HeatCapacity` |
| `HeatCapacity / SpecificHeatCapacity` | `Mass` |

### Defined units

**Unit type:** `SpecificHeatCapacityUnit`

**Base unit:** `BaseUnit` (`J·K⁻¹·kg⁻¹`; joule per Kelvin kilogram)

**SI base unit:** `SIBaseUnit` (`J·K⁻¹·kg⁻¹`; joule per Kelvin kilogram)

Composite factories: `CreateFrom(HeatUnit, TemperatureDifferenceUnit, MassUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
