# Installation Guide

## Prerequisites

- .NET Standard 2.1 or higher
- Visual Studio 2019 or later (for development)
- Windows, macOS, or Linux (cross-platform support)

## Package Manager Installation

### NuGet Package Manager
```bash
Install-Package IRI.Maptor.Sta.ShapefileFormat
```

### .NET CLI
```bash
dotnet add package IRI.Maptor.Sta.ShapefileFormat
```

### PackageReference
```xml
<PackageReference Include="IRI.Maptor.Sta.ShapefileFormat" Version="1.0.0" />
```

## Dependencies

The library automatically includes the following dependencies:
- System.Text.Encoding.CodePages
- System.Memory
- System.Numerics.Vectors

## Verification

After installation, verify the package is correctly installed:

```csharp
using IRI.Maptor.Sta.ShapefileFormat;

// This should compile without errors
var version = typeof(Shapefile).Assembly.GetName().Version;
Console.WriteLine($"ShapefileFormat version: {version}");
```

## Troubleshooting

### Common Issues

**Issue**: Package not found
- Ensure you're targeting .NET Standard 2.1 or higher
- Check your NuGet package source configuration

**Issue**: Compilation errors
- Verify all dependencies are properly restored
- Check that your project targets a compatible framework

---

*For more detailed troubleshooting, see the [Troubleshooting Guide](IRI.Maptor.Sta.ShapefileFormat-Troubleshooting)*
