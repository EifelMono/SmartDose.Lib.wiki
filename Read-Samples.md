# Read Samples

## Samples

### ExecFirstOrDefault for one item
result.Data = Model here Medicine
```csharp
if (await serviceClient.ModelRead<Medicine>()
    .Where(m => m.Name.Contains("a"))
    .ExecFirstOrDefaultAsync() is var result && result.IsOk())
    Console.WriteLine(result.Data.ToJson());
else
    Console.WriteLine(result.ToErrorString());
```

### ExecToList for a list
result.Data = List&lt;Model&gt; here List&lt;Medicine&gt;
```csharp
if (await serviceClient.ModelRead<Medicine>()
    .Where(m => m.Name.Contains("a"))
    .ExecToListAsync() is var result && result.IsOk())
    Console.WriteLine(result.Data.ToJson());
else
    Console.WriteLine(result.ToErrorString());
```

### ExecToList with paging
result.Data = List&lt;Model&gt; here List&lt;Medicine&gt;
```csharp
if (await serviceClient.ModelRead<Medicine>()
    .Where(m => m.Name.Contains("a"))
    .Paging(page: 2, pageSize: 10)
    .ExecToListAsync() is var result && result.IsOk())
    Console.WriteLine(result.Data.ToJson());
else
    Console.WriteLine(result.ToErrorString());
```

### Select Id of Identifier
result.Data = long here the Id of the Medicine
```csharp
if (await serviceClient.ModelRead<Medicine>()
    .Where(m => m.Identifier == "4711")
    .Select(m => m.Id)
    .ExecFirstOrDefaultAsync() is var result && result.IsOk())
    Console.WriteLine(result.Data.ToJson());
else
    Console.WriteLine(result.ToErrorString());
```
```sql
SELECT [Extent1].[Id] AS[Id]
    FROM[Medicine] AS[Extent1]
    WHERE '4711' = [Extent1].[Identifier]
```

### Select Id of Identifier (Tray)
result.Data = long here the Id of the Tray
```csharp
if (await serviceClient.ModelRead<Tray>()
    .Where(m => m.Identifier == "4711")
    .Select(m => m.Id)
    .ExecFirstOrDefaultAsync() is var result && result.IsOk())
    Console.WriteLine(result.Data.ToJson());
else
    Console.WriteLine(result.ToErrorString());
```
```sql
SELECT [Extent1].[Id] AS[Id]
    FROM[Tray] AS[Extent1]
    WHERE '4711' = [Extent1].[VisibleIdentifier]
```

### select with new object
result.Data = a anonymous object with the properties of the select
```csharp
if (await serviceClient
    .Model<Medicine>().Read()
    .Where(m => m.Name.Contains("a"))
    .OrderByDescending(m => m.Id)
    .Select(m => new
    {
        MedicineName = m.Name,
        MedicineId = m.Id,
        MedicineIdentifier = m.Identifier,
        ManufacturerName = m.Manufacturer.Name
    })
    .ExecToListAsync() is var result && result.IsOk())
    {
        Console.WriteLine(result.Data.ToJson());
        foreach(var d in result.Data)
            Console.WriteLine($"{d.MedicineName} {d.MedicineId} {d.MedicineIdentifier} {d.ManufacturerName}");
    }
else
    Console.WriteLine(result.ToErrorString());
```
It works but this is slow because it needs 200ms to create a anonymous object on the server side.
```sql
SELECT 
[Project1].[C1] AS [C1], 
[Project1].[Name] AS [Name], 
[Project1].[Id] AS [Id], 
[Project1].[Identifier] AS [Identifier], 
[Project1].[Name1] AS [Name1]
FROM ( SELECT 
	[Extent1].[Id] AS [Id], 
	[Extent1].[Name] AS [Name], 
	[Extent1].[Identifier] AS [Identifier], 
	[Extent2].[Name] AS [Name1], 
	1 AS [C1]
	FROM  [Medicine] AS [Extent1]
	LEFT OUTER JOIN [Manufacturer] AS [Extent2] ON [Extent1].[Manufacturer_Id] = [Extent2].[Id]
	WHERE (CHARINDEX('a', [Extent1].[Name])) > 0
)  AS [Project1]
ORDER BY [Project1].[Id] DESC
```

### Enum does not work on the server side
It does not work for Where, OrderBy, Orderby, Select<br>
But on the result.
```csharp
if (await serviceClient.ModelRead<Patient>()
    .Where(p => p.Gender == Gender.Male)
    .OrderBy(p => p.Id)
    .ExecFirstOrDefaultAsync() is var result && result.IsOk())
    Console.WriteLine(result.Data.ToJson());
else
    Console.WriteLine(result.ToErrorString());
```
