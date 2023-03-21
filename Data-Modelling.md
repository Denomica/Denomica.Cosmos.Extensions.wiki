The `Denomica.Cosmos.Extensions` library exposes the following classes that you can use as base for your data models for Cosmos DB.

## `DocumentBase` Class

The `DocumentBase` class is the base class for the other classes described here. It exposes a minimal set of properties in addition to protected methods that you use in your derived model classes.

It also provides a property bag where you can store the values of the properties in your derived classes. The benefit of using the property bag is that it automatically tracks what properties have changed.

The table below describes the properties exposed by the DocumentBase class.

|Name|Type|Description|
|----|----|-----------|
|`Id`|`string`|Every document stored in Cosmos DB has an `id` attribute.|
|`Type`|`string`|The type of the document. Defaults to the name of the class, but you can specify the type yourself in your derived classes, for instance by overriding this property.|


## `TimestampedDocumentBase` Class

The `TimestampedDocumentBase` inherits from the `DocumentBase` class and adds two timestamp properties, `Created` and `Modified`.

> Note. You are responsible for managing these timestamps in your application before you stored the in your Cosmos DB container.

## `SyntheticPartitionKeyDocument` Class

Partitioning is an important factor when designing applications that store data in Cosmos DB. When you create a container in Cosmos DB, you must always select the path in your JSON documents that contain the partitioning key that Cosmos DB uses for partitioning. That path is represented by a property in your model classes.

You can only select one path, so it can often be pretty hard to figure out which path or property you should choose. This is where the [synthetic partition key design pattern](https://learn.microsoft.com/azure/cosmos-db/nosql/synthetic-partition-keys) comes in handy.

Following that pattern, you have one property in your data model that is shared across all your model classes, and provides you with a mechanism where you have better control on the value in the partition key.

This is provided by the `SyntheticPartitionKeyDocument` with the help of the following elements.

### The `Partition` Property

The `Partition` property can store any string that you want to use when partitioning your documents. You don't set the value directly, but use attributes to decorate the properties in your model classes that are included in the partition key.

### The `PartitionKeyPropertyAttribute` Attribute

When you design your data model, you decorate the properties you want to be included in the partition key using the `PartitionKeyPropertyAttribute` attribute.

### Synthetic Partition Key Samples

The code samples below show you how you can leverage the `SyntheticPartitionKeyDocument` class in your data model to produce the partition keys you want.

``` C#
using Denomica.Cosmos.Extensions.Model

public class Person : SyntheticPartitionKeyDocument
{
        public string FirstName
        {
            get { return this.GetProperty<string>(nameof(FirstName)); }
            set { this.SetProperty(nameof(FirstName), value); }
        }

        [PartitionKeyProperty(1)]
        public string LastName
        {
            get { return this.GetProperty<string>(nameof(LastName)); }
            set { this.SetProperty(nameof(LastName), value); }
        }

        [PartitionKeyProperty(0)]
        public override string Type
        {
            get => base.Type; 
            set => base.Type = value; 
        }
}
```

If you would create an instance of this `Person` class for *Ray Handsome* and store it in your Cosmos DB container, the JSON document would look like shown below.

``` JSON
{
    "id": "0b9158e5-e4c0-4c63-a2b9-244ac56472a6",
    "type": "Person",
    "firstName": "Ray",
    "lastName": "Handsome",
    "partition": "Person/Handsome"
}
```

With this, you can build your data models easily, and effectively control the value for your partition keys.
