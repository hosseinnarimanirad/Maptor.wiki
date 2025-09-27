# Examples & Tutorials

This page provides comprehensive examples and tutorials for using the IRI.Maptor.Sta.ShapefileFormat library.

## 📚 Table of Contents

- [Basic Examples](#basic-examples)
- [Reading Examples](#reading-examples)
- [Writing Examples](#writing-examples)
- [Transformation Examples](#transformation-examples)
- [Real-World Scenarios](#real-world-scenarios)
- [Performance Examples](#performance-examples)
- [Error Handling Examples](#error-handling-examples)

## 🚀 Basic Examples

### Hello World - Reading a Shapefile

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
            // Read a shapefile
            var shapes = await Shapefile.ReadShapesAsync("cities.shp");
            
            Console.WriteLine($"Found {shapes.Count} shapes");
            
            foreach (var shape in shapes)
            {
                Console.WriteLine($"Shape Type: {shape.Type}");
                Console.WriteLine($"WKT: {shape.AsSqlServerWkt()}");
                Console.WriteLine("---");
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
        }
    }
}
```

### Hello World - Writing a Shapefile

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Collections.Generic;

class Program
{
    static void Main(string[] args)
    {
        // Create some points
        var points = new List<EsriPoint>
        {
            new EsriPoint { X = -74.0, Y = 40.7, Srid = 4326 }, // New York
            new EsriPoint { X = -87.6, Y = 41.9, Srid = 4326 }, // Chicago
            new EsriPoint { X = -122.4, Y = 37.8, Srid = 4326 } // San Francisco
        };
        
        // Save to shapefile
        Shapefile.Save("cities.shp", points, createDbf: true, overwrite: true);
        
        Console.WriteLine("Shapefile created successfully!");
    }
}
```

## 📖 Reading Examples

### Reading with Attributes

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        // Read features with attributes
        var features = await Shapefile.ReadAsFeatureAsync("cities.shp");
        
        Console.WriteLine($"Found {features.Count} cities");
        
        foreach (var feature in features)
        {
            Console.WriteLine($"City: {feature.Attributes.GetValueOrDefault("NAME", "Unknown")}");
            Console.WriteLine($"Population: {feature.Attributes.GetValueOrDefault("POPULATION", 0)}");
            Console.WriteLine($"Country: {feature.Attributes.GetValueOrDefault("COUNTRY", "Unknown")}");
            Console.WriteLine($"Location: {feature.TheGeometry}");
            Console.WriteLine("---");
        }
    }
}
```

### Reading with Custom Mapping

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Threading.Tasks;

public class City
{
    public string Name { get; set; }
    public int Population { get; set; }
    public string Country { get; set; }
    public Point Location { get; set; }
}

class Program
{
    static async Task Main(string[] args)
    {
        // Read with custom object mapping
        var cities = await Shapefile.ReadAsync("cities.shp", 
            (attributes, geometry) => new City
            {
                Name = attributes["NAME"]?.ToString() ?? "Unknown",
                Population = Convert.ToInt32(attributes["POPULATION"] ?? 0),
                Country = attributes["COUNTRY"]?.ToString() ?? "Unknown",
                Location = geometry.AsGeometry()
            });
        
        // Process cities
        foreach (var city in cities)
        {
            Console.WriteLine($"{city.Name}, {city.Country} - Population: {city.Population:N0}");
        }
    }
}
```

### Reading Large Files

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        const int batchSize = 1000;
        int processedCount = 0;
        
        // Read large file in batches
        var shapes = await Shapefile.ReadShapesAsync("large_dataset.shp");
        
        for (int i = 0; i < shapes.Count; i += batchSize)
        {
            var batch = shapes.Skip(i).Take(batchSize);
            
            // Process batch
            foreach (var shape in batch)
            {
                ProcessShape(shape);
                processedCount++;
            }
            
            Console.WriteLine($"Processed {processedCount} shapes...");
        }
        
        Console.WriteLine($"Total processed: {processedCount} shapes");
    }
    
    static void ProcessShape(IEsriShape shape)
    {
        // Your processing logic here
        var wkt = shape.AsSqlServerWkt();
        // ... process WKT
    }
}
```

## ✍️ Writing Examples

### Writing Points with Attributes

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Collections.Generic;

class Program
{
    static void Main(string[] args)
    {
        // Create cities with attributes
        var cities = new List<Feature<Point>>
        {
            new Feature<Point>
            {
                TheGeometry = new Point(-74.0, 40.7),
                Attributes = new Dictionary<string, object>
                {
                    ["NAME"] = "New York",
                    ["POPULATION"] = 8336817,
                    ["COUNTRY"] = "USA",
                    ["STATE"] = "NY"
                }
            },
            new Feature<Point>
            {
                TheGeometry = new Point(-87.6, 41.9),
                Attributes = new Dictionary<string, object>
                {
                    ["NAME"] = "Chicago",
                    ["POPULATION"] = 2693976,
                    ["COUNTRY"] = "USA",
                    ["STATE"] = "IL"
                }
            }
        };
        
        // Save to shapefile
        var srs = SridHelper.AsSrsBase(4326);
        Shapefile.SaveAsShapefile("cities.shp", cities, srs: srs);
        
        Console.WriteLine("Cities shapefile created!");
    }
}
```

### Writing Different Geometry Types

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Collections.Generic;

class Program
{
    static void Main(string[] args)
    {
        // Create points
        var points = CreatePoints();
        Shapefile.Save("points.shp", points, createDbf: true, overwrite: true);
        
        // Create polylines
        var polylines = CreatePolylines();
        Shapefile.Save("roads.shp", polylines, createDbf: true, overwrite: true);
        
        // Create polygons
        var polygons = CreatePolygons();
        Shapefile.Save("buildings.shp", polygons, createDbf: true, overwrite: true);
        
        Console.WriteLine("All shapefiles created!");
    }
    
    static List<EsriPoint> CreatePoints()
    {
        return new List<EsriPoint>
        {
            new EsriPoint { X = 0, Y = 0, Srid = 4326 },
            new EsriPoint { X = 1, Y = 1, Srid = 4326 },
            new EsriPoint { X = 2, Y = 2, Srid = 4326 }
        };
    }
    
    static List<EsriPolyline> CreatePolylines()
    {
        return new List<EsriPolyline>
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
    }
    
    static List<EsriPolygon> CreatePolygons()
    {
        return new List<EsriPolygon>
        {
            new EsriPolygon
            {
                Parts = new List<int> { 0 },
                Points = new List<EsriPoint>
                {
                    new EsriPoint { X = 0, Y = 0, Srid = 4326 },
                    new EsriPoint { X = 10, Y = 0, Srid = 4326 },
                    new EsriPoint { X = 10, Y = 10, Srid = 4326 },
                    new EsriPoint { X = 0, Y = 10, Srid = 4326 },
                    new EsriPoint { X = 0, Y = 0, Srid = 4326 } // Close ring
                },
                Srid = 4326
            }
        };
    }
}
```

### Writing from Database

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Collections.Generic;
using System.Data.SqlClient;

public class DatabaseToShapefile
{
    public async Task ExportCitiesToShapefile(string connectionString, string outputFile)
    {
        var cities = new List<Feature<Point>>();
        
        using (var connection = new SqlConnection(connectionString))
        {
            await connection.OpenAsync();
            
            var command = new SqlCommand(@"
                SELECT Name, Population, Country, Longitude, Latitude 
                FROM Cities 
                WHERE Longitude IS NOT NULL AND Latitude IS NOT NULL", connection);
            
            using (var reader = await command.ExecuteReaderAsync())
            {
                while (await reader.ReadAsync())
                {
                    var city = new Feature<Point>
                    {
                        TheGeometry = new Point(
                            reader.GetDouble("Longitude"), 
                            reader.GetDouble("Latitude")
                        ),
                        Attributes = new Dictionary<string, object>
                        {
                            ["NAME"] = reader.GetString("Name"),
                            ["POPULATION"] = reader.GetInt32("Population"),
                            ["COUNTRY"] = reader.GetString("Country")
                        }
                    };
                    
                    cities.Add(city);
                }
            }
        }
        
        // Save to shapefile
        var srs = SridHelper.AsSrsBase(4326);
        Shapefile.SaveAsShapefile(outputFile, cities, srs: srs);
        
        Console.WriteLine($"Exported {cities.Count} cities to {outputFile}");
    }
}
```

## 🔄 Transformation Examples

### Basic Coordinate Transformation

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        // Read source data
        var sourceSrs = Shapefile.TryGetSrs("input.shp");
        Console.WriteLine($"Source: {sourceSrs?.Title} (SRID: {sourceSrs?.Srid})");
        
        // Transform to Web Mercator
        var targetSrs = SridHelper.AsSrsBase(3857);
        Console.WriteLine($"Target: {targetSrs.Title} (SRID: {targetSrs.Srid})");
        
        // Read and transform
        var features = await Shapefile.ReadAsFeatureAsync(
            "input.shp",
            dataEncoding: Encoding.UTF8,
            targetSrs: targetSrs
        );
        
        // Save transformed data
        Shapefile.SaveAsShapefile("output.shp", features, srs: targetSrs);
        
        Console.WriteLine("Transformation complete!");
    }
}
```

### Batch Transformation

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.IO;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        var inputDir = "input";
        var outputDir = "output";
        var targetSrs = SridHelper.AsSrsBase(3857); // Web Mercator
        
        // Create output directory
        Directory.CreateDirectory(outputDir);
        
        // Get all shapefiles
        var shapefiles = Directory.GetFiles(inputDir, "*.shp");
        
        foreach (var inputFile in shapefiles)
        {
            try
            {
                var fileName = Path.GetFileName(inputFile);
                var outputFile = Path.Combine(outputDir, fileName);
                
                Console.WriteLine($"Processing: {fileName}");
                
                // Transform and save
                var features = await Shapefile.ReadAsFeatureAsync(
                    inputFile,
                    targetSrs: targetSrs
                );
                
                Shapefile.SaveAsShapefile(outputFile, features, srs: targetSrs);
                
                Console.WriteLine($"Completed: {fileName}");
            }
            catch (Exception ex)
            {
                Console.WriteLine($"Error processing {inputFile}: {ex.Message}");
            }
        }
        
        Console.WriteLine("Batch transformation complete!");
    }
}
```

