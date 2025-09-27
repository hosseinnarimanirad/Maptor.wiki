# Coordinate Systems & Projections

This guide covers coordinate system support, projections, and transformations in the IRI.Maptor.Sta.ShapefileFormat library.

## 📚 Table of Contents

- [Supported Projections](#supported-projections)
- [Reading Coordinate Systems](#reading-coordinate-systems)
- [Writing Coordinate Systems](#writing-coordinate-systems)
- [Coordinate Transformations](#coordinate-transformations)
- [Working with SRIDs](#working-with-srids)
- [Projection Examples](#projection-examples)
- [Best Practices](#best-practices)

## 🗺️ Supported Projections

### Geographic Coordinate Systems

| Name | SRID | Description |
|------|------|-------------|
| **WGS84** | 4326 | World Geodetic System 1984 |
| **NAD83** | 4269 | North American Datum 1983 |
| **NAD27** | 4267 | North American Datum 1927 |
| **ETRS89** | 4258 | European Terrestrial Reference System 1989 |

### Projected Coordinate Systems

| Type | SRID | Description |
|------|------|-------------|
| **Web Mercator** | 3857 | Google Maps, OpenStreetMap |
| **UTM Zone 32N** | 32632 | Universal Transverse Mercator |
| **UTM Zone 33N** | 32633 | Universal Transverse Mercator |
| **Lambert Conformal Conic** | 2154 | French Lambert 93 |
| **Transverse Mercator** | 25832 | UTM Zone 32N (ETRS89) |

### Supported Projection Types

```csharp
public enum SpatialReferenceType
{
    None,
    Geodetic,
    Mercator,
    TransverseMercator,
    UTM,
    WebMercator,
    LambertConformalConic,
    CylindricalEqualArea,
    AzimuthalEquidistant,
    AlbersEqualAreaConic
}
```

## 📖 Reading Coordinate Systems

### Reading from PRJ File

```csharp
// Get coordinate system from PRJ file
var srs = Shapefile.TryGetSrs("data.shp");
if (srs != null)
{
    Console.WriteLine($"Projection: {srs.Title}");
    Console.WriteLine($"SRID: {srs.Srid}");
    Console.WriteLine($"Type: {srs.Type}");
    Console.WriteLine($"Ellipsoid: {srs.Ellipsoid.Name}");
}
```

### Reading PRJ File Details

```csharp
// Get detailed PRJ information
var prjFile = Shapefile.TryReadPrjFile("data.shp");
if (prjFile != null)
{
    Console.WriteLine($"Projection Name: {prjFile.ProjectionName}");
    Console.WriteLine($"Projection Type: {prjFile.ProjectionType}");
    Console.WriteLine($"Title: {prjFile.Title}");
    Console.WriteLine($"SRID: {prjFile.Srid}");
}
```

### Reading with Default SRID

```csharp
// Read with fallback SRID
var shapes = await Shapefile.ReadShapesAsync("data.shp", defaultSrid: 4326);
```

## ✍️ Writing Coordinate Systems

### Saving with Coordinate System

```csharp
// Save with specific coordinate system
var srs = SridHelper.AsSrsBase(4326); // WGS84
Shapefile.Save("output.shp", shapes, createDbf: true, overwrite: true, srs: srs);
```

### Saving PRJ File

```csharp
// Save projection file separately
var srs = SridHelper.AsSrsBase(3857); // Web Mercator
Shapefile.SaveAsPrj("output.shp", srs, overwrite: true);
```

### Creating Custom Coordinate Systems

```csharp
// Create UTM coordinate system
var utm = new UTM
{
    CentralMeridian = 9.0, // Zone 32
    FalseEasting = 500000,
    FalseNorthing = 0,
    ScaleFactor = 0.9996,
    Ellipsoid = Ellipsoids.Wgs84,
    Srid = 32632,
    Title = "WGS 84 / UTM zone 32N"
};

// Create Lambert Conformal Conic
var lcc = new LambertConformalConic2P
{
    CentralMeridian = 2.0,
    StandardParallel1 = 49.0,
    StandardParallel2 = 46.0,
    FalseEasting = 1700000,
    FalseNorthing = 2200000,
    Ellipsoid = Ellipsoids.Wgs84,
    Srid = 2154,
    Title = "RGF93 / Lambert-93"
};
```

## 🔄 Coordinate Transformations

### Basic Transformation

```csharp
// Transform from one coordinate system to another
var sourceSrs = Shapefile.TryGetSrs("input.shp");
var targetSrs = SridHelper.AsSrsBase(3857); // Web Mercator

var projectedShapes = Shapefile.Project("input.shp", targetSrs);
```

### Reading with Transformation

```csharp
// Read and transform in one step
var features = await Shapefile.ReadAsFeatureAsync(
    "input.shp",
    dataEncoding: Encoding.UTF8,
    targetSrs: SridHelper.AsSrsBase(3857)
);
```

### Manual Transformation

```csharp
// Transform individual shapes
var sourceSrs = SridHelper.AsSrsBase(4326); // WGS84
var targetSrs = SridHelper.AsSrsBase(3857); // Web Mercator

var shapes = await Shapefile.ReadShapesAsync("data.shp");
var transformedShapes = Shapefile.Project(shapes.ToList(), sourceSrs, targetSrs);
```

### Batch Transformation

```csharp
// Transform and save as new shapefile
var targetSrs = SridHelper.AsSrsBase(3857);
Shapefile.ProjectAndSaveAsShapefile(
    "input.shp", 
    "output.shp", 
    targetSrs, 
    overwrite: true
);
```

## 🎯 Working with SRIDs

### Common SRIDs

```csharp
public static class CommonSrids
{
    public const int WGS84 = 4326;
    public const int WebMercator = 3857;
    public const int NAD83 = 4269;
    public const int ETRS89 = 4258;
    public const int UTM32N = 32632;
    public const int UTM33N = 32633;
    public const int Lambert93 = 2154;
}
```

### SRID Helper

```csharp
// Get coordinate system from SRID
var srs = SridHelper.AsSrsBase(4326);
Console.WriteLine($"SRID 4326: {srs.Title}");

// Check if SRID is supported
if (SridHelper.IsSupported(4326))
{
    var wgs84 = SridHelper.AsSrsBase(4326);
    Console.WriteLine($"WGS84: {wgs84.Ellipsoid.Name}");
}
```

### SRID Validation

```csharp
// Validate SRID
public static bool IsValidSrid(int srid)
{
    try
    {
        var srs = SridHelper.AsSrsBase(srid);
        return srs != null;
    }
    catch
    {
        return false;
    }
}
```

## 📊 Projection Examples

### Web Mercator (Google Maps)

```csharp
// Convert to Web Mercator for web mapping
var webMercator = SridHelper.AsSrsBase(3857);
var features = await Shapefile.ReadAsFeatureAsync(
    "wgs84_data.shp",
    targetSrs: webMercator
);

// Save for web use
Shapefile.SaveAsShapefile("web_data.shp", features, srs: webMercator);
```

### UTM Projection

```csharp
// Convert to UTM for local mapping
var utm = new UTM
{
    CentralMeridian = 9.0, // Zone 32
    FalseEasting = 500000,
    FalseNorthing = 0,
    ScaleFactor = 0.9996,
    Ellipsoid = Ellipsoids.Wgs84,
    Srid = 32632
};

var utmFeatures = await Shapefile.ReadAsFeatureAsync(
    "wgs84_data.shp",
    targetSrs: utm
);
```

### Lambert Conformal Conic

```csharp
// Convert to Lambert for regional mapping
var lambert = new LambertConformalConic2P
{
    CentralMeridian = 2.0,
    StandardParallel1 = 49.0,
    StandardParallel2 = 46.0,
    FalseEasting = 1700000,
    FalseNorthing = 2200000,
    Ellipsoid = Ellipsoids.Wgs84,
    Srid = 2154
};

var lambertFeatures = await Shapefile.ReadAsFeatureAsync(
    "wgs84_data.shp",
    targetSrs: lambert
);
```

### Custom Projection

```csharp
// Create custom projection
var customProjection = new TransverseMercator
{
    CentralMeridian = 0.0,
    FalseEasting = 500000,
    FalseNorthing = 0,
    ScaleFactor = 0.9996,
    Ellipsoid = Ellipsoids.Wgs84,
    Srid = 25832,
    Title = "Custom UTM"
};

var customFeatures = await Shapefile.ReadAsFeatureAsync(
    "data.shp",
    targetSrs: customProjection
);
```

## 🎯 Best Practices

### Coordinate System Selection

```csharp
// Choose appropriate coordinate system based on location
public static SrsBase GetBestCoordinateSystem(double longitude, double latitude)
{
    // Determine UTM zone
    var utmZone = (int)Math.Ceiling((longitude + 180) / 6);
    var utmSrid = latitude >= 0 ? 32600 + utmZone : 32700 + utmZone;
    
    return SridHelper.AsSrsBase(utmSrid);
}
```

### Validation

```csharp
// Validate coordinate system compatibility
public static bool IsCompatible(SrsBase source, SrsBase target)
{
    // Check if ellipsoids are compatible
    return source.Ellipsoid.AreTheSame(target.Ellipsoid);
}
```

### Performance Optimization

```csharp
// Cache coordinate systems for better performance
private static readonly Dictionary<int, SrsBase> _srsCache = new();

public static SrsBase GetCachedSrs(int srid)
{
    if (!_srsCache.TryGetValue(srid, out var srs))
    {
        srs = SridHelper.AsSrsBase(srid);
        _srsCache[srid] = srs;
    }
    return srs;
}
```

### Error Handling

```csharp
// Robust coordinate system handling
public static SrsBase GetCoordinateSystemSafely(string fileName, int fallbackSrid = 4326)
{
    try
    {
        var srs = Shapefile.TryGetSrs(fileName);
        return srs ?? SridHelper.AsSrsBase(fallbackSrid);
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error reading coordinate system: {ex.Message}");
        return SridHelper.AsSrsBase(fallbackSrid);
    }
}
```

## 🔧 Advanced Features

### Multi-Step Transformations

```csharp
// Transform through intermediate coordinate system
public static List<IEsriShape> TransformThroughIntermediate(
    List<IEsriShape> shapes,
    SrsBase source,
    SrsBase intermediate,
    SrsBase target)
{
    // First transform to intermediate
    var intermediateShapes = Shapefile.Project(shapes, source, intermediate);
    
    // Then transform to target
    return Shapefile.Project(intermediateShapes, intermediate, target);
}
```

### Coordinate System Detection

```csharp
// Detect coordinate system from data bounds
public static SrsBase DetectCoordinateSystem(BoundingBox bounds)
{
    // Simple heuristic based on coordinate ranges
    if (bounds.XMin >= -180 && bounds.XMax <= 180 && 
        bounds.YMin >= -90 && bounds.YMax <= 90)
    {
        return SridHelper.AsSrsBase(4326); // Geographic
    }
    else if (bounds.XMin >= 0 && bounds.XMax <= 20000000 &&
             bounds.YMin >= 0 && bounds.YMax <= 20000000)
    {
        return SridHelper.AsSrsBase(3857); // Web Mercator
    }
    
    return SridHelper.AsSrsBase(4326); // Default to WGS84
}
```

### Batch Processing

```csharp
// Process multiple files with same transformation
public static async Task TransformMultipleFiles(
    string[] inputFiles,
    string[] outputFiles,
    SrsBase targetSrs)
{
    for (int i = 0; i < inputFiles.Length; i++)
    {
        try
        {
            var features = await Shapefile.ReadAsFeatureAsync(
                inputFiles[i],
                targetSrs: targetSrs
            );
            
            Shapefile.SaveAsShapefile(outputFiles[i], features, srs: targetSrs);
            Console.WriteLine($"Transformed: {inputFiles[i]} -> {outputFiles[i]}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error transforming {inputFiles[i]}: {ex.Message}");
        }
    }
}
```

## 📚 Complete Example

```csharp
public class CoordinateSystemProcessor
{
    public async Task ProcessWithCoordinateSystem(string inputFile, string outputFile)
    {
        try
        {
            // Read source coordinate system
            var sourceSrs = Shapefile.TryGetSrs(inputFile);
            Console.WriteLine($"Source: {sourceSrs?.Title ?? "Unknown"} (SRID: {sourceSrs?.Srid ?? 0})");
            
            // Choose target coordinate system
            var targetSrs = GetBestCoordinateSystem(-74.0, 40.7); // New York
            Console.WriteLine($"Target: {targetSrs.Title} (SRID: {targetSrs.Srid})");
            
            // Read and transform
            var features = await Shapefile.ReadAsFeatureAsync(
                inputFile,
                dataEncoding: Encoding.UTF8,
                targetSrs: targetSrs
            );
            
            // Save transformed data
            Shapefile.SaveAsShapefile(outputFile, features, srs: targetSrs);
            
            Console.WriteLine($"Transformation complete: {outputFile}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
        }
    }
    
    private SrsBase GetBestCoordinateSystem(double longitude, double latitude)
    {
        // Simple UTM zone calculation
        var utmZone = (int)Math.Ceiling((longitude + 180) / 6);
        var utmSrid = latitude >= 0 ? 32600 + utmZone : 32700 + utmZone;
        
        return SridHelper.AsSrsBase(utmSrid);
    }
}
```

---

*Last updated: December 2024*
