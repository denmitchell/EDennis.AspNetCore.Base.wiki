EDennis.AspNetCore.Base provides a WriteableController base class and a ReadonlyController base class.  The WriteableController class is designed to be used with a WriteableRepo (non-temporal version) _where the underlying entity has a simple integer ID_.  The ReadonlyController class is designed to be used with a ReadonlyRepo (non-temporal version), which utilizes a relational database.  This page summarizes the endpoints available for each base controller.

# WriteableController
WriteableController provides base CRUD endpoints, as well as Swagger-friendly endpoints for querying via OData expressions, Dynamic Linq expressions, and DevExtreme.AspNet.Data.DataSourceLoader.

## Type Parameters
WriteableController has two type parameters:

| Type Parameter | Constraints |
| --- | --- |
| `TEntity` | TEntity is a class with a default constructor and implements both IHasSysUser and IHasIntegerId |
| `TContext` | TContext extends Microsoft.EntityFrameworkCore.DbContext |

## Constructor
The WriteableController constructor accepts one argument:
* WriteableRepo<TEntity, TContext> -- any valid WriteableRepo subclass

```C#
public WriteableRepo(WriteableRepo<TEntity, TContext> repo)
```

## Endpoints
WriteableController exposes several endpoints.

| Endpoint | Action Parameters | Description |
| --- | --- | --- |
| /odata | `select, orderBy, filter, expand, skip (int?), top (int?)` | Query by OData |
| /devextreme | `select, sort, filter, skip (int?), take (int?)`, totalSummary, group, groupSummary | Query by DevExtreme |
| /linq | `select, orderBy, where, skip (int?), take (int?)` | Query by OData |
| /linq/async | _(same as /linq)_ | Asynchronous version of /linq |
| /get/{id} | `id (int)` | Query by integer primary key |
| /get/async/{id} | _(same as /get/{id})_ | Asynchronous version of /get/{id} |
| /post | _(none)_ | Post a new object -- requires JSON body |
| /post/async | _(none)_ | Asynchronous version of /post |
| /put/{id} | `id (int)` | Modify by integer primary key -- requires JSON body |
| /put/async/{id} | _(same as /put/{id})_ | Asynchronous version of /put/{id} |
| /delete/{id} | `id (int)` | Delete by integer primary key |
| /delete/async/{id} | _(same as /delete/{id})_ | Asynchronous version of /delete/{id} |


# ReadonlyController
ReadonlyController provides Swagger-friendly endpoints for querying via OData expressions, Dynamic Linq expressions, and DevExtreme.AspNet.Data.DataSourceLoader, as well as Postman-friendly endpoints for calling parameterized stored procedures.

## Type Parameters
ReadonlyController has two type parameters:

| Type Parameter | Constraints |
| --- | --- |
| `TEntity` | TEntity is a class with a default constructor |
| `TContext` | TContext extends Microsoft.EntityFrameworkCore.DbContext |

## Constructor
The ReadonlyController constructor accepts one argument:
* ReadonlyRepo<TEntity, TContext> -- any valid ReadonlyRepo subclass

```C#
public ReadonlyRepo(ReadonlyRepo<TEntity, TContext> repo)
```

## Endpoints
ReadonlyController exposes several endpoints.

| Endpoint | Action Parameters | Description |
| --- | --- | --- |
| /odata | `select, orderBy, filter, expand, skip (int?), top (int?)` | Query by OData |
| /devextreme | `select, sort, filter, skip (int?), take (int?)`, totalSummary, group, groupSummary | Query by DevExtreme |
| /linq | `select, orderBy, where, skip (int?), take (int?)` | Query by OData |
| /linq/async | _(same as /linq)_ | Asynchronous version of /linq |
| /sp | `spName and any number of other parameters` | Query by stored procedure and return a List<dynamic> |
| /sp/async | _(same as /sp/async)_ | Asynchronous version of /sp/async |
| /json | `spName and any number of other parameters` | Query by stored procedure and return a JSON string* |
| /json/async | _(same as /json/async)_ | Asynchronous version of /json/async |

\*The stored procedure must be configured to return JSON as a single varchar column called "Json"

# Expression Examples
Several of the endpoints above have individual query parameters that involve expressions with a specialized syntax.  There are some online resources for learning how to construct these expressions.  In addition, some of the .sql files in the EDennis.Samples.Colors2Api.Tests project have example expressions.

## OData Expressions Help
* [https://www.odata.org/documentation/odata-version-2-0/uri-conventions/](https://www.odata.org/documentation/odata-version-2-0/uri-conventions/)
* [https://www.odata.org/getting-started/basic-tutorial/](https://www.odata.org/getting-started/basic-tutorial/)
* [http://docs.oasis-open.org/odata/odata/v4.0/odata-v4.0-part2-url-conventions.html](http://docs.oasis-open.org/odata/odata/v4.0/odata-v4.0-part2-url-conventions.html)

## Dynamic Linq Expressions Help
* [https://github.com/StefH/System.Linq.Dynamic.Core](https://github.com/StefH/System.Linq.Dynamic.Core)
* [https://github.com/StefH/System.Linq.Dynamic.Core/wiki/Dynamic-Expressions#expression-language](https://github.com/StefH/System.Linq.Dynamic.Core/wiki/Dynamic-Expressions#expression-language)

## DevExtreme Expressions Help
* [https://js.devexpress.com/Documentation/ApiReference/Data_Layer/CustomStore/LoadOptions/](https://js.devexpress.com/Documentation/ApiReference/Data_Layer/CustomStore/LoadOptions/)