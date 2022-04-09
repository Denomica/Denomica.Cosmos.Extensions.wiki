Querying data in Cosmos DB and enumerating over large set of items require some boilerplate code that handles paging. `Denomica.Cosmos.Extensions` simplifies this by leveraging the [`IAsyncEnumerable<T>`](https://docs.microsoft.com/archive/msdn-magazine/2019/november/csharp-iterating-with-async-enumerables-in-csharp-8) interface. This means that you don't have to handle paging (if you don't want to) and simply enumerate through all of your query results. `Denomica.Cosmos.Extensions` will take care of the paging for you behind the scenes.

The code samples below show you how you leverage this feature in your code. The samples assume that you have set up a [`ContainerProxy`](https://github.com/Denomica/Denomica.Cosmos.Extensions/blob/main/Denomica.Cosmos.Extensions/ContainerProxy.cs) class instance as described in the [Getting Started](Getting-Started) section.

## Using `QueryDefinition` to Return `JsonElement` Objects

This sample shows how you use a [`QueryDefinition`](https://docs.microsoft.com/dotnet/api/microsoft.azure.cosmos.querydefinition) object to query for data that is returned as a collection of [`JsonElement`](https://docs.microsoft.com/dotnet/api/system.text.json.jsonelement) objects.

The code below will enumerate through all items that match the criteria specified in `query`.

``` C#
using System;
using Microsoft.Azure.Cosmos;
using Denomica.Cosmos.Extensions;

var query = new QueryDefinitionBuilder()
    .AppendQueryText("select * from c")
    .AppendQueryText(" where")
    
    .AppendQueryText(" c.documentType = @documentType")
    .WithParameter("@documentType", "SomeValue")
    
    .AppendQueryText(" and c.date > @now")
    .WithParameter("@now", DateTime.Now)
    
    .AppendQueryText(" order by c.created")
    
    .Build();

await foreach(var item in proxy.QueryItemsAsync(query))
{
    // Do something with the item...
}
```

## Using Linq and Typed Items

The sample below shows you how you use linq and strongly typed items to query for data.