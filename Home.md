# 🗺️ Maptor Spatial Library Ecosystem

Welcome to the comprehensive documentation for the Maptor spatial library ecosystem - a powerful collection of .NET libraries for spatial data processing, mapping, and GIS applications.

## 📚 Library Groups

The Maptor ecosystem is organized into three main groups:

### 📦 IRI.Maptor.Sta
Standard libraries for spatial data processing and format support:

- **[IRI.Maptor.Sta.ShapefileFormat](IRI.Maptor.Sta/IRI.Maptor.Sta.ShapefileFormat/Home.md)** - ESRI Shapefile format support
- *Additional Sta libraries will be documented here as they are added*

### 🔧 IRI.Maptor.Ket
*This group will contain specialized libraries for advanced spatial operations*

- *Documentation coming soon*

### 🖥️ IRI.Maptor.Jab
Desktop and application libraries for building mapping applications:

- *Documentation coming soon*

## 🚀 Quick Start

### Installation
```bash
# Core functionality
Install-Package IRI.Maptor.Sta.Common
Install-Package IRI.Maptor.Sta.Spatial

# Format support
Install-Package IRI.Maptor.Sta.ShapefileFormat

# Desktop applications
Install-Package IRI.Maptor.Jab.Controls
```

### Basic Usage
```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using IRI.Maptor.Sta.Spatial;

// Read spatial data
var shapes = await Shapefile.ReadShapesAsync("data.shp");

// Process geometries
foreach (var shape in shapes)
{
    Console.WriteLine($"Geometry: {shape.AsSqlServerWkt()}");
}
```

## 📖 Getting Started

- **[Your First Map Application](Getting-Started/Your-first-map-enabled-desktop-application.md)** - Build a WPF mapping app
- **[ShapefileFormat Documentation](IRI.Maptor.Sta/IRI.Maptor.Sta.ShapefileFormat/Home.md)** - Complete Shapefile library documentation

## 🔗 External Resources

- **[PDF Documentation](https://github.com/hosseinnarimanirad/Maptor/tree/master/docs)** - Complete API reference
- **[Sample Code](https://github.com/hosseinnarimanirad/MaptorSamples)** - Working examples and tutorials
- **[GitHub Repository](https://github.com/hosseinnarimanirad/Maptor)** - Source code and issues
- **[NuGet Packages](https://www.nuget.org/profiles/IRI)** - Package downloads

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](https://github.com/hosseinnarimanirad/Maptor/blob/master/CONTRIBUTING.md) for details.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/hosseinnarimanirad/Maptor/blob/master/LICENSE.txt) file for details.

## 📞 Support

- **GitHub Issues**: [Create an issue](https://github.com/hosseinnarimanirad/Maptor/issues)
- **Documentation**: Browse this wiki
- **Examples**: Check the sample projects in the repository

---

*Last updated: December 2024*