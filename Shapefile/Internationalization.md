# Internationalization & Encoding

This guide covers international character support, encoding handling, and character correction features in the IRI.Maptor.Sta.ShapefileFormat library.

## 📚 Table of Contents

- [Supported Encodings](#supported-encodings)
- [Character Correction](#character-correction)
- [Code Page Detection](#code-page-detection)
- [Reading with Encoding](#reading-with-encoding)
- [Writing with Encoding](#writing-with-encoding)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)

## 🌐 Supported Encodings

### Standard Encodings

| Encoding | Description | Use Case |
|----------|-------------|----------|
| **UTF-8** | Full Unicode support | International data, modern applications |
| **Windows-1256** | Arabic/Persian character sets | Middle Eastern data |
| **PersianDOS** | Legacy Persian encoding | Legacy Persian systems |
| **ASCII** | Basic Latin characters | English-only data |
| **Windows-1252** | Western European | European languages |

### Custom Encodings

The library supports any .NET encoding:

```csharp
// Custom encoding examples
var utf8 = Encoding.UTF8;
var arabic = Encoding.GetEncoding(1256);
var persian = Encoding.GetEncoding("windows-1256");
var custom = Encoding.GetEncoding("iso-8859-1");
```

## 🔤 Character Correction

### Farsi Character Correction

The library includes automatic character correction for Farsi/Persian text:

```csharp
// Enable Farsi character correction
var features = await Shapefile.ReadAsFeatureAsync(
    "persian_data.shp",
    correctFarsiCharacters: true,
    dataEncoding: Encoding.GetEncoding(1256)
);
```

### Supported Corrections

| Arabic Character | Farsi Character | Description |
|------------------|-----------------|-------------|
| ي | ی | Arabic Yeh to Farsi Yeh |
| ك | ک | Arabic Kaf to Farsi Kaf |
| ة | ه | Arabic Teh Marbuta to Farsi Heh |

### Character Correction Examples

```csharp
// Before correction: "كشور" (Arabic)
// After correction: "کشور" (Farsi)

var correctedText = "كشور".ArabicToFarsi(); // Returns "کشور"
```

## 🔍 Code Page Detection

### Automatic Detection

The library automatically detects encoding from `.cpg` files:

```csharp
// Library automatically detects encoding from .cpg file
var features = await Shapefile.ReadAsFeatureAsync("data.shp");
```

### CPG File Format

Create a `.cpg` file with the encoding name:

```
UTF-8
```

or

```
1256
```

### Manual Detection

```csharp
// Manually detect encoding
var detectedEncoding = DbfFile.TryDetectEncoding("data.dbf");
Console.WriteLine($"Detected encoding: {detectedEncoding.EncodingName}");
```

## 📖 Reading with Encoding

### Basic Reading with Encoding

```csharp
// Read with specific encoding
var features = await Shapefile.ReadAsFeatureAsync(
    "international.shp",
    dataEncoding: Encoding.GetEncoding(1256),
    headerEncoding: Encoding.UTF8,
    correctFarsiCharacters: true
);
```

### Reading Different Encodings

```csharp
// Arabic/Persian data
var arabicFeatures = await Shapefile.ReadAsFeatureAsync(
    "arabic_data.shp",
    dataEncoding: Encoding.GetEncoding(1256),
    correctFarsiCharacters: true
);

// Chinese data
var chineseFeatures = await Shapefile.ReadAsFeatureAsync(
    "chinese_data.shp",
    dataEncoding: Encoding.UTF8
);

// European data
var europeanFeatures = await Shapefile.ReadAsFeatureAsync(
    "european_data.shp",
    dataEncoding: Encoding.GetEncoding(1252)
);
```

### Reading with Custom Mapping

```csharp
// Custom mapping with encoding
var cities = await Shapefile.ReadAsync("cities.shp",
    (attributes, geometry) => new City
    {
        Name = attributes["NAME"]?.ToString() ?? "",
        NameEn = attributes["NAME_EN"]?.ToString() ?? "",
        NameAr = attributes["NAME_AR"]?.ToString() ?? "",
        Location = geometry.AsGeometry()
    },
    correctFarsiCharacters: true,
    dataEncoding: Encoding.GetEncoding(1256)
);
```

## ✍️ Writing with Encoding

### Basic Writing with Encoding

```csharp
// Write with specific encoding
var features = new List<Feature<Point>>
{
    new Feature<Point>
    {
        TheGeometry = new Point(10, 20),
        Attributes = new Dictionary<string, object>
        {
            ["NAME"] = "شهر تهران", // Persian text
            ["NAME_EN"] = "Tehran",
            ["POPULATION"] = 8000000
        }
    }
};

// Save with encoding
Shapefile.SaveAsShapefile("tehran.shp", features, SridHelper.AsSrsBase(4326));

// Write DBF with specific encoding
DbfFile.Write("tehran.dbf", 
    features.Select(f => f.Attributes).ToList(),
    Encoding.GetEncoding(1256), 
    overwrite: true);
```

### Writing Different Language Data

```csharp
// Persian data
var persianData = new List<Dictionary<string, object>>
{
    new Dictionary<string, object>
    {
        ["NAME"] = "تهران",
        ["PROVINCE"] = "تهران",
        ["POPULATION"] = 8000000
    }
};

DbfFile.Write("persian.dbf", persianData, Encoding.GetEncoding(1256));

// Arabic data
var arabicData = new List<Dictionary<string, object>>
{
    new Dictionary<string, object>
    {
        ["NAME"] = "الرياض",
        ["COUNTRY"] = "السعودية",
        ["POPULATION"] = 7000000
    }
};

DbfFile.Write("arabic.dbf", arabicData, Encoding.GetEncoding(1256));

// Chinese data
var chineseData = new List<Dictionary<string, object>>
{
    new Dictionary<string, object>
    {
        ["NAME"] = "北京",
        ["COUNTRY"] = "中国",
        ["POPULATION"] = 21000000
    }
};

DbfFile.Write("chinese.dbf", chineseData, Encoding.UTF8);
```

### Writing with Custom Field Mappings

```csharp
// Define field mappings for different languages
var attributeMappings = new List<ObjectToDbfTypeMap<City>>
{
    new ObjectToDbfTypeMap<City>
    {
        FieldName = "NAME_EN",
        FieldType = DbfFieldType.Character,
        FieldLength = 50,
        MapFunction = c => c.NameEn
    },
    new ObjectToDbfTypeMap<City>
    {
        FieldName = "NAME_AR",
        FieldType = DbfFieldType.Character,
        FieldLength = 50,
        MapFunction = c => c.NameAr
    },
    new ObjectToDbfTypeMap<City>
    {
        FieldName = "NAME_FA",
        FieldType = DbfFieldType.Character,
        FieldLength = 50,
        MapFunction = c => c.NameFa
    }
};

Shapefile.Save("multilingual.shp", cities, 
    c => c.Location.AsEsriShape(4326),
    attributeMappings,
    Encoding.UTF8,
    SridHelper.AsSrsBase(4326));
```

## 🎯 Best Practices

### Encoding Selection

```csharp
// Choose appropriate encoding based on data
public static Encoding GetEncodingForLanguage(string language)
{
    return language.ToLower() switch
    {
        "persian" or "farsi" => Encoding.GetEncoding(1256),
        "arabic" => Encoding.GetEncoding(1256),
        "chinese" or "japanese" or "korean" => Encoding.UTF8,
        "european" => Encoding.GetEncoding(1252),
        _ => Encoding.UTF8
    };
}
```

### Character Correction Strategy

```csharp
// Apply character correction based on language
public static bool ShouldCorrectCharacters(string language)
{
    return language.ToLower() switch
    {
        "persian" or "farsi" => true,
        "arabic" => false, // Keep Arabic as-is
        _ => false
    };
}
```

### Robust Reading

```csharp
public async Task<List<Feature<Point>>> ReadMultilingualShapefile(
    string fileName, 
    string language = "auto")
{
    try
    {
        // Auto-detect encoding if not specified
        var encoding = language == "auto" 
            ? DbfFile.TryDetectEncoding(fileName) 
            : GetEncodingForLanguage(language);

        // Apply character correction if needed
        var correctCharacters = ShouldCorrectCharacters(language);

        var features = await Shapefile.ReadAsFeatureAsync(
            fileName,
            dataEncoding: encoding,
            correctFarsiCharacters: correctCharacters
        );

        return features;
    }
    catch (Exception ex)
    {
        Console.WriteLine($"Error reading multilingual shapefile: {ex.Message}");
        return new List<Feature<Point>>();
    }
}
```

### Validation

```csharp
// Validate text encoding
public static bool IsValidText(string text, Encoding encoding)
{
    try
    {
        var bytes = encoding.GetBytes(text);
        var decoded = encoding.GetString(bytes);
        return text == decoded;
    }
    catch
    {
        return false;
    }
}
```

## 🚨 Troubleshooting

### Common Issues

#### Garbled Text

**Problem:** Text appears as question marks or squares.

**Solution:**
```csharp
// Try different encodings
var encodings = new[]
{
    Encoding.UTF8,
    Encoding.GetEncoding(1256),
    Encoding.GetEncoding(1252),
    Encoding.GetEncoding("iso-8859-1")
};

foreach (var encoding in encodings)
{
    try
    {
        var features = await Shapefile.ReadAsFeatureAsync(
            "data.shp",
            dataEncoding: encoding
        );
        // Check if text looks correct
        break;
    }
    catch
    {
        continue;
    }
}
```

#### Character Correction Not Working

**Problem:** Farsi characters not being corrected.

**Solution:**
```csharp
// Ensure correct encoding and correction flag
var features = await Shapefile.ReadAsFeatureAsync(
    "data.shp",
    dataEncoding: Encoding.GetEncoding(1256), // Must be 1256 for Farsi
    correctFarsiCharacters: true // Must be true
);
```

#### Encoding Detection Fails

**Problem:** Library can't detect encoding automatically.

**Solution:**
```csharp
// Create .cpg file manually
File.WriteAllText("data.cpg", "1256", Encoding.ASCII);

// Or specify encoding explicitly
var features = await Shapefile.ReadAsFeatureAsync(
    "data.shp",
    dataEncoding: Encoding.GetEncoding(1256)
);
```

### Debugging Encoding Issues

```csharp
// Debug encoding information
public static void DebugEncoding(string fileName)
{
    var cpgFile = Shapefile.GetCpgFileName(fileName);
    
    if (File.Exists(cpgFile))
    {
        var cpgContent = File.ReadAllText(cpgFile);
        Console.WriteLine($"CPG file content: {cpgContent}");
    }
    
    var detectedEncoding = DbfFile.TryDetectEncoding(fileName);
    Console.WriteLine($"Detected encoding: {detectedEncoding.EncodingName}");
    
    // Test with different encodings
    var testEncodings = new[] { "UTF-8", "1256", "1252", "ASCII" };
    foreach (var encodingName in testEncodings)
    {
        try
        {
            var encoding = Encoding.GetEncoding(encodingName);
            Console.WriteLine($"Testing {encodingName}: {encoding.EncodingName}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error with {encodingName}: {ex.Message}");
        }
    }
}
```

### Performance Considerations

```csharp
// Cache encoding to avoid repeated detection
private static readonly Dictionary<string, Encoding> _encodingCache = new();

public static Encoding GetCachedEncoding(string fileName)
{
    if (!_encodingCache.TryGetValue(fileName, out var encoding))
    {
        encoding = DbfFile.TryDetectEncoding(fileName);
        _encodingCache[fileName] = encoding;
    }
    return encoding;
}
```

## 📚 Examples

### Complete Multilingual Example

```csharp
public class MultilingualShapefileProcessor
{
    public async Task ProcessMultilingualData(string fileName)
    {
        // Read with auto-detection
        var features = await Shapefile.ReadAsFeatureAsync(fileName);
        
        // Process each feature
        foreach (var feature in features)
        {
            var name = feature.Attributes.GetValueOrDefault("NAME", "").ToString();
            var nameEn = feature.Attributes.GetValueOrDefault("NAME_EN", "").ToString();
            var nameAr = feature.Attributes.GetValueOrDefault("NAME_AR", "").ToString();
            
            Console.WriteLine($"Location: {name}");
            Console.WriteLine($"English: {nameEn}");
            Console.WriteLine($"Arabic: {nameAr}");
            Console.WriteLine($"Geometry: {feature.TheGeometry}");
        }
    }
    
    public async Task SaveMultilingualData(string fileName, List<MultilingualCity> cities)
    {
        var features = cities.Select(city => new Feature<Point>
        {
            TheGeometry = city.Location,
            Attributes = new Dictionary<string, object>
            {
                ["NAME"] = city.Name,
                ["NAME_EN"] = city.NameEn,
                ["NAME_AR"] = city.NameAr,
                ["NAME_FA"] = city.NameFa,
                ["POPULATION"] = city.Population
            }
        }).ToList();
        
        // Save with UTF-8 encoding for maximum compatibility
        Shapefile.SaveAsShapefile(fileName, features, SridHelper.AsSrsBase(4326));
        
        // Write DBF with UTF-8
        DbfFile.Write(Shapefile.GetDbfFileName(fileName), 
            features.Select(f => f.Attributes).ToList(),
            Encoding.UTF8, 
            overwrite: true);
    }
}

public class MultilingualCity
{
    public string Name { get; set; }
    public string NameEn { get; set; }
    public string NameAr { get; set; }
    public string NameFa { get; set; }
    public int Population { get; set; }
    public Point Location { get; set; }
}
```

---

*Last updated: December 2024*
