# Examples

The source repository contains runnable example projects:

| Project | Description |
| --- | --- |
| [UnitConversionExample.Wpf](https://github.com/kgroener/Quantify.NET/tree/development/UnitConversionExample.Wpf) | WPF unit converter for every supported quantity. Units can be picked from a list or typed freely, and conversions are shown for `float`, `double`, and the rational backing types. |
| [PhysicsSimulationExample](https://github.com/kgroener/Quantify.NET/tree/development/PhysicsSimulationExample) | Console simulations of a projectile and a car accelerating from 0–100 km/h. Demonstrates fluent builders, mixed input units, and type-safe arithmetic such as `Mass * Acceleration → Force`, `Power / Velocity → Force`, and `Force * Length → Energy`. |
| [PrecisionShowcase](https://github.com/kgroener/Quantify.NET/tree/development/PrecisionShowcase) | Console application that runs the same generic calculations across backing types and reports relative error and execution time for accumulation, unit round trips, catastrophic cancellation, and related experiments. |

Run a console example from the repository root:

```powershell
dotnet run --project PhysicsSimulationExample
dotnet run -c Release --project PrecisionShowcase
```

The WPF example can be opened from `UnitConversionExample.Wpf/UnitConversionExample.Wpf.csproj` in Visual Studio.

For a small starting point, see [Getting started](Getting-Started). For performance measurements, see [Benchmarks](Benchmarks).
