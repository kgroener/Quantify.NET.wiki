# Capacitance

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Capacitance is the ability of a body to store an electrical charge.

**SI unit:** `F`

### Practical use

Use `Capacitance` for capacitors, energy storage, and electrical circuit calculations.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `Capacitance * ElectricPotential` | `ElectricCharge` |
| `Capacitance * ElectricalResistance` | `Time` |
| `ElectricPotential * Capacitance` | `ElectricCharge` |
| `ElectricalResistance * Capacitance` | `Time` |
| `ElectricCharge / Capacitance` | `ElectricPotential` |

### Defined units

**Unit type:** `CapacitanceUnit`

**Base unit:** `BaseUnit` (`F`; farad)

**SI base unit:** `SIBaseUnit` (`A²·s⁴·kg⁻¹·m⁻²`; ampere squared second to the fourth power per kilogram meter squared)

Composite factories: `CreateFrom(ElectricChargeUnit, ElectricPotentialUnit)`, `CreateFrom(ElectricCurrentUnit, TimeUnit, MassUnit, LengthUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Farad` | `F` | farad | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
