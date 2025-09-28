# Internationalization

## Overview

The IRI.Maptor.Sta.ShapefileFormat library provides comprehensive support for international character sets and encoding, ensuring proper handling of spatial data from around the world.

## Character Encoding Support

### Supported Encodings
- UTF-8
- UTF-16
- Windows-1252 (CP1252)
- ISO-8859-1 (Latin-1)
- Windows-1251 (Cyrillic)
- Windows-1256 (Arabic)
- Shift_JIS (Japanese)
- GB2312 (Chinese)
- And many more...

## Working with CPG Files

### Reading with Encoding Information
```csharp
// Read shapefile with encoding from CPG file
var shapes = await Shapefile.ReadShapesWithAttributesAsync("file.shp", "file.dbf", "file.cpg");

// The library automatically detects encoding from CPG file
foreach (var shape in shapes)
{
    foreach (var attribute in shape.Attributes)
    {
        Console.WriteLine($"{attribute.Key}: {attribute.Value}");
    }
}
```

### Creating CPG Files
```csharp
// Create shapefile with specific encoding
var shapes = new List<ShapefileShapeWithAttributes>();
// Add your shapes with international data...

// Write with UTF-8 encoding
await Shapefile.WriteShapesWithAttributesAsync(shapes, "output.shp", "output.dbf", "output.cpg", Encoding.UTF8);
```

## Encoding Detection

### Automatic Detection
```csharp
// The library automatically detects encoding from:
// 1. CPG file (if present)
// 2. DBF file header
// 3. Content analysis

var shapes = await Shapefile.ReadShapesWithAttributesAsync("international_data.shp");
// Encoding is automatically detected and applied
```

### Manual Encoding Specification
```csharp
// Specify encoding manually
var encoding = Encoding.GetEncoding("windows-1251"); // Cyrillic
var shapes = await Shapefile.ReadShapesWithAttributesAsync("file.shp", "file.dbf", encoding: encoding);
```

## Working with Different Languages

### Arabic Text
```csharp
// Ensure proper RTL text handling
var arabicShapes = await Shapefile.ReadShapesWithAttributesAsync("arabic_data.shp");
// Text is properly decoded and can be displayed in Arabic
```

### Chinese Text
```csharp
// Handle Chinese characters
var chineseShapes = await Shapefile.ReadShapesWithAttributesAsync("chinese_data.shp");
// Characters are properly decoded using GB2312 or UTF-8
```

### Cyrillic Text
```csharp
// Handle Cyrillic characters
var russianShapes = await Shapefile.ReadShapesWithAttributesAsync("russian_data.shp");
// Text is properly decoded using Windows-1251 or UTF-8
```

## Database Field Handling

### Field Name Encoding
```csharp
// Field names can contain international characters
var shapes = await Shapefile.ReadShapesWithAttributesAsync("file.shp");

// Access fields with international names
var cityName = shape.GetAttribute<string>("城市名称"); // Chinese
var cityNameAr = shape.GetAttribute<string>("اسم_المدينة"); // Arabic
```

### Field Value Encoding
```csharp
// Field values are properly encoded/decoded
foreach (var shape in shapes)
{
    var name = shape.GetAttribute<string>("Name");
    var description = shape.GetAttribute<string>("Description");
    
    // Values are properly decoded according to the detected encoding
    Console.WriteLine($"Name: {name}");
    Console.WriteLine($"Description: {description}");
}
```

## Best Practices

### Encoding Registration
```csharp
// Register additional encodings if needed
Encoding.RegisterProvider(CodePagesEncodingProvider.Instance);

// Now you can use Windows-specific encodings
var encoding = Encoding.GetEncoding("windows-1252");
```

### Validation
```csharp
// Validate encoding before processing
try
{
    var shapes = await Shapefile.ReadShapesWithAttributesAsync("file.shp");
    Console.WriteLine("File read successfully with detected encoding");
}
catch (EncodingException ex)
{
    Console.WriteLine($"Encoding error: {ex.Message}");
    Console.WriteLine($"Suggested encoding: {ex.SuggestedEncoding}");
}
```

### Performance Considerations
```csharp
// For large files with international data, use streaming
await foreach (var shape in Shapefile.ReadShapesWithAttributesStreamAsync("large_international_file.shp"))
{
    // Process each shape individually
    ProcessInternationalShape(shape);
}
```

## Troubleshooting

### Common Encoding Issues

**Issue**: Garbled text in attribute values
- Check if CPG file exists and contains correct encoding name
- Verify that the source data was saved with the expected encoding

**Issue**: Field names not recognized
- Ensure field names in DBF file are properly encoded
- Check if field names contain special characters

**Issue**: Performance degradation with international data
- Use streaming APIs for large files
- Consider encoding-specific optimizations

### Debugging Encoding
```csharp
// Get encoding information
var shapefileInfo = await Shapefile.GetShapefileInfoAsync("file.shp");
Console.WriteLine($"Detected encoding: {shapefileInfo.Encoding.EncodingName}");
Console.WriteLine($"CPG file present: {shapefileInfo.HasCpgFile}");
Console.WriteLine($"DBF encoding: {shapefileInfo.DbfEncoding.EncodingName}");
```

---

*For more examples, see the [Examples](IRI.Maptor.Sta.ShapefileFormat-Examples) page*
