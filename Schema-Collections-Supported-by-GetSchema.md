`DbConnection.GetSchema` retrieves schema information about the database that is currently connected. For background, see MSDN on [GetSchema and Schema Collections](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/getschema-and-schema-collections) and [Common Schema Collections](https://docs.microsoft.com/en-us/dotnet/framework/data/adonet/common-schema-collections).

`MySqlConnection.GetSchema` supports a limited number of the schemas returned by Connector/NET.

* `MetaDataCollections`—information about available schemas
* `DataTypes`—information about available data types; see [[details|DataTypes Schema Collection]]
* `Procedures`—information about stored procedures
* `ReservedWords`—information about reserved words in the server's SQL syntax

The `GetSchema(string, string[])` overload that specifies restrictions is not supported.

