# ServiceClient

## Create a ServiceClient

```csharp
var serviceClient = new ServiceClientMasterData100000("net.tcp://localhost:10000/MasterData/"))
```
Or with using and other stuff

```csharp
var endPoint = "net.tcp://localhost:10000/MasterData/";
Console.WriteLine(endPoint);
using (var serviceClient = new ServiceClientMasterData100000(endPoint))
{
  ModelBuilder.DebugInfoAll(on: true);  // Sql trace for all in property ServiceResult.Debug
  // in the the sample result.Debug contains the sql!
  serviceClient.OnClientEvent += (e) => Console.WriteLine($"event=>{e.ToString()}");
  serviceClient.OnMedicinesChanged += (listOfMedicines) => Console.WriteLine("Medicine changed");

  Console.WriteLine("Not Connected");
  while (!serviceClient.IsConnected)
  {
    System.Threading.Thread.Sleep(1000);
    Console.Write(".");
  }
  Console.WriteLine("Connected");

  // Your stuff

}
```

## The ServiceClient contains 

* The real Wcf Client **Client**
* Callbacks fromt the Clint callbacks with **On** as prefix
* Exception handel Client calls