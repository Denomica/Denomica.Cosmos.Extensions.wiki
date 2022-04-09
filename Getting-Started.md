The `Denomica.Cosmos.Extensions` library is available on [Nuget](https://www.nuget.org/packages/Denomica.Cosmos.Extensions). When you have added a reference to the package, you use the library by instantiating an instance of the [`ContainerProxy`](https://github.com/Denomica/Denomica.Cosmos.Extensions/blob/main/Denomica.Cosmos.Extensions/ContainerProxy.cs) class, as shown in the code sample below.

``` C#
using Microsoft.Azure.Cosmos;
using Denomica.Cosmos.Extensions;

var client = new CosmosClient(<connection string>);
var container = client.GetContainer(<database ID>, <container ID>);
var proxy = new ContainerProxy(container);
```