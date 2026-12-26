# Formatting

Quantities and units implement `IFormattable`, so they can be formatted using `ToString(format, provider)` or string interpolation.

```csharp
using Quantify.NET.Quantities;
using Quantify.NET.Quantities.Units;

var acceleration = Acceleration.Of(9.81, AccelerationUnit.Meter.Per.Second.Squared);

// Default
acceleration.ToString();                    // "9.81 m·s⁻²"

// Template with value ({V}) and unit ({U}) placeholders
acceleration.ToString("{V:F1} {U}");        // "9.8 m·s⁻²"
acceleration.ToString("{V} {U:n}");         // "9.81 meter per second squared"
acceleration.ToString("{V:F1} {U:af}");     // "9.8 m/s^2"

// Shorthand: "<valueFormat>|<unitFormat>"
acceleration.ToString("F1");                // "9.8 m·s⁻²"
acceleration.ToString("F1|af");             // "9.8 m/s^2"
acceleration.ToString("|f");                // "9.81 m/s²"

// Units can be formatted directly as well
var pressure = PressureUnit.Parse("kg·m⁻¹·s⁻²");
pressure.ToString("f", null);               // "kg/(m·s²)"
pressure.ToString("af*", null);             // "kg/(m*s^2)"
FrequencyUnit.Per.Second.ToString("f", null); // "1/s"
```

The value format (`{V:...}` or the part before `|`) accepts any standard or custom .NET numeric format string, such as `F2`, `N0`, or `E3`.

The unit format (`{U:...}` or the part after `|`) accepts the following flags, which can be combined:

| Flag | Description | Example (`kg·m⁻¹·s⁻²`) |
| --- | --- | --- |
| `u` (default) | Abbreviation, with a middle dot (`·`) as separator | `kg·m⁻¹·s⁻²` |
| `n` | Full unit name | `kilogram per meter second squared` |
| `a` | Plain ASCII: powers as `^n`, `µ` as `u`, and `·` as `.` | `kg.m^-1.s^-2` |
| `f` | Fraction (non-reciprocal) notation | `kg/(m·s²)` |
| `*` | Asterisk (`*`) as separator | `kg*m⁻¹*s⁻²` |

The abbreviation formats can be parsed back using `Parse` or `TryParse`, including `µ` prefixes written as `u` (for example `um` and `m/us^2`). Besides the middle dot, a period, asterisk, or multiplication sign is accepted as a separator when parsing. A parenthesized denominator such as `W/(m·K)` is accepted, as is the common engineering notation `W/m·K`; the latter is applied when the strict left-to-right reading is not a valid unit of the requested type. The accepted ASCII substitutes and denominator notations can be restricted with [Parsing options](Parsing-Options).

The `n` format is for display and is not guaranteed to parse back. See [Parsing](Parsing) for the reliable interchange notation and [Localization](Localization) for localized full names.

## Span formatting

Quantities and units implement `ISpanFormattable`, so `TryFormat` can write a formatted value into a `Span<char>`. The parsing APIs also provide span-based overloads for input held in a `ReadOnlySpan<char>`.