## 🌍 Real-World Scenarios

### GIS Data Processing Pipeline

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

public class GISDataProcessor
{
    public async Task ProcessGISData(string inputFile, string outputFile)
    {
        try
        {
            // Step 1: Validate input
            if (!Shapefile.CheckAllNeededFilesExists(inputFile))
            {
                throw new InvalidOperationException("Incomplete shapefile");
            }
            
            // Step 2: Read data
            var features = await Shapefile.ReadAsFeatureAsync(inputFile);
            Console.WriteLine($"Read {features.Count} features");
            
            // Step 3: Filter data
            var filteredFeatures = FilterFeatures(features);
            Console.WriteLine($"Filtered to {filteredFeatures.Count} features");
            
            // Step 4: Transform coordinates
            var targetSrs = SridHelper.AsSrsBase(3857);
            var transformedFeatures = await TransformFeatures(filteredFeatures, targetSrs);
            
            // Step 5: Save result
            Shapefile.SaveAsShapefile(outputFile, transformedFeatures, srs: targetSrs);
            
            Console.WriteLine($"Processing complete: {outputFile}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
        }
    }
    
    private List<Feature<Point>> FilterFeatures(List<Feature<Point>> features)
    {
        return features.Where(f => 
        {
            var population = Convert.ToInt32(f.Attributes.GetValueOrDefault("POPULATION", 0));
            return population > 100000; // Cities with > 100k population
        }).ToList();
    }
    
    private async Task<List<Feature<Point>>> TransformFeatures(
        List<Feature<Point>> features, 
        SrsBase targetSrs)
    {
        // Transform each feature
        var transformedFeatures = new List<Feature<Point>>();
        
        foreach (var feature in features)
        {
            var transformedGeometry = TransformPoint(feature.TheGeometry, targetSrs);
            transformedFeatures.Add(new Feature<Point>
            {
                TheGeometry = transformedGeometry,
                Attributes = feature.Attributes
            });
        }
        
        return transformedFeatures;
    }
    
    private Point TransformPoint(Point point, SrsBase targetSrs)
    {
        // Simple transformation logic (in real scenario, use proper projection)
        return new Point(point.X, point.Y);
    }
}
```

### Web Mapping Data Preparation

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

public class WebMappingDataProcessor
{
    public async Task PrepareWebMappingData(string inputFile, string outputDir)
    {
        // Create output directory
        Directory.CreateDirectory(outputDir);
        
        // Transform to Web Mercator
        var webMercator = SridHelper.AsSrsBase(3857);
        var features = await Shapefile.ReadAsFeatureAsync(
            inputFile,
            targetSrs: webMercator
        );
        
        // Create different zoom levels
        await CreateZoomLevels(features, outputDir, webMercator);
        
        // Create simplified versions
        await CreateSimplifiedVersions(features, outputDir, webMercator);
        
        Console.WriteLine("Web mapping data prepared!");
    }
    
    private async Task CreateZoomLevels(List<Feature<Point>> features, string outputDir, SrsBase srs)
    {
        // High detail (zoom 15+)
        var highDetail = features.Where(f => 
            Convert.ToInt32(f.Attributes.GetValueOrDefault("POPULATION", 0)) > 1000000
        ).ToList();
        
        Shapefile.SaveAsShapefile(
            Path.Combine(outputDir, "cities_high_detail.shp"), 
            highDetail, 
            srs: srs
        );
        
        // Medium detail (zoom 10-14)
        var mediumDetail = features.Where(f => 
            Convert.ToInt32(f.Attributes.GetValueOrDefault("POPULATION", 0)) > 100000
        ).ToList();
        
        Shapefile.SaveAsShapefile(
            Path.Combine(outputDir, "cities_medium_detail.shp"), 
            mediumDetail, 
            srs: srs
        );
        
        // Low detail (zoom 5-9)
        var lowDetail = features.Where(f => 
            Convert.ToInt32(f.Attributes.GetValueOrDefault("POPULATION", 0)) > 1000000
        ).ToList();
        
        Shapefile.SaveAsShapefile(
            Path.Combine(outputDir, "cities_low_detail.shp"), 
            lowDetail, 
            srs: srs
        );
    }
    
    private async Task CreateSimplifiedVersions(List<Feature<Point>> features, string outputDir, SrsBase srs)
    {
        // Simplified attributes for web use
        var simplifiedFeatures = features.Select(f => new Feature<Point>
        {
            TheGeometry = f.TheGeometry,
            Attributes = new Dictionary<string, object>
            {
                ["NAME"] = f.Attributes.GetValueOrDefault("NAME", ""),
                ["POP"] = f.Attributes.GetValueOrDefault("POPULATION", 0)
            }
        }).ToList();
        
        Shapefile.SaveAsShapefile(
            Path.Combine(outputDir, "cities_simplified.shp"), 
            simplifiedFeatures, 
            srs: srs
        );
    }
}
```

## ⚡ Performance Examples

### Spatial Indexing for Large Files

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        var fileName = "large_dataset.shp";
        
