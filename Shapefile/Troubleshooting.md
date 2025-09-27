# Troubleshooting & FAQ

This guide helps you resolve common issues and provides answers to frequently asked questions about the IRI.Maptor.Sta.ShapefileFormat library.

## 📚 Table of Contents

- [Common Issues](#common-issues)
- [Installation Problems](#installation-problems)
- [Reading Issues](#reading-issues)
- [Writing Issues](#writing-issues)
- [Encoding Problems](#encoding-problems)
- [Performance Issues](#performance-issues)
- [Error Messages](#error-messages)
- [FAQ](#faq)

## 🚨 Common Issues

### File Not Found Errors

#### Problem: Shapefile not found
```
System.IO.FileNotFoundException: Could not find file 'data.shp'
```

**Solutions:**
1. **Check file path:**
   ```csharp
   var fileName = "data.shp";
   if (!File.Exists(fileName))
   {
       Console.WriteLine($"File not found: {Path.GetFullPath(fileName)}");
   }
   ```

2. **Use absolute path:**
   ```csharp
   var fileName = Path.GetFullPath("data.shp");
   var shapes = await Shapefile.ReadShapesAsync(fileName);
   ```

3. **Check working directory:**
   ```csharp
   Console.WriteLine($"Current directory: {Directory.GetCurrentDirectory()}");
   ```

#### Problem: Incomplete shapefile
```
System.InvalidOperationException: Incomplete shapefile - missing required files
```

**Solutions:**
1. **Check all required files exist:**
   ```csharp
   if (!Shapefile.CheckAllNeededFilesExists("data.shp"))
   {
       Console.WriteLine("Missing required files:");
       Console.WriteLine($"SHP: {File.Exists("data.shp")}");
       Console.WriteLine($"SHX: {File.Exists("data.shx")}");
       Console.WriteLine($"DBF: {File.Exists("data.dbf")}");
   }
   ```

2. **Create missing files:**
   ```csharp
   // Create empty DBF if missing
   if (!File.Exists("data.dbf"))
   {
       DbfFile.WriteDefault("data.dbf", 0, overwrite: true);
   }
   ```

### Memory Issues

#### Problem: Out of memory exception
```
System.OutOfMemoryException: Exception of type 'System.OutOfMemoryException' was thrown
```

**Solutions:**
1. **Use streaming for large files:**
   ```csharp
   // Instead of reading all at once
   var shapes = await Shapefile.ReadShapesAsync("large_file.shp");
   
   // Process in batches
   const int batchSize = 1000;
   for (int i = 0; i < shapes.Count; i += batchSize)
   {
       var batch = shapes.Skip(i).Take(batchSize);
       ProcessBatch(batch);
   }
   ```

2. **Force garbage collection:**
   ```csharp
   GC.Collect();
   GC.WaitForPendingFinalizers();
   ```

3. **Use 64-bit process:**
   ```xml
   <PropertyGroup>
     <PlatformTarget>x64</PlatformTarget>
   </PropertyGroup>
   ```

## 📦 Installation Problems

### Package Not Found

#### Problem: Package not found in NuGet
```
Error: Package 'IRI.Maptor.Sta.ShapefileFormat' is not found
```

**Solutions:**
1. **Check NuGet source:**
   ```bash
   dotnet nuget list source
   ```

2. **Clear NuGet cache:**
   ```bash
   dotnet nuget locals all --clear
   ```

3. **Restore packages:**
   ```bash
   dotnet restore
   ```

### Version Conflicts

#### Problem: Conflicting package versions
```
Error: Package restore failed. Conflicting versions detected
```

**Solutions:**
1. **Check installed packages:**
   ```bash
   dotnet list package
   ```

2. **Update packages:**
   ```bash
   dotnet add package IRI.Maptor.Sta.ShapefileFormat --version 2.8.6
   ```

3. **Use PackageReference:**
   ```xml
   <PackageReference Include="IRI.Maptor.Sta.ShapefileFormat" Version="2.8.6" />
   ```

## 📖 Reading Issues

### Encoding Problems

#### Problem: Garbled text in attributes
```
Attributes show as: "?????" or ""
```

**Solutions:**
1. **Try different encodings:**
   ```csharp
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

2. **Create CPG file:**
   ```csharp
   File.WriteAllText("data.cpg", "1256", Encoding.ASCII);
   ```

3. **Specify encoding explicitly:**
   ```csharp
   var features = await Shapefile.ReadAsFeatureAsync(
       "data.shp",
       dataEncoding: Encoding.GetEncoding(1256),
       correctFarsiCharacters: true
   );
   ```

### Coordinate System Issues

#### Problem: Incorrect coordinates
```
Coordinates appear in wrong location
```

**Solutions:**
1. **Check coordinate system:**
   ```csharp
   var srs = Shapefile.TryGetSrs("data.shp");
   Console.WriteLine($"SRID: {srs?.Srid}");
   Console.WriteLine($"Projection: {srs?.Title}");
   ```

2. **Transform coordinates:**
   ```csharp
   var targetSrs = SridHelper.AsSrsBase(4326); // WGS84
   var features = await Shapefile.ReadAsFeatureAsync(
       "data.shp",
       targetSrs: targetSrs
   );
   ```

3. **Check PRJ file:**
   ```csharp
   var prjFile = Shapefile.TryReadPrjFile("data.shp");
   if (prjFile != null)
   {
       Console.WriteLine($"PRJ: {prjFile.Title}");
   }
   ```

## ✍️ Writing Issues

### File Access Errors

#### Problem: File in use error
```
System.IO.IOException: The process cannot access the file because it is being used by another process
```

**Solutions:**
1. **Close file handles:**
   ```csharp
   using (var stream = new FileStream("output.shp", FileMode.Create))
   {
       // Write data
   }
   ```

2. **Use overwrite flag:**
   ```csharp
   Shapefile.Save("output.shp", shapes, overwrite: true);
   ```

3. **Check file permissions:**
   ```csharp
   var fileInfo = new FileInfo("output.shp");
   Console.WriteLine($"Can write: {fileInfo.Directory.Exists && !fileInfo.IsReadOnly}");
   ```

### Geometry Issues

#### Problem: Invalid geometry
```
System.ArgumentException: Invalid geometry
```

**Solutions:**
1. **Validate geometry:**
   ```csharp
   public static bool IsValidGeometry(IEsriShape shape)
   {
       try
       {
           var wkt = shape.AsSqlServerWkt();
           return !string.IsNullOrEmpty(wkt);
       }
       catch
       {
           return false;
       }
   }
   ```

2. **Check coordinate bounds:**
   ```csharp
   var bbox = shape.MinimumBoundingBox;
   if (bbox.XMin < -180 || bbox.XMax > 180 || 
       bbox.YMin < -90 || bbox.YMax > 90)
   {
       Console.WriteLine("Coordinates out of bounds");
   }
   ```

## 🌐 Encoding Problems

### Character Display Issues

#### Problem: Farsi characters not displaying correctly
```
Persian text appears as Arabic or question marks
```

**Solutions:**
1. **Enable character correction:**
   ```csharp
   var features = await Shapefile.ReadAsFeatureAsync(
       "data.shp",
       correctFarsiCharacters: true,
       dataEncoding: Encoding.GetEncoding(1256)
   );
   ```

2. **Check encoding compatibility:**
   ```csharp
   var encoding = Encoding.GetEncoding(1256);
   var testText = "تهران";
   var bytes = encoding.GetBytes(testText);
   var decoded = encoding.GetString(bytes);
   Console.WriteLine($"Original: {testText}");
   Console.WriteLine($"Decoded: {decoded}");
   ```

### Database Encoding Issues

#### Problem: Database text encoding mismatch
```
Text from database appears garbled in shapefile
```

**Solutions:**
1. **Convert encoding:**
   ```csharp
   public static string ConvertEncoding(string text, Encoding source, Encoding target)
   {
       var bytes = source.GetBytes(text);
       return target.GetString(bytes);
   }
   ```

2. **Use UTF-8 for maximum compatibility:**
   ```csharp
   DbfFile.Write("output.dbf", attributes, Encoding.UTF8, overwrite: true);
   ```

## ⚡ Performance Issues

### Slow Reading

#### Problem: Reading large files is slow
```
Reading 100MB shapefile takes several minutes
```

**Solutions:**
1. **Use spatial indexing:**
   ```csharp
   await Shapefile.CreateIndex("large_file.shp");
   var bbox = new BoundingBox(minX, minY, maxX, maxY);
   var results = await Shapefile.Read("large_file.shp", bbox);
   ```

2. **Use async methods:**
   ```csharp
   var shapes = await Shapefile.ReadShapesAsync("large_file.shp");
   ```

3. **Process in batches:**
   ```csharp
   const int batchSize = 1000;
   for (int i = 0; i < shapes.Count; i += batchSize)
   {
       var batch = shapes.Skip(i).Take(batchSize);
       await ProcessBatchAsync(batch);
   }
   ```

### Memory Usage

#### Problem: High memory usage
```
Process uses 2GB+ memory for 50MB shapefile
```

**Solutions:**
1. **Use streaming:**
   ```csharp
   using (var reader = new ShpReader("data.shp"))
   {
       while (reader.HasMore())
       {
           var shape = reader.ReadNext();
           ProcessShape(shape);
       }
   }
   ```

2. **Force garbage collection:**
   ```csharp
   GC.Collect();
   GC.WaitForPendingFinalizers();
   ```

3. **Use 64-bit process:**
   ```xml
   <PropertyGroup>
     <PlatformTarget>x64</PlatformTarget>
   </PropertyGroup>
   ```

## 📋 Error Messages

### Common Error Messages

| Error | Cause | Solution |
|-------|-------|----------|
| `FileNotFoundException` | File not found | Check file path and existence |
| `InvalidOperationException` | Incomplete shapefile | Check all required files exist |
| `OutOfMemoryException` | Insufficient memory | Use streaming or 64-bit process |
| `ArgumentException` | Invalid geometry | Validate geometry before writing |
| `IOException` | File access denied | Check file permissions and locks |

### Debugging Tips

1. **Enable detailed logging:**
   ```csharp
   System.Diagnostics.Debug.WriteLine($"Processing: {fileName}");
   ```

2. **Check file properties:**
   ```csharp
   var fileInfo = new FileInfo("data.shp");
   Console.WriteLine($"Size: {fileInfo.Length} bytes");
   Console.WriteLine($"Created: {fileInfo.CreationTime}");
   Console.WriteLine($"Modified: {fileInfo.LastWriteTime}");
   ```

3. **Validate shapefile:**
   ```csharp
   public static bool ValidateShapefile(string fileName)
   {
       try
       {
           var header = Shapefile.GetFileHeader(fileName);
           var shapes = Shapefile.ReadShapes(fileName);
           return shapes.Count > 0;
       }
       catch
       {
           return false;
       }
   }
   ```

## ❓ FAQ

### General Questions

**Q: What .NET versions are supported?**
A: The library supports .NET Framework 4.6.1+, .NET Core 2.1+, and .NET 5.0+.

**Q: Can I use this library in a web application?**
A: Yes, the library is compatible with web applications, but consider memory usage for large files.

**Q: Is the library thread-safe?**
A: The library is thread-safe for reading operations, but writing operations should be synchronized.

### Performance Questions

**Q: How large files can I process?**
A: The library can handle files of any size, but memory usage depends on your processing approach. Use streaming for very large files.

**Q: What's the best way to process multiple files?**
A: Process files sequentially or use parallel processing with proper synchronization for writing operations.

**Q: How can I improve reading performance?**
A: Use spatial indexing for spatial queries, async methods for I/O, and batch processing for large datasets.

### Technical Questions

**Q: Can I read shapefiles without DBF files?**
A: Yes, but you'll only get geometry data without attributes.

**Q: How do I handle different coordinate systems?**
A: Use the `Project` methods to transform between coordinate systems, or specify `targetSrs` when reading.

**Q: Can I create custom geometry types?**
A: The library supports all standard ESRI geometry types. Custom types would require extending the library.

### Troubleshooting Questions

**Q: Why are my coordinates wrong?**
A: Check the coordinate system (PRJ file) and ensure you're using the correct SRID.

**Q: Why is my text garbled?**
A: Specify the correct encoding when reading, or create a CPG file with the encoding name.

**Q: Why is the library slow?**
A: Use spatial indexing for spatial queries, async methods for I/O, and consider batch processing for large files.

## 🔧 Debugging Tools

### Shapefile Inspector

```csharp
public static class ShapefileInspector
{
    public static void Inspect(string fileName)
    {
        Console.WriteLine($"Inspecting: {fileName}");
        Console.WriteLine($"File exists: {File.Exists(fileName)}");
        
        if (File.Exists(fileName))
        {
            var fileInfo = new FileInfo(fileName);
            Console.WriteLine($"Size: {fileInfo.Length:N0} bytes");
            Console.WriteLine($"Modified: {fileInfo.LastWriteTime}");
        }
        
        // Check all components
        var components = new[]
        {
            ("SHP", Shapefile.GetShxFileName(fileName)),
            ("SHX", Shapefile.GetShxFileName(fileName)),
            ("DBF", Shapefile.GetDbfFileName(fileName)),
            ("PRJ", Shapefile.GetPrjFileName(fileName)),
            ("CPG", Shapefile.GetCpgFileName(fileName))
        };
        
        foreach (var (name, path) in components)
        {
            Console.WriteLine($"{name}: {File.Exists(path)} ({path})");
        }
        
        // Check coordinate system
        var srs = Shapefile.TryGetSrs(fileName);
        if (srs != null)
        {
            Console.WriteLine($"SRID: {srs.Srid}");
            Console.WriteLine($"Projection: {srs.Title}");
        }
        
        // Check encoding
        var encoding = DbfFile.TryDetectEncoding(fileName);
        Console.WriteLine($"Detected encoding: {encoding.EncodingName}");
    }
}
```

### Performance Monitor

```csharp
public static class PerformanceMonitor
{
    public static async Task<T> MeasureAsync<T>(Func<Task<T>> operation, string operationName)
    {
        var stopwatch = Stopwatch.StartNew();
        var memoryBefore = GC.GetTotalMemory(false);
        
        try
        {
            var result = await operation();
            return result;
        }
        finally
        {
            stopwatch.Stop();
            var memoryAfter = GC.GetTotalMemory(false);
            var memoryUsed = memoryAfter - memoryBefore;
            
            Console.WriteLine($"{operationName}:");
            Console.WriteLine($"  Time: {stopwatch.ElapsedMilliseconds}ms");
            Console.WriteLine($"  Memory: {memoryUsed:N0} bytes");
        }
    }
}
```

---

*Last updated: December 2024*
