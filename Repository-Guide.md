# Repository guide

The source repository contains the library, tests, examples, benchmarks, and a Roslyn source generator. The principal projects are:

| Path | Purpose |
| --- | --- |
| `Quantify.NET` | Main library: quantities, units, numeric support, globalization, parsing, and serialization |
| `Quantify.NET.SourceGenerator` | Generates quantity and unit API code from attributed declarations |
| `Tests/Quantify.NET.Tests` | NUnit tests for the main library, including parsing, formatting, numerics, quantities, units, and serialization |
| `PhysicsSimulationExample` | Console examples of physics calculations and typed arithmetic |
| `PrecisionShowcase` | Compares quantity calculations across numeric types |
| `UnitConversionExample.Wpf` | WPF unit converter example |
| `Benchmarks/Quantify.NET.Benchmarks` | BenchmarkDotNet performance measurements |

## Build and test

From the repository root, build the solution and run the main test project with the .NET SDK:

```powershell
dotnet build Quantify.NET.sln
dotnet test Tests/Quantify.NET.Tests/Quantify.NET.Tests.csproj
```

The library project targets .NET 10. The source generator is referenced by the library as an analyzer, so a normal library build runs the generator and emits the generated API as part of compilation. The generated code includes the quantity and unit APIs, fluent builders, and the runtime quantity catalog.

Run the console examples from the repository root:

```powershell
dotnet run --project PhysicsSimulationExample
dotnet run -c Release --project PrecisionShowcase
```

See [Examples](Examples) for descriptions of the runnable applications and [Benchmarks](Benchmarks) for the performance results.

For public installation and usage examples, begin at [Getting started](Getting-Started). For the complete quantity catalog, see [Supported quantities](Quantities-and-Units/Supported-Quantities) or the [repository README](https://github.com/kgroener/Quantify.NET#supported-quantities).
