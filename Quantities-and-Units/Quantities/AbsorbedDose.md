# AbsorbedDose

[← Supported quantities](../Supported-Quantities) · [Unit composition](../Unit-Composition)

## Overview

Absorbed dose represents the energy per unit of mass deposited by ionizing radiation in living matter

**SI unit:** `Gy`

### Practical use

Use `AbsorbedDose` for radiation energy deposited per unit mass in dosimetry.

### Arithmetic

The common generated API supports scalar multiplication and division, same-quantity division to `Ratio`, and delta-aware addition and subtraction. Linear quantities also support ratio scaling. See [Arithmetic operations](../../Arithmetic-Operations).

The table lists concrete, `double`-based cross-quantity operators. Generic forms expose corresponding operators where supported.

| Operation | Result |
| --- | --- |
| `AbsorbedDose * Mass` | `Energy` |
| `AbsorbedDose / AbsorbedDoseRate` | `Time` |
| `AbsorbedDose / Time` | `AbsorbedDoseRate` |
| `Energy / AbsorbedDose` | `Mass` |

### Defined units

**Unit type:** `AbsorbedDoseUnit`

**Base unit:** `BaseUnit` (`Gy`; Gray)

**SI base unit:** `SIBaseUnit` (`m²·s⁻²`; meter squared per second squared)

Composite factories: `CreateFrom(EnergyUnit, MassUnit)`, `CreateFrom(LengthUnit, TimeUnit)`.

Declared units (generated metric-prefixed and composite variants are additional):

| Unit | Abbreviation | Name | Metric prefixable | Notes |
| --- | --- | --- | --- | --- |
| `Gray` | `Gy` | Gray | yes |  |
| `Rad` | `rad` | rad | yes |  |

### Non-standard behavior and API

No additional quantity-specific API beyond the common generated quantity methods and the unit composition APIs described above.

## Related documentation

- [Supported quantities](../Supported-Quantities) — catalog and links to every quantity page.
- [Arithmetic operations](../../Arithmetic-Operations) — common and derived arithmetic.
- [Unit composition](../Unit-Composition) — prefixes, composites, metadata, and enumeration.
