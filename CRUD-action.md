# CRUD action

## Choose the model with a CRUD action

```csharp
serviceClient.ModelCreate<Model>()
serviceClient.ModelDelete<Model>()
serviceClient.ModelRead<Model>()
serviceClient.ModelUpdate<Model>()
```
or
```csharp
serviceClient.Model<Model>().Create()
serviceClient.Model<Model>().Delete()
serviceClient.Model<Model>().Read()
serviceClient.Model<Model>().Update()
```

## Flag DebugInfo

### For **all** CRUD request's
```csharp
ModelBuilder.DebugInfoAll(on: true/false)
```
### For current request

```csharp
serviceClient.Model...DebugInfo(debugInfo: true/false)
```

