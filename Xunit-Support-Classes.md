EDennis.AspNetCore.Base provides a number of abstract Xunit test classes and supporting classes for performing various kinds of Xunit integration tests.  There are four broad categories of integration tests supported: (1) Repo Tests, which directly test repo class methods; (2) Controller Tests, which directly test controller methods (actions); (3) ApiClient Tests, which directly test ApiClient methods; and (4) Endpoint Tests, which test an API endpoint.  Only the Endpoint Tests make use of the Microsoft's WebApplicationFactory.  All other tests use special factory classes that do not derive from WebApplicationFactory.

# Repo Tests

Four abstract classes provide support for testing repo methods.  There is one abstract class for each of the four types of repos.

## ReadonlyRepoTests Class

This class instantiates a ReadonlyRepo for use in directly testing the repo's public methods.  The instantiated repo is exposed as a property called Repo.

### Type Parameters
ReadonlyRepoTests has three type parameters.

| Type Parameter | Constraints |
| --- | --- |
| `TRepo`<img width=250/> | The type of the instantiate repo, which must extend ReadonlyRepo<TEntity,TContext> |
| `TEntity` | TEntity is a class with a default constructor |
| `TContext` | TContext extends Microsoft.EntityFrameworkCore.DbContext |

### Constructor
ReadonlyRepoTests has a single constructor with two arguments.

| Parameter | Description |
| --- | --- |
| `ITestOutputHelper output`<img width=250/> | The Xunit helper class for piping messages to the test output console |
| `ConfigurationFactory<TRepo> fixture` | A class for finding the applicable appsettings.Development.json file and generating an IConfiguration from that file |

### Properties
ReadonlyRepoTests exposes two public properties.

| Property | Description |
| --- | --- |
| `public TRepo Repo`<img width=250/> | Provides direct access to the Repo object |
| `public ITestOutputHelper Output` | The Xunit.Abstractions helper object for writing to the test output console |

### Example
```C#
public class TodoRepoTests : ReadonlyRepoTests<
                   TodoRepo, Todo, TodoContext> {
        public TodoRepoTests(ITestOutputHelper output, 
                ConfigurationFactory<TodoRepo> fixture)
            : base(output, fixture) { }
 // test methods...
}
```
### Example
[StateAgencyBackgroundCheckRepoTests](https://github.com/denmitchell/EDennis.AspNetCore.Base/blob/master/EDennis.Samples.Hr.InternalApi2.Tests/StateAgencyBackgroundCheckRepoTests.cs)


## ReadonlyTemporalRepoTests Class

This class instantiates a ReadonlyTemporalRepo for use in directly testing the repo's public methods.  The instantiated repo is exposed as a property called Repo.

### Type Parameters
ReadonlyTemporalRepoTests has four type parameters.

| Type Parameter | Constraints |
| --- | --- |
| `TRepo` | The type of the instantiate repo, which must extend ReadonlyRepo<TEntity,TContext> |
| `TEntity` | TEntity is a class with a default constructor and implements IEFCoreTemporalModel |
| `TContext` | TContext extends Microsoft.EntityFrameworkCore.DbContext (for current records) |
| `THistoryContext` | THistoryContext extends Microsoft.EntityFrameworkCore.DbContext (for history records) |

### Constructor
ReadonlyTemporalRepoTests has a single constructor with two arguments.

| Parameter | Description |
| --- | --- |
| `ITestOutputHelper output`<img width=250/> | The Xunit helper class for piping messages to the test output console |
| `ConfigurationFactory<TRepo> fixture` | A class for finding the applicable appsettings.Development.json file and generating an IConfiguration from that file |

### Properties
ReadonlyTemporalRepoTests exposes two public properties.

| Property | Description |
| --- | --- |
| `public TRepo Repo`<img width=250/> | Provides direct access to the Repo object |
| `public ITestOutputHelper Output` | The Xunit.Abstractions helper object for writing to the test output console |

### Example
```C#
public class TodoRepoTests : ReadonlyTemporalRepoTests<
            TodoRepo, Todo, TodoContext, TodoHistoryContext> {
        public TodoRepoTests(ITestOutputHelper output, 
                ConfigurationFactory<TodoRepo> fixture)
            : base(output, fixture) { }
 // test methods...
}
```
### Example
[FederalAgencyBackgroundCheckRepoTests](https://github.com/denmitchell/EDennis.AspNetCore.Base/blob/master/EDennis.Samples.Hr.InternalApi2.Tests/FederalAgencyBackgroundCheckRepoTests.cs)


## WriteableRepoTests Class

This class instantiates a WriteableRepo for use in directly testing the repo's public methods.  The instantiated repo is exposed as a property called Repo.

### Type Parameters
WriteableRepoTests has three type parameters.

| Type Parameter | Constraints |
| --- | --- |
| `TRepo` | The type of the instantiate repo, which must extend WriteableRepo<TEntity,TContext> |
| `TEntity` | TEntity is a class with a default constructor |
| `TContext` | TContext extends Microsoft.EntityFrameworkCore.DbContext |

### Constructor
WriteableRepoTests has a single constructor with two required arguments and one optional argument.

| Parameter | Required? | Description |
| --- | --- | --- |
| `ITestOutputHelper output`<img width=250/> | Yes | The Xunit helper class for piping messages to the test output console |
| `ConfigurationFactory<TRepo> fixture` | Yes | A class for finding the applicable appsettings.Development.json file and generating an IConfiguration from that file |
| `string userName` | No | The SysUser value to attached to the updated record (default = "tester@example.org") |

### Properties
WriteableRepoTests exposes three public properties.

| Property | Description |
| --- | --- |
| `public TRepo Repo`<img width=250/> | Provides direct access to the Repo object |
| `public ITestOutputHelper Output` | The Xunit.Abstractions helper object for writing to the test output console |
| `public string InstanceName` | The generated name of the in-memory database (a GUID string) |

### Example
```C#
public class TodoRepoTests : WriteableRepoTests<
                   TodoRepo, Todo, TodoContext> {
        public TodoRepoTests(ITestOutputHelper output, 
                ConfigurationFactory<TodoRepo> fixture, "bob@example.org")
            : base(output, fixture) { }
 // test methods...
}
```
### Example
[AgencyOnlineCheckRepoTests](https://github.com/denmitchell/EDennis.AspNetCore.Base/blob/master/EDennis.Samples.Hr.InternalApi2.Tests/AgencyOnlineCheckRepoTests.cs)


## WriteableTemporalRepoTests Class

This class instantiates a WriteableTemporalRepo for use in directly testing the repo's public methods.  The instantiated repo is exposed as a property called Repo.

### Type Parameters
WriteableTemporalRepoTests has four type parameters.

| Type Parameter | Constraints |
| --- | --- |
| `TRepo` | The type of the instantiate repo, which must extend WriteableTemporalRepo<TEntity,TContext> |
| `TEntity` | TEntity is a class with a default constructor |
| `TContext` | TContext extends Microsoft.EntityFrameworkCore.DbContext (for current records) |
| `THistoryContext` | THistoryContext extends Microsoft.EntityFrameworkCore.DbContext (for history records) |

### Constructor
WriteableTemporalRepoTests has a single constructor with two required arguments and one optional argument.

| Parameter | Required? | Description |
| --- | --- | --- |
| `ITestOutputHelper output`<img width=250/> | Yes | The Xunit helper class for piping messages to the test output console |
| `ConfigurationFactory<TRepo> fixture` | Yes | A class for finding the applicable appsettings.Development.json file and generating an IConfiguration from that file |
| `string userName` | No | The SysUser value to attached to the updated record (default = "tester@example.org") |

### Properties
WriteableTemporalRepoTests exposes four public properties.

| Property | Description |
| --- | --- |
| `public TRepo Repo` | Provides direct access to the Repo object |
| `public ITestOutputHelper Output` | The Xunit.Abstractions helper object for writing to the test output console |
| `public string InstanceName` | The generated name of the in-memory database (current records) |
| `public string HistoryInstanceName` | The generated name of the in-memory database (history records) |

### Example
```C#
public class TodoRepoTests : WriteableTemporalRepoTests<
                   TodoRepo, Todo, TodoContext, TodoHistoryContext> {
        public TodoRepoTests(ITestOutputHelper output, 
                ConfigurationFactory<TodoRepo> fixture, "alice@example.org")
            : base(output, fixture) { }
 // test methods...
}
```
### Example
[AgencyInvestigatorCheckRepoTests](https://github.com/denmitchell/EDennis.AspNetCore.Base/blob/master/EDennis.Samples.Hr.InternalApi2.Tests/AgencyInvestigatorCheckRepoTests.cs)

# Controller Tests

EDennis.AspNetCore.Base does not provide any base test classes for testing controller methods directly.  Instead, the library provides factory classes that make it easy to instantiate controllers with Repo or ApiClient dependencies in their constructors.  The factory classes provide flexibility over base classes -- allowing the developer to inject _any number and kind_ of Repo classes and _any number and kind_ of ApiClient classes into a controller for testing. 

## TestRepoFactory Class

The TestRepoFactory class provides static methods for instantiating each of the four kinds of repos (readonly, readonly-temporal, writeable, and writeable-temporal), as well as for retrieving the in-memory database name (instance name). 

### Methods

| Type Parameter | Constraints |
| --- | --- |
| `TRepo` | The type of the instantiate repo, which must extend WriteableTemporalRepo<TEntity,TContext> |
| `TEntity` | TEntity is a class with a default constructor |
| `TContext` | TContext extends Microsoft.EntityFrameworkCore.DbContext (for current records) |
| `T` | T is any class in the project that holds the relevant appsettings.Development.json (can be TRepo) |

| Method |
| --- | 
| `public TRepo CreateReadonlyRepo<TRepo,TEntity,TContext,T>(ConfigurationFactory<T> fixture)` |
| `public TRepo CreateReadonlyTemporalRepo<TRepo,TEntity,TContext,THistoryContext, T>(ConfigurationFactory<T> fixture)` |
| `public TRepo CreateWriteableRepo<TRepo,TEntity,TContext,T>(ConfigurationFactory<T> fixture, string testUser = DEFAULT_USER)` |
| `public TRepo CreateReadonlyRepo<TRepo,TEntity,TContext,THistoryContext,T>(ConfigurationFactory<T> fixture, string testUser = DEFAULT_USER)` |

_(to be continued)_

## TestApiClientFactory Class
_(to be continued)_

# ApiClient Tests
_(to be continued)_

## ReadonlyApiClientTests Class
_(to be continued)_
## WriteableApiClientTests Class
_(to be continued)_

# Endpoint Tests
_(to be continued)_

## ReadonlyEndpointTests Class
_(to be continued)_
## ReadonlyTemporalEndpointTests Class
_(to be continued)_
## WriteableEndpointTests Class
_(to be continued)_
## WriteableTemporalEndpointTests Class 
_(to be continued)_

# Other Factory and Support Classes
_(to be continued)_
## ConfigurationFactory Class
_(to be continued)_
## ConfiguringWebApplicationFactory Class
_(to be continued)_
## ApiLauncherFactory Class
_(to be continued)_
## TestHttpClientFactory Class
_(to be continued)_
## ClassInfo Class 
_(to be continued)_
