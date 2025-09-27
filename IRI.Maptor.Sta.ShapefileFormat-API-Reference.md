# API Reference

## Core Classes

### Shapefile
Main class for reading and writing shapefiles.

```csharp
public static class Shapefile
{
    // Reading methods
    public static Task<IEnumerable<ShapefileShape>> ReadShapesAsync(string shpPath);
    public static Task<IEnumerable<ShapefileShapeWithAttributes>> ReadShapesWithAttributesAsync(string shpPath);
    public static IAsyncEnumerable<ShapefileShape> ReadShapesStreamAsync(string shpPath);
    
    // Writing methods
    public static Task WriteShapesAsync(IEnumerable<ShapefileShape> shapes, string shpPath);
    public static Task WriteShapesWithAttributesAsync(IEnumerable<ShapefileShapeWithAttributes> shapes, string shpPath);
}
```

### ShapefileShape
Base class for all shapefile geometries.

```csharp
public abstract class ShapefileShape
{
    public int RecordNumber { get; }
    public ShapeType ShapeType { get; }
    public BoundingBox BoundingBox { get; }
    
    // Geometry conversion methods
    public string AsSqlServerWkt();
    public string AsWkt();
    public byte[] AsWkb();
    public string AsGeoJson();
}
```

### Geometry Types

#### PointShape
```csharp
public class PointShape : ShapefileShape
{
    public double X { get; }
    public double Y { get; }
    public double? M { get; }  // Measure value
    public double? Z { get; }  // Z coordinate
}
```

#### PolylineShape
```csharp
public class PolylineShape : ShapefileShape
{
    public IReadOnlyList<Point[]> Parts { get; }
    public int PartCount { get; }
    public int PointCount { get; }
}
```

#### PolygonShape
```csharp
public class PolygonShape : ShapefileShape
{
    public IReadOnlyList<Point[]> Rings { get; }
    public int RingCount { get; }
    public int PointCount { get; }
}
```

## Attribute Handling

### ShapefileShapeWithAttributes
```csharp
public class ShapefileShapeWithAttributes : ShapefileShape
{
    public IReadOnlyDictionary<string, object> Attributes { get; }
    public T GetAttribute<T>(string fieldName);
    public void SetAttribute(string fieldName, object value);
}
```

## Coordinate Systems

### CoordinateSystem
```csharp
public class CoordinateSystem
{
    public string Name { get; }
    public string Wkt { get; }
    public int EpsgCode { get; }
    
    public static CoordinateSystem FromPrjFile(string prjPath);
    public static CoordinateSystem FromEpsgCode(int epsgCode);
}
```

## Enumerations

### ShapeType
```csharp
public enum ShapeType
{
    NullShape = 0,
    Point = 1,
    Polyline = 3,
    Polygon = 5,
    Multipoint = 8,
    PointZ = 11,
    PolylineZ = 13,
    PolygonZ = 15,
    MultipointZ = 18,
    PointM = 21,
    PolylineM = 23,
    PolygonM = 25,
    MultipointM = 28
}
```

## Exceptions

### ShapefileException
```csharp
public class ShapefileException : Exception
{
    public string FilePath { get; }
    public int? RecordNumber { get; }
}
```

### InvalidShapefileException
```csharp
public class InvalidShapefileException : ShapefileException
{
    public string ValidationMessage { get; }
}
```

## Utility Classes

### BoundingBox
```csharp
public struct BoundingBox
{
    public double MinX { get; }
    public double MinY { get; }
    public double MaxX { get; }
    public double MaxY { get; }
    public double MinZ { get; }
    public double MaxZ { get; }
    public double MinM { get; }
    public double MaxM { get; }
}
```

---

*For more detailed examples, see the [Examples](IRI.Maptor.Sta.ShapefileFormat-Examples) page*
