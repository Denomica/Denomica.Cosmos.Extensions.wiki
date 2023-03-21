# Denomica.Cosmos.Extensions

This library was created from a need in multiple projects, where the same things were implemented over and over again. These repetitive tasks will be gathered in this library for easy reuse.

The main focus of the library is just to simplify working with data stored in Azure Cosmos DB, and implement features and functionality not implemented or available in the [Cosmos DB .NET SDK v3](https://docs.microsoft.com/azure/cosmos-db/sql/sql-api-sdk-dotnet-standard).

## Getting Started

`Denomica.Cosmos.Extensions` is available on [Nuget](https://www.nuget.org/packages/Denomica.Cosmos.Extensions). When you've installed the package, you just create an instance of the [`ContainerProxy`](https://github.com/Denomica/Denomica.Cosmos.Extensions/blob/main/Denomica.Cosmos.Extensions/ContainerProxy.cs) class. For details, see the [Getting Started](Getting-Started) section.

## Main Features

The sections below outline the main feature areas in `Denomica.Cosmos.Extensions`. In the future, there will most likely be more functionality than the ones described below.

### Data Modelling

When you build solutions that use Cosmos DB, you probably create a set of classes that represent the data model that you want to store in Cosmos DB. Very often, you create the same base classes over and over again. The data modelling support in this library is a set of classes that provide the functionality that we often find ourselves rewriting in every project.

For more information on data modelling see the [Data Modelling](Data-Modelling) section.

### Simplify Querying

This library makes use of async enumerables for querying data in a container. This means that you don't have to handle paging and/or continuation tokens when getting your data. You simply enumerate the async enumerable, and Denomica.Cosmos.Extensions will take care of the paging for you behind the scenes.

For more information on querying, see the [Query Items](Query-Items) section.

### Improved Upserting

When you upsert (update or insert) data with the generic [`UpsertItemAsync<T>`](https://docs.microsoft.com/dotnet/api/microsoft.azure.cosmos.container.upsertitemasync) method, the response will be typed as the type specified in the type parameter `T`. This is all good in most cases, but sometimes you might need to return the response as the same type that was passed in as the `item` parameter to the [`UpsertItemAsync<T>`](https://docs.microsoft.com/dotnet/api/microsoft.azure.cosmos.container.upsertitemasync) method.

> Remember that the `item` parameter can be typed anything that is derived from the type `T`.

For more information on upserting, see the [Upsert Items](Upsert-Items) section.

### Handle HTTP 429 Responses

The Cosmos SDK handles HTTP 429 (too many requests) in most cases by retrying any request that produces a HTTP 429 response. You can even increase the number of retries for the SDK, but you still have a configured maximum. `Denomica.Cosmos.Extensions` takes another approach and retries such requests indefinitely. Even when using `Denomica.Cosmos.Extensions`, you can configure [Cosmos DB .NET SDK v3](https://docs.microsoft.com/azure/cosmos-db/sql/sql-api-sdk-dotnet-standard) with a higher retry count, because this library is completely built on top of the official SDK.

Currently, this is completely invisible to your code, and there are no additional settings or configuration to control this feature.