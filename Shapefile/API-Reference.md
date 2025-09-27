# API Reference

Complete reference documentation for the IRI.Maptor.Sta.ShapefileFormat library.

## 📚 Table of Contents

- [Core Classes](#core-classes)
- [Reading Methods](#reading-methods)
- [Writing Methods](#writing-methods)
- [Coordinate System Methods](#coordinate-system-methods)
- [Utility Methods](#utility-methods)
- [Data Types](#data-types)
- [Extensions](#extensions)

## 🏗️ Core Classes

### Shapefile

The main static class providing shapefile operations.

```csharp
public static class Shapefile
```

## 📖 Reading Methods

### ReadShapesAsync

Reads shapes from a shapefile asynchronously.

```csharp
public static Task<IEsriShapeCollection> ReadShapesAsync(
    string fileName, 
    int? defaultSrid = null
)
```

**Parameters:**
- `fileName` (string): Path to the .shp file
- `defaultSrid` (int?, optional): Default SRID if PRJ file is not found

**Returns:** `Task<IEsriShapeCollection>` - Collection of ESRI shapes

**Example:**
```csharp
var shapes = await Shapefile.ReadShapesAsync("data.shp", 4326);
```

### ReadShapes

Reads shapes from a shapefile synchronously.

```csharp
public static IEsriShapeCollection ReadShapes(
    string shpFileName, 
    int? defaultSrid = null
)
```

**Parameters:**
- `shpFileName` (string): Path to the .shp file
- `defaultSrid` (int?, optional): Default SRID if PRJ file is not found

**Returns:** `IEsriShapeCollection` - Collection of ESRI shapes

### ReadAsFeatureAsync

Reads shapefile as features with attributes asynchronously.

```csharp
public static async Task<List<Feature<Point>>> ReadAsFeatureAsync(
    string shpFileName, 
    Encoding dataEncoding, 
    SrsBase targetSrs = null, 
    Encoding headerEncoding = null, 
    bool correctFarsiCharacters = true, 
    string label = null
)
```

**Parameters:**
- `shpFileName` (string): Path to the .shp file
- `dataEncoding` (Encoding): Character encoding for data
- `targetSrs` (SrsBase, optional): Target coordinate system
- `headerEncoding` (Encoding, optional): Character encoding for headers
- `correctFarsiCharacters` (bool): Whether to correct Farsi characters
- `label` (string, optional): Label attribute name

**Returns:** `Task<List<Feature<Point>>>` - List of features with attributes

### ReadAsFeature

Reads shapefile as features with attributes synchronously.

```csharp
public static List<Feature<Point>> ReadAsFeature(
    string shpFileName, 
    int? defaultSrid = null, 
    bool correctFarsiCharacters = true, 
    Encoding dataEncoding = null, 
    Encoding headerEncoding = null
)
```

### ReadAsync

Reads shapefile with custom object mapping asynchronously.

```csharp
public static Task<List<T>> ReadAsync<T>(
    string shpFileName, 
    Func<Dictionary<string, object>, IEsriShape, T> mapFunc, 
    bool correctFarsiCharacters = true, 
    Encoding dataEncoding = null, 
    int? defaultSrid = null, 
    Encoding headerEncoding = null
)
```

**Parameters:**
- `shpFileName` (string): Path to the .shp file
- `mapFunc` (Func<Dictionary<string, object>, IEsriShape, T>): Mapping function
- `correctFarsiCharacters` (bool): Whether to correct Farsi characters
- `dataEncoding` (Encoding, optional): Character encoding for data
- `defaultSrid` (int?, optional): Default SRID
- `headerEncoding` (Encoding, optional): Character encoding for headers

**Returns:** `Task<List<T>>` - List of mapped objects

### Read

Reads shapefile with custom object mapping synchronously.

```csharp
public static List<T> Read<T>(
    string shpFileName, 
    Func<Dictionary<string, object>, IEsriShape, T> mapFunc, 
    bool correctFarsiCharacters = true, 
    Encoding dataEncoding = null, 
    int? defaultSrid = null, 
    Encoding headerEncoding = null
)
```

### GetFileHeader

Gets shapefile header information.

```csharp
public static MainFileHeader GetFileHeader(string shpFileName)
```

**Parameters:**
- `shpFileName` (string): Path to the .shp file

**Returns:** `MainFileHeader` - Shapefile header information

## ✍️ Writing Methods

### Save

Saves shapes to a shapefile.

```csharp
public static void Save(
    string shpFileName, 
    IEnumerable<IEsriShape> shapes, 
    bool createDbf = false, 
    bool overwrite = false, 
    SrsBase srs = null
)
```

**Parameters:**
- `shpFileName` (string): Output file path
- `shapes` (IEnumerable<IEsriShape>): Collection of shapes to save
- `createDbf` (bool): Whether to create empty DBF file
- `overwrite` (bool): Whether to overwrite existing files
- `srs` (SrsBase, optional): Coordinate system

### SaveAsShapefile

Saves data as shapefile with custom mapping.

```csharp
public static void SaveAsShapefile<T>(
    string shpFileName, 
    IEnumerable<T> data, 
    Func<T, IEsriShape> map, 
    bool createEmptyDbf, 
    SrsBase srs, 
    bool overwrite = false
)
```

**Parameters:**
- `shpFileName` (string): Output file path
- `data` (IEnumerable<T>): Data to save
- `map` (Func<T, IEsriShape>): Geometry mapping function
- `createEmptyDbf` (bool): Whether to create empty DBF file
- `srs` (SrsBase): Coordinate system
- `overwrite` (bool): Whether to overwrite existing files

### SaveAsShapefile (GeoJSON)

Saves GeoJSON features as shapefile.

```csharp
public static void SaveAsShapefile(
    string shpFileName, 
    IEnumerable<GeoJsonFeature> features, 
    bool isLongitudeFirst = true, 
    SrsBase srs = null
)
```

### SaveAsShapefile (Features)

Saves features as shapefile.

```csharp
public static void SaveAsShapefile<T>(
    string shpFileName, 
    IEnumerable<Feature<T>> features, 
    SrsBase srs = null
) where T : IPoint, new()
```

### Save (with Attributes)

Saves data with custom attribute mapping.

```csharp
public static void Save<T>(
    string shpFileName,
    IEnumerable<T> values,
    Func<T, IEsriShape> geometryMap,
    List<ObjectToDbfTypeMap<T>> attributeMappings,
    Encoding encoding,
    SrsBase srs,
    bool overwrite = false
)
```

### SaveAsPrj

Saves coordinate system as PRJ file.

```csharp
public static void SaveAsPrj(string shpFileName, SrsBase srs, bool overwrite)
```

## 🗺️ Coordinate System Methods

### TryGetSrs

Gets coordinate system from PRJ file.

```csharp
public static SrsBase TryGetSrs(string shpFileName)
```

**Parameters:**
- `shpFileName` (string): Path to the .shp file

**Returns:** `SrsBase` - Coordinate system or null if not found

### TryReadPrjFile

Reads PRJ file.

```csharp
public static EsriPrjFile TryReadPrjFile(string shpFileName)
```

### Project

Projects shapes to different coordinate system.

```csharp
public static List<IEsriShape> Project(string shpFileName, SrsBase targetSrs)
public static List<IEsriShape> Project(List<IEsriShape> values, SrsBase sourceSrs, SrsBase targetSrs)
public static List<IEsriShape> Project(List<IEsriShape> values, string sourceEsriWktPrj, string targetEsriWktPrj)
```

### ProjectAsync

Projects shapes asynchronously.

```csharp
public static Task<List<IEsriShape>> ProjectAsync(string shpFileName, SrsBase targetSrs)
```

### ProjectAndSaveAsShapefile

Projects and saves as new shapefile.

```csharp
public static void ProjectAndSaveAsShapefile(
    string sourceShapefileName, 
    string targetShapefileName, 
    SrsBase targetSrs, 
    bool overwrite = false
)
```

## 🔧 Utility Methods

### CheckAllNeededFilesExists

Checks if all required shapefile components exist.

```csharp
public static bool CheckAllNeededFilesExists(
    string fileName, 
    bool checkPrjFileExist = false
)
```

**Parameters:**
- `fileName` (string): Path to the .shp file
- `checkPrjFileExist` (bool): Whether to check for PRJ file

**Returns:** `bool` - True if all required files exist

### GetShxFileName

Gets corresponding SHX file name.

```csharp
public static string GetShxFileName(string shpFileName)
```

### GetDbfFileName

Gets corresponding DBF file name.

```csharp
public static string GetDbfFileName(string shpFileName)
```

### GetPrjFileName

Gets corresponding PRJ file name.

```csharp
public static string GetPrjFileName(string shpFileName)
```

### GetCpgFileName

Gets corresponding CPG file name.

```csharp
public static string GetCpgFileName(string shpFileName)
```

### GetIndexFileName

Gets corresponding index file name.

```csharp
public static string GetIndexFileName(string shpFileName)
```

### CalculateBoundingBox

Calculates combined bounding box from headers.

```csharp
public static BoundingBox CalculateBoundingBox(MainFileHeader header, params MainFileHeader[] headers)
public static BoundingBox CalculateBoundingBox(MainFileHeader[] headers)
```

## 🔍 Spatial Indexing Methods

### CreateIndex

Creates spatial index for fast queries.

```csharp
public static async Task CreateIndex(string shpFileName)
```

### Read (with Bounding Box)

Reads shapes within bounding box using spatial index.

```csharp
public static async Task<IEsriShapeCollection> Read(string shpFileName, BoundingBox boundingBox)
```

**Parameters:**
- `shpFileName` (string): Path to the .shp file
- `boundingBox` (BoundingBox): Spatial query bounds

**Returns:** `Task<IEsriShapeCollection>` - Shapes within bounds

## 📊 Data Types

### IEsriShape

Base interface for all ESRI shape types.

```csharp
public interface IEsriShape
{
    EsriShapeType Type { get; }
    int Srid { get; set; }
    BoundingBox MinimumBoundingBox { get; }
    int ContentLength { get; }
    byte[] WriteContentsToByte();
    string AsSqlServerWkt();
}
```

### IEsriShapeCollection

Collection interface for ESRI shapes.

```csharp
public interface IEsriShapeCollection : IEnumerable<IEsriShape>
{
    int Count { get; }
    IEsriShape this[int index] { get; }
}
```

### EsriShapeType

Enumeration of supported shape types.

```csharp
public enum EsriShapeType
{
    NullShape = 0,
    EsriPoint = 1,
    EsriPolyLine = 3,
    EsriPolygon = 5,
    EsriMultiPoint = 8,
    EsriPointZ = 11,
    EsriPolyLineZ = 13,
    EsriPolygonZ = 15,
    EsriMultiPointZ = 18,
    EsriPointM = 21,
    EsriPolyLineM = 23,
    EsriPolygonM = 25,
    EsriMultiPointM = 28,
    EsriMultiPatch = 31
}
```

### MainFileHeader

Shapefile header information.

```csharp
public class MainFileHeader
{
    public int FileCode { get; }
    public int FileLength { get; }
    public int Version { get; }
    public EsriShapeType ShapeType { get; }
    public double XMin { get; }
    public double YMin { get; }
    public double XMax { get; }
    public double YMax { get; }
    public double ZMin { get; }
    public double ZMax { get; }
    public double MMin { get; }
    public double MMax { get; }
}
```

### Feature<T>

Generic feature class with geometry and attributes.

```csharp
public class Feature<T> where T : IPoint, new()
{
    public T TheGeometry { get; set; }
    public Dictionary<string, object> Attributes { get; set; }
    public string LabelAttribute { get; set; }
}
```

### BoundingBox

Spatial bounding box.

```csharp
public class BoundingBox
{
    public double XMin { get; }
    public double YMin { get; }
    public double XMax { get; }
    public double YMax { get; }
    
    public bool Intersects(BoundingBox other);
    public bool Contains(Point point);
}
```

## 🔗 Extensions

### Geometry Extensions

```csharp
public static class GeometryExtensions
{
    public static string AsSqlServerWkt(this IEsriShape shape);
    public static T AsGeometry<T>(this IEsriShape shape) where T : class;
    public static IEsriShape AsEsriShape(this IGeometry geometry, int srid = 0);
}
```

### FeatureSet Extensions

```csharp
public static class FeatureSetExtensions
{
    public static void SaveAsShapefile(this FeatureSet<Point> featureSet, 
        string shpFileName, Encoding encoding, SrsBase srs, bool overwrite = false);
    public static void SaveAsGeoJson(this FeatureSet<Point> featureSet, 
        string geoJsonFileName, bool isLongitudeFirst);
}
```

### Coordinate System Extensions

```csharp
public static class CoordinateSystemExtensions
{
    public static EsriPrjFile AsEsriPrj(this SrsBase mapProjection);
}
```

## 📝 Examples

### Basic Reading

```csharp
var shapes = await Shapefile.ReadShapesAsync("data.shp");
foreach (var shape in shapes)
{
    Console.WriteLine(shape.AsSqlServerWkt());
}
```

### Custom Mapping

```csharp
var cities = await Shapefile.ReadAsync("cities.shp", 
    (attributes, geometry) => new City
    {
        Name = attributes["NAME"].ToString(),
        Population = Convert.ToInt32(attributes["POPULATION"]),
        Location = geometry.AsGeometry()
    });
```

### Writing with Attributes

```csharp
var features = new List<Feature<Point>>
{
    new Feature<Point>
    {
        TheGeometry = new Point(10, 20),
        Attributes = new Dictionary<string, object>
        {
            ["NAME"] = "City A",
            ["POPULATION"] = 100000
        }
    }
};

Shapefile.SaveAsShapefile("cities.shp", features, SridHelper.AsSrsBase(4326));
```

---

*Last updated: December 2024*
