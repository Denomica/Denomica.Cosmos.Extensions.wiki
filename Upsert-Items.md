Upserting (i.e. updating or inserting) items with Denomica.Cosmos.Extensions is pretty much the same as with the [Cosmos DB .NET SDK v3](https://docs.microsoft.com/azure/cosmos-db/sql/sql-api-sdk-dotnet-standard). You use the `UsertItemAsync` methods, which return the updated or inserted item.

There is one important difference though - The updated or inserted item returned by one of the `UsertItemAsync` method return that item typed with the same type of the item that was passed in to the method. But isn't that how the .NET SDK works already? Well, not quite. The code below shows the difference. A lot of code has been skipped in favour of brevity and clearness.

``` C#
Container container; // The standard Container object from the Cosmos DB SDK.
ContainerProxy proxy; // The container proxy defined in Denomica.Cosmos.Extensions

public class Vehicle
{
    public string Make {get; set;}
    public string Model {get; set;}
}

public class Car : Vehicle
{
    public string EnergySource {get; set;} // Petrol, diesel, natural gas, hybrid or electricity.
}

var mb = new Car { Make = "Mercedes Benz" Model = "C class" EnergySource = "diesel" };

var result1 = await container.UpsertItemAsync<Vehicle>(mb);
var result2 = await proxy.UpsertItemAsync<Vehicle>(mb);

Console.WriteLine($"Type of result1: {result1.GetType().Name}");
Console.WriteLine($"Type of result2: {result2.GetType().Name}");
```

This would output the following text to the console.

```
Type of result1: Vehicle
Type of result2: Car
```

This can be very handy in some cases. Especially if you have a data model with a shared parent class for the items you store in your container, and you cannot always determine the type parameter for each of the different types of items you are storing. You only know their shared base class.