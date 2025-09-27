# Usage Guide

This comprehensive guide covers how to use the IRI.Maptor.Sta.ShapefileFormat library for reading, writing, and manipulating shapefiles.

## 📖 Table of Contents

- [Basic Reading](#basic-reading)
- [Reading with Attributes](#reading-with-attributes)
- [Custom Object Mapping](#custom-object-mapping)
- [Writing Shapefiles](#writing-shapefiles)
- [Writing with Attributes](#writing-with-attributes)
- [Coordinate System Support](#coordinate-system-support)
- [International Character Support](#international-character-support)
- [Spatial Indexing](#spatial-indexing)
- [Performance Optimization](#performance-optimization)
- [Error Handling](#error-handling)

## 📖 Basic Reading

### Reading Shapes Only

```csharp
using IRI.Maptor.Sta.ShapefileFormat;

// Asynchronous reading
var shapes = await Shapefile.ReadShapesAsync("data.shp");

// Synchronous reading
var shapes = Shapefile.ReadShapes("data.shp");

// With specific SRID
var shapes = await Shapefile.ReadShapesAsync("data.shp", defaultSrid: 4326);
```

### Processing Geometries

```csharp
var shapes = await Shapefile.ReadShapesAsync("data.shp");

foreach (var shape in shapes)
{
    // Get geometry as WKT
    var wkt = shape.AsSqlServerWkt();
    Console.WriteLine($"WKT: {wkt}");
    
    // Get bounding box
    var bbox = shape.MinimumBoundingBox;
    Console.WriteLine($"Bounds: {bbox.XMin}, {bbox.YMin}, {bbox.XMax}, {bbox.YMax}");
    
    // Get shape type
    Console.WriteLine($"Type: {shape.Type}");
    
    // Get SRID
    Console.WriteLine($"SRID: {shape.Srid}");
}
```

### Reading File Header

```csharp
// Get shapefile header information
var header = Shapefile.GetFileHeader("data.shp");

Console.WriteLine($"Shape Type: {header.ShapeType}");
Console.WriteLine($"File Length: {header.FileLength}");
Console.WriteLine($"Version: {header.Version}");
Console.WriteLine($"Bounds: {header.XMin}, {header.YMin}, {header.XMax}, {header.YMax}");
```

## 📊 Reading with Attributes

### Basic Feature Reading

```csharp
// Read as features with attributes
var features = await Shapefile.ReadAsFeatureAsync("data.shp");

foreach (var feature in features)
{
    Console.WriteLine($"Geometry: {feature.TheGeometry}");
    Console.WriteLine($"Attributes: {feature.Attributes.Count} fields");
    
    // Access specific attributes
    foreach (var attr in feature.Attributes)
    {
        Console.WriteLine($"  {attr.Key}: {attr.Value}");
    }
}
```

### Reading with Encoding

```csharp
// Read with specific encoding
var features = await Shapefile.ReadAsFeatureAsync(
    "data.shp",
    dataEncoding: Encoding.UTF8,
    headerEncoding: Encoding.UTF8,
    correctFarsiCharacters: true
);
```

### Reading with Coordinate Transformation

```csharp
// Read and transform coordinates
var targetSrs = SridHelper.AsSrsBase(3857); // Web Mercator

var features = await Shapefile.ReadAsFeatureAsync(
    "data.shp",
    dataEncoding: Encoding.UTF8,
    targetSrs: targetSrs
);
```

## 🎯 Custom Object Mapping

### Simple Object Mapping

```csharp
public class City
{
    public string Name { get; set; }
    public int Population { get; set; }
    public Point Location { get; set; }
}

// Map to custom objects
var cities = await Shapefile.ReadAsync("cities.shp", 
    (attributes, geometry) => new City
    {
        Name = attributes["NAME"]?.ToString() ?? "",
        Population = Convert.ToInt32(attributes["POPULATION"] ?? 0),
        Location = geometry.AsGeometry()
    });

foreach (var city in cities)
{
    Console.WriteLine($"{city.Name}: {city.Population} people at {city.Location}");
}
```

### Complex Object Mapping

```csharp
public class Road
{
    public string Name { get; set; }
    public string Type { get; set; }
    public double Length { get; set; }
    public bool IsToll { get; set; }
    public Polyline Geometry { get; set; }
}

var roads = await Shapefile.ReadAsync("roads.shp",
    (attributes, geometry) => new Road
    {
        Name = attributes["ROAD_NAME"]?.ToString() ?? "",
        Type = attributes["ROAD_TYPE"]?.ToString() ?? "",
        Length = Convert.ToDouble(attributes["LENGTH"] ?? 0.0),
        IsToll = Convert.ToBoolean(attributes["IS_TOLL"] ?? false),
        Geometry = geometry.AsGeometry() as Polyline
    });
```

### Null-Safe Mapping

```csharp
var features = await Shapefile.ReadAsync("data.shp",
    (attributes, geometry) => new
    {
        Id = attributes.GetValueOrDefault("ID", 0),
        Name = attributes.GetValueOrDefault("NAME", "Unknown")?.ToString(),
        Value = Convert.ToDouble(attributes.GetValueOrDefault("VALUE", 0.0)),
        Geometry = geometry.AsGeometry()
    });
```

## ✍️ Writing Shapefiles

### Basic Shape Writing

```csharp
// Create points
var points = new List<EsriPoint>
{
    new EsriPoint { X = 10.0, Y = 20.0, Srid = 4326 },
    new EsriPoint { X = 15.0, Y = 25.0, Srid = 4326 },
    new EsriPoint { X = 20.0, Y = 30.0, Srid = 4326 }
};

// Save shapes
Shapefile.Save("output.shp", points, createDbf: true, overwrite: true);
```

### Writing Different Geometry Types

```csharp
// Create polylines
var polylines = new List<EsriPolyline>
{
    new EsriPolyline
    {
        Parts = new List<int> { 0 },
        Points = new List<EsriPoint>
        {
            new EsriPoint { X = 0, Y = 0, Srid = 4326 },
            new EsriPoint { X = 10, Y = 10, Srid = 4326 },
            new EsriPoint { X = 20, Y = 20, Srid = 4326 }
        },
        Srid = 4326
    }
};

Shapefile.Save("roads.shp", polylines, createDbf: true, overwrite: true);
```

### Writing with Custom SRID

```csharp
var srs = SridHelper.AsSrsBase(3857); // Web Mercator

Shapefile.Save("output.shp", points, createDbf: true, overwrite: true, srs: srs);
```

## 📝 Writing with Attributes

### Writing Features

```csharp
var features = new List<Feature<Point>>
{
    new Feature<Point>
    {
        TheGeometry = new Point(10.0, 20.0),
        Attributes = new Dictionary<string, object>
        {
            ["NAME"] = "City A",
            ["POPULATION"] = 100000,
            ["COUNTRY"] = "USA"
        }
    },
    new Feature<Point>
    {
        TheGeometry = new Point(15.0, 25.0),
        Attributes = new Dictionary<string, object>
        {
            ["NAME"] = "City B",
            ["POPULATION"] = 50000,
            ["COUNTRY"] = "USA"
        }
    }
};

var srs = SridHelper.AsSrsBase(4326);
Shapefile.SaveAsShapefile("cities.shp", features, srs: srs);
```

### Writing from GeoJSON

```csharp
var geoJsonFeatures = new List<GeoJsonFeature>
{
    new GeoJsonFeature
    {
        Geometry = new GeoJsonPoint { Coordinates = new[] { 10.0, 20.0 } },
        Properties = new Dictionary<string, object>
        {
            ["name"] = "Point 1",
            ["value"] = 100
        }
    }
};

Shapefile.SaveAsShapefile("points.shp", geoJsonFeatures, isLongitudeFirst: true);
```

### Writing with Custom Mapping

```csharp
public class CustomData
{
    public string Name { get; set; }
    public double Value { get; set; }
    public Point Location { get; set; }
}

var data = new List<CustomData>
{
    new CustomData { Name = "Item 1", Value = 100.0, Location = new Point(10, 20) },
    new CustomData { Name = "Item 2", Value = 200.0, Location = new Point(15, 25) }
};

// Define attribute mappings
var attributeMappings = new List<ObjectToDbfTypeMap<CustomData>>
{
    new ObjectToDbfTypeMap<CustomData>
    {
        FieldName = "NAME",
        FieldType = DbfFieldType.Character,
        FieldLength = 50,
        MapFunction = d => d.Name
    },
    new ObjectToDbfTypeMap<CustomData>
    {
        FieldName = "VALUE",
        FieldType = DbfFieldType.Numeric,
        FieldLength = 10,
        FieldDecimal = 2,
        MapFunction = d => d.Value
    }
};

Shapefile.Save("custom.shp", data, 
    d => d.Location.AsEsriShape(4326),
    attributeMappings,
    Encoding.UTF8,
    SridHelper.AsSrsBase(4326));
```

## 🗺️ Coordinate System Support

### Reading Coordinate System

```csharp
// Get coordinate system from PRJ file
var srs = Shapefile.TryGetSrs("data.shp");
if (srs != null)
{
    Console.WriteLine($"Projection: {srs.Title}");
    Console.WriteLine($"SRID: {srs.Srid}");
    Console.WriteLine($"Type: {srs.Type}");
}
```

### Coordinate Transformation

```csharp
// Read and transform coordinates
var sourceSrs = Shapefile.TryGetSrs("input.shp");
var targetSrs = SridHelper.AsSrsBase(3857); // Web Mercator

var projectedFeatures = await Shapefile.ReadAsFeatureAsync(
    "input.shp",
    dataEncoding: Encoding.UTF8,
    targetSrs: targetSrs
);

// Or project existing data
var projectedShapes = Shapefile.Project("input.shp", targetSrs);
```

### Saving with Projection

```csharp
var srs = SridHelper.AsSrsBase(4326); // WGS84

// Save with projection file
Shapefile.Save("output.shp", shapes, createDbf: true, overwrite: true, srs: srs);

// Or save projection separately
Shapefile.SaveAsPrj("output.shp", srs, overwrite: true);
```

## 🌐 International Character Support

### Reading with Encoding

```csharp
// Read with specific encoding
var features = await Shapefile.ReadAsFeatureAsync(
    "international.shp",
    dataEncoding: Encoding.GetEncoding(1256), // Arabic/Persian
    correctFarsiCharacters: true
);
```

### Writing with Encoding

```csharp
// Write with specific encoding
var features = new List<Feature<Point>> { /* your features */ };

Shapefile.SaveAsShapefile("output.shp", features, 
    srs: SridHelper.AsSrsBase(4326));

// Write DBF with specific encoding
DbfFile.Write("output.dbf", features.Select(f => f.Attributes).ToList(), 
    Encoding.GetEncoding(1256), overwrite: true);
```

### Character Correction

```csharp
// Automatic Farsi character correction
var features = await Shapefile.ReadAsFeatureAsync(
    "persian_data.shp",
    correctFarsiCharacters: true, // Converts Arabic to Farsi characters
    dataEncoding: Encoding.GetEncoding(1256)
);
```

## 🔍 Spatial Indexing

### Creating Spatial Index

```csharp
// Create spatial index for fast queries
await Shapefile.CreateIndex("large_dataset.shp");
```

### Querying by Bounding Box

```csharp
// Query by bounding box
var boundingBox = new BoundingBox(10, 20, 15, 25);
var results = await Shapefile.Read("large_dataset.shp", boundingBox);

Console.WriteLine($"Found {results.Count} features in bounding box");
```

### Spatial Query Performance

```csharp
// For large files, create index first
await Shapefile.CreateIndex("large_file.shp");

// Then use spatial queries
var bbox = new BoundingBox(minX, minY, maxX, maxY);
var features = await Shapefile.Read("large_file.shp", bbox);
```

## ⚡ Performance Optimization

### Async Operations

```csharp
// Use async methods for better performance
var shapes = await Shapefile.ReadShapesAsync("large_file.shp");

// Process in batches
const int batchSize = 1000;
for (int i = 0; i < shapes.Count; i += batchSize)
{
    var batch = shapes.Skip(i).Take(batchSize);
    await ProcessBatch(batch);
}
```

### Memory Management

```csharp
// Use streaming for large files
using (var reader = new ShpReader("large_file.shp"))
{
    while (reader.HasMore())
    {
        var shape = reader.ReadNext();
        ProcessShape(shape);
    }
}
```

### Encoding Optimization

```csharp
// Specify encoding explicitly to avoid detection overhead
var features = await Shapefile.ReadAsFeatureAsync(
    "file.shp",
    dataEncoding: Encoding.UTF8 // Specify encoding explicitly
);
```

## 🚨 Error Handling

### Basic Error Handling

```csharp
try
{
    var shapes = await Shapefile.ReadShapesAsync("data.shp");
    // Process shapes
}
catch (FileNotFoundException)
{
    Console.WriteLine("Shapefile not found");
}
catch (Exception ex)
{
    Console.WriteLine($"Error reading shapefile: {ex.Message}");
}
```

### Validation

```csharp
// Check if all required files exist
if (Shapefile.CheckAllNeededFilesExists("data.shp"))
{
    var shapes = await Shapefile.ReadShapesAsync("data.shp");
}
else
{
    Console.WriteLine("Required shapefile components are missing");
}
```

### Robust Reading

```csharp
public async Task<List<Feature<Point>>> ReadShapefileSafely(string fileName)
{
    try
    {
        // Validate file exists
        if (!File.Exists(fileName))
            throw new FileNotFoundException($"Shapefile not found: {fileName}");

        // Check all components exist
        if (!Shapefile.CheckAllNeededFilesExists(fileName))
            throw new InvalidOperationException("Incomplete shapefile");

        // Read with error handling
        var features = await Shapefile.ReadAsFeatureAsync(fileName);
        return features;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error reading {fileName}: {ex.Message}");
        return new List<Feature<Point>>();
    }
}
```

## 📚 Next Steps

- **Explore [Examples](Examples.md)** for more code samples
- **Check [API Reference](API-Reference.md)** for detailed method documentation
- **Learn about [Coordinate Systems](Coordinate-Systems.md)** for advanced projections
- **Read [Troubleshooting](Troubleshooting.md)** for common issues

---

*Last updated: December 2024*
