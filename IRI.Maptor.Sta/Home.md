# 📦 IRI.Maptor.Sta - Standard Libraries

Welcome to the IRI.Maptor.Sta group of libraries - the standard collection of spatial data processing and format support libraries.

## 📚 Available Libraries

### IRI.Maptor.Sta.ShapefileFormat
Complete ESRI Shapefile format support for reading, writing, and converting spatial data.

- **[🏠 Home](IRI.Maptor.Sta.ShapefileFormat/Home.md)** - ShapefileFormat overview
- **[⚙️ Installation](IRI.Maptor.Sta.ShapefileFormat/Installation.md)** - Setup and installation guide
- **[📖 Usage Guide](IRI.Maptor.Sta.ShapefileFormat/Usage-Guide.md)** - Comprehensive usage documentation
- **[🔧 API Reference](IRI.Maptor.Sta.ShapefileFormat/API-Reference.md)** - Complete API documentation
- **[🌐 Internationalization](IRI.Maptor.Sta.ShapefileFormat/Internationalization.md)** - Encoding and character support
- **[🗺️ Coordinate Systems](IRI.Maptor.Sta.ShapefileFormat/Coordinate-Systems.md)** - Projections and transformations
- **[💡 Examples](IRI.Maptor.Sta.ShapefileFormat/Examples.md)** - Code examples and tutorials
- **[❓ Troubleshooting](IRI.Maptor.Sta.ShapefileFormat/Troubleshooting.md)** - FAQ and common issues

## 🎯 What is IRI.Maptor.Sta?

The IRI.Maptor.Sta group provides foundational spatial data processing capabilities:

- **Format Support**: Read and write various spatial data formats
- **Data Processing**: Transform and manipulate spatial geometries
- **Coordinate Systems**: Handle projections and coordinate transformations
- **Performance**: Optimized for large datasets and high-performance applications
- **Cross-Platform**: .NET Standard 2.1 compatibility

## 🚀 Quick Start

### Installation
```bash
Install-Package IRI.Maptor.Sta.ShapefileFormat
```

### Basic Usage
```csharp
using IRI.Maptor.Sta.ShapefileFormat;

// Read a shapefile
var shapes = await Shapefile.ReadShapesAsync("data.shp");

// Process geometries
foreach (var shape in shapes)
{
    Console.WriteLine($"Geometry: {shape.AsSqlServerWkt()}");
}
```

## 🔗 Related Groups

- **[IRI.Maptor.Ket](../IRI.Maptor.Ket/Home.md)** - Advanced spatial operations
- **[IRI.Maptor.Jab](../IRI.Maptor.Jab/Home.md)** - Desktop and application libraries

---

*Last updated: December 2024*