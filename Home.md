# Quantify.NET

Quantify.NET is a strongly typed .NET library for working with physical quantities and units. It helps prevent mixing incompatible dimensions, converts between units, and supports arithmetic, parsing, formatting, localization, and JSON serialization.

## Documentation

- [Getting started](Getting-Started) — install the package, create a quantity, convert units, and use fluent builders.
- [Quantities and units](Quantities-and-Units) — type-safe quantities, conversion, composition, numeric types, custom units, and special quantity types.
  - [Supported quantities](Quantities-and-Units/Supported-Quantities) — the complete catalog, SI units, descriptions, and links to per-quantity detail pages.
  - [Unit composition and discovery](Quantities-and-Units/Unit-Composition) — composite units, metadata, and lazy unit enumeration.
  - [Numeric types](Quantities-and-Units/Numeric-Types) — generic quantities and rational numeric representations.
  - [Custom units](Quantities-and-Units/Custom-Units) — register application-specific units and conversion factors.
  - [Pressure references](Quantities-and-Units/Pressure-References) — absolute, gauge, and differential pressures.
  - [Normal and standard volumes](Quantities-and-Units/Normal-and-Standard-Volumes) — gas volumes and flows at reference conditions.
  - [Ratios](Quantities-and-Units/Ratios) — dimensionless ratios, percentages, and scaling quantities.
- [Parsing, formatting, and JSON](Parsing-Formatting-and-Json) — read and display quantities, localize names, and serialize them.
  - [Parsing](Parsing-Formatting-and-Json/Parsing) — parse quantities and units from text.
  - [Parsing options and ambiguous units](Parsing-Formatting-and-Json/Parsing-Options) — control notation, ASCII substitution, and ambiguity resolution.
  - [Formatting](Parsing-Formatting-and-Json/Formatting) — format values and units with .NET format strings.
  - [Localization](Parsing-Formatting-and-Json/Localization) — built-in and custom unit-name localizers.
  - [JSON serialization](Parsing-Formatting-and-Json/Json-Serialization) — object and compact string representations.
- [Arithmetic operations](Arithmetic-Operations) — addition, subtraction, scalar operations, derived quantities, and temperature deltas.
- [Comparison](Comparison) — compare quantities after accounting for their units.
- [Examples](Examples) — runnable console and WPF applications in the source repository.
- [Repository guide](Repository-Guide) — find the library, tests, source generator, examples, and build commands.
- [Benchmarks](Benchmarks) — performance and allocation results.

## Key features

- Strongly typed quantities and units prevent incompatible dimensions from being mixed.
- More than 100 quantities are supported out of the box, with declared, prefixed, composite, and custom units.
- Quantities support conversion, arithmetic, comparison, parsing, formatting, and JSON serialization.
- Generic quantity forms and rational numeric types support application-specific precision requirements.

For the complete API examples and the source repository, see the [Quantify.NET README](https://github.com/kgroener/Quantify.NET#readme).

## License

Quantify.NET is licensed under the MIT License. See [LICENSE.md](https://github.com/kgroener/Quantify.NET/blob/development/LICENSE.md) for details.
