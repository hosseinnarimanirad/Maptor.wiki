# Installation Guide

This guide covers how to install and set up the IRI.Maptor.Sta.ShapefileFormat library in your .NET projects.

## 📋 Prerequisites

### System Requirements
- **.NET Framework 4.6.1** or later
- **.NET Core 2.1** or later
- **.NET 5.0** or later
- **.NET Standard 2.1** compatible runtime

### Supported Platforms
- Windows (x64, x86, ARM64)
- Linux (x64, ARM64)
- macOS (x64, ARM64)

## 📦 Installation Methods

### 1. Package Manager Console

```powershell
Install-Package IRI.Maptor.Sta.ShapefileFormat
```

### 2. .NET CLI

```bash
dotnet add package IRI.Maptor.Sta.ShapefileFormat
```

### 3. Package Manager UI

1. Open your project in Visual Studio
2. Right-click on your project in Solution Explorer
3. Select "Manage NuGet Packages"
4. Go to the "Browse" tab
5. Search for "IRI.Maptor.Sta.ShapefileFormat"
6. Click "Install"

### 4. PackageReference (MSBuild)

Add the following to your `.csproj` file:

```xml
<PackageReference Include="IRI.Maptor.Sta.ShapefileFormat" Version="2.8.6" />
```

### 5. Paket

```bash
paket add IRI.Maptor.Sta.ShapefileFormat
```

## 🔧 Project Setup

### Console Application

1. Create a new console application:
   ```bash
   dotnet new console -n MyShapefileApp
   cd MyShapefileApp
   ```

2. Add the package:
   ```bash
   dotnet add package IRI.Maptor.Sta.ShapefileFormat
   ```

3. Add using statement:
   ```csharp
   using IRI.Maptor.Sta.ShapefileFormat;
   ```

### Web Application

1. Create a new web application:
   ```bash
   dotnet new webapp -n MyWebApp
   cd MyWebApp
   ```

2. Add the package:
   ```bash
   dotnet add package IRI.Maptor.Sta.ShapefileFormat
   ```

3. Register services in `Program.cs`:
   ```csharp
   using IRI.Maptor.Sta.ShapefileFormat;
   
   var builder = WebApplication.CreateBuilder(args);
   // Your existing code...
   ```

### WPF Application

1. Create a new WPF application:
   ```bash
   dotnet new wpf -n MyWpfApp
   cd MyWpfApp
   ```

2. Add the package:
   ```bash
   dotnet add package IRI.Maptor.Sta.ShapefileFormat
   ```

3. Add using statement to your XAML code-behind:
   ```csharp
   using IRI.Maptor.Sta.ShapefileFormat;
   ```

## 📚 Dependencies

The library automatically installs the following dependencies:

### Required Dependencies
- **IRI.Maptor.Sta.Common** - Core primitives and utilities
- **IRI.Maptor.Sta.Ogc** - OGC standard implementations  
- **IRI.Maptor.Sta.Spatial** - Spatial data structures

### .NET Dependencies
- **System.Text.Encoding** - Character encoding support
- **System.IO** - File I/O operations
- **System.Collections.Generic** - Generic collections
- **System.Threading.Tasks** - Async operations

## 🔍 Version Compatibility

### .NET Framework
| Version | Minimum .NET Framework | Status |
|---------|----------------------|--------|
| 2.8.6   | 4.6.1                | ✅ Supported |
| 2.8.0   | 4.6.1                | ✅ Supported |
| 2.7.4   | 4.6.1                | ✅ Supported |

### .NET Core / .NET 5+
| Version | Minimum .NET Core | Status |
|---------|------------------|--------|
| 2.8.6   | 2.1               | ✅ Supported |
| 2.8.0   | 2.1               | ✅ Supported |
| 2.7.4   | 2.1               | ✅ Supported |

## 🧪 Verification

### Test Installation

Create a simple test to verify the installation:

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        try
        {
            // Test basic functionality
            Console.WriteLine("IRI.Maptor.Sta.ShapefileFormat installed successfully!");
            Console.WriteLine($"Library version: {typeof(Shapefile).Assembly.GetName().Version}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
        }
    }
}
```

### Check Dependencies

Verify all dependencies are installed:

```csharp
using System;
using System.Reflection;

// Check if all required assemblies are loaded
var assemblies = AppDomain.CurrentDomain.GetAssemblies();
var requiredAssemblies = new[]
{
    "IRI.Maptor.Sta.ShapefileFormat",
    "IRI.Maptor.Sta.Common",
    "IRI.Maptor.Sta.Ogc",
    "IRI.Maptor.Sta.Spatial"
};

foreach (var assemblyName in requiredAssemblies)
{
    var assembly = assemblies.FirstOrDefault(a => a.GetName().Name == assemblyName);
    if (assembly != null)
    {
        Console.WriteLine($"✅ {assemblyName}: {assembly.GetName().Version}");
    }
    else
    {
        Console.WriteLine($"❌ {assemblyName}: Not found");
    }
}
```

## 🚨 Troubleshooting

### Common Issues

#### Package Not Found
```
Error: Package 'IRI.Maptor.Sta.ShapefileFormat' is not found
```

**Solution:**
- Check your NuGet package source
- Ensure you have internet connectivity
- Try clearing NuGet cache: `dotnet nuget locals all --clear`

#### Version Conflicts
```
Error: Package restore failed. Conflicting versions detected
```

**Solution:**
- Check for version conflicts in your project
- Use `dotnet list package` to see installed packages
- Consider using `PackageReference` with specific versions

#### Missing Dependencies
```
Error: Could not load file or assembly 'IRI.Maptor.Sta.Common'
```

**Solution:**
- Ensure all dependencies are installed
- Check that your project targets a compatible framework
- Try restoring packages: `dotnet restore`

### Getting Help

If you encounter issues:

1. **Check the [Troubleshooting Guide](Troubleshooting.md)**
2. **Search existing [GitHub Issues](https://github.com/hosseinnarimanirad/Maptor/issues)**
3. **Create a new issue** with:
   - Your .NET version
   - Operating system
   - Complete error message
   - Steps to reproduce

## 🔄 Updates

### Updating the Package

#### Package Manager Console
```powershell
Update-Package IRI.Maptor.Sta.ShapefileFormat
```

#### .NET CLI
```bash
dotnet add package IRI.Maptor.Sta.ShapefileFormat --version 2.8.6
```

#### Visual Studio
1. Right-click on your project
2. Select "Manage NuGet Packages"
3. Go to "Installed" tab
4. Find the package and click "Update"

### Breaking Changes

Check the [Release Notes](https://github.com/hosseinnarimanirad/Maptor/releases) for breaking changes between versions.

## 📖 Next Steps

After successful installation:

1. **Read the [Usage Guide](Usage-Guide.md)** for basic usage
2. **Explore [Examples](Examples.md)** for code samples
3. **Check the [API Reference](API-Reference.md)** for detailed documentation
4. **Learn about [Coordinate Systems](Coordinate-Systems.md)** for advanced features

---

*Last updated: December 2024*
