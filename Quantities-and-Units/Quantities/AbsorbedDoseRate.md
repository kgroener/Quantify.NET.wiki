# AbsorbedDoseRate

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Absorbed dose rate is the absorbed dose per unit of time

**SI unit:** `Gy.s^-1`

### Practical use

Use `AbsorbedDoseRate` for the rate at which radiation dose is deposited.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `AbsorbedDoseRate * Time` | `AbsorbedDose` |
| `Time * AbsorbedDoseRate` | `AbsorbedDose` |
| `AbsorbedDose / AbsorbedDoseRate` | `Time` |

### Defined units

**Unit type:** `AbsorbedDoseRateUnit`

**Base unit:** `BaseUnit` (`Gy·s⁻¹`; Gray per second)

**SI base unit:** `SIBaseUnit` (`m²·s⁻³`; meter squared per second cubed)

Composite factories: `CreateFrom(AbsorbedDoseUnit, TimeUnit)`, `CreateFrom(EnergyUnit, MassUnit, TimeUnit)`, `CreateFrom(LengthUnit, TimeUnit)`.

No separately named units are declared for this unit type. Use the composite factories and unit builders to create the required units; the base and SI units above are generated composite units.

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