        // Create spatial index
        Console.WriteLine("Creating spatial index...");
        await Shapefile.CreateIndex(fileName);
        Console.WriteLine("Spatial index created!");
        
        // Query by bounding box
        var bbox = new BoundingBox(-74.0, 40.7, -73.9, 40.8); // New York area
        var results = await Shapefile.Read(fileName, bbox);
        
        Console.WriteLine($"Found {results.Count} features in bounding box");
        
        // Process results
        foreach (var shape in results)
        {
            Console.WriteLine($"Shape: {shape.AsSqlServerWkt()}");
        }
    }
}
```

### Memory-Efficient Processing

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        await ProcessLargeFileEfficiently("huge_dataset.shp");
    }
    
    static async Task ProcessLargeFileEfficiently(string fileName)
    {
        const int batchSize = 1000;
        int processedCount = 0;
        
        // Read in batches to avoid memory issues
        var shapes = await Shapefile.ReadShapesAsync(fileName);
        
        for (int i = 0; i < shapes.Count; i += batchSize)
        {
            var batch = shapes.Skip(i).Take(batchSize);
            
            // Process batch
            await ProcessBatch(batch);
            
            processedCount += batch.Count();
            Console.WriteLine($"Processed {processedCount} / {shapes.Count} shapes");
            
            // Force garbage collection periodically
            if (i % (batchSize * 10) == 0)
            {
                GC.Collect();
                GC.WaitForPendingFinalizers();
            }
        }
        
        Console.WriteLine("Processing complete!");
    }
    
    static async Task ProcessBatch(IEnumerable<IEsriShape> batch)
    {
        foreach (var shape in batch)
        {
            // Process individual shape
            var wkt = shape.AsSqlServerWkt();
            // ... your processing logic
        }
    }
}
```

## 🚨 Error Handling Examples

### Robust File Reading

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        var fileName = "data.shp";
        
        try
        {
            var features = await ReadShapefileSafely(fileName);
            Console.WriteLine($"Successfully read {features.Count} features");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Error: {ex.Message}");
        }
    }
    
    static async Task<List<Feature<Point>>> ReadShapefileSafely(string fileName)
    {
        // Validate file exists
        if (!File.Exists(fileName))
        {
            throw new FileNotFoundException($"Shapefile not found: {fileName}");
        }
        
        // Check all components exist
        if (!Shapefile.CheckAllNeededFilesExists(fileName))
        {
            throw new InvalidOperationException("Incomplete shapefile - missing required files");
        }
        
        // Try to read with error handling
        try
        {
            var features = await Shapefile.ReadAsFeatureAsync(fileName);
            return features;
        }
        catch (Exception ex)
        {
            throw new InvalidOperationException($"Error reading shapefile: {ex.Message}", ex);
        }
    }
}
```

### Batch Processing with Error Handling

```csharp
using IRI.Maptor.Sta.ShapefileFormat;
using System;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;

class Program
{
    static async Task Main(string[] args)
    {
        var inputDir = "input";
        var outputDir = "output";
        
        Directory.CreateDirectory(outputDir);
        
        var shapefiles = Directory.GetFiles(inputDir, "*.shp");
        var results = new List<ProcessingResult>();
        
        foreach (var inputFile in shapefiles)
        {
            var result = await ProcessFileSafely(inputFile, outputDir);
            results.Add(result);
        }
        
        // Report results
        var successful = results.Count(r => r.Success);
        var failed = results.Count(r => !r.Success);
        
        Console.WriteLine($"Processing complete: {successful} successful, {failed} failed");
        
        foreach (var result in results.Where(r => !r.Success))
        {
            Console.WriteLine($"Failed: {result.FileName} - {result.ErrorMessage}");
        }
    }
    
    static async Task<ProcessingResult> ProcessFileSafely(string inputFile, string outputDir)
    {
        try
        {
            var fileName = Path.GetFileName(inputFile);
            var outputFile = Path.Combine(outputDir, fileName);
            
            // Read and process
            var features = await Shapefile.ReadAsFeatureAsync(inputFile);
            
            // Transform to Web Mercator
            var targetSrs = SridHelper.AsSrsBase(3857);
            var transformedFeatures = await Shapefile.ReadAsFeatureAsync(
                inputFile,
                targetSrs: targetSrs
            );
            
            // Save
            Shapefile.SaveAsShapefile(outputFile, transformedFeatures, srs: targetSrs);
            
            return new ProcessingResult
            {
                FileName = fileName,
                Success = true,
                FeatureCount = features.Count
            };
        }
        catch (Exception ex)
        {
            return new ProcessingResult
            {
                FileName = Path.GetFileName(inputFile),
                Success = false,
                ErrorMessage = ex.Message
            };
        }
    }
}

public class ProcessingResult
{
    public string FileName { get; set; }
    public bool Success { get; set; }
    public int FeatureCount { get; set; }
    public string ErrorMessage { get; set; }
}
```

---

*Last updated: December 2024*
