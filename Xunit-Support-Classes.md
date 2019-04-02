EDennis.AspNetCore.Base provides a number of abstract Xunit test classes and supporting classes for performing various kinds of Xunit integration tests.  There are four broad categories of integration tests supported: (1) Repo Tests, which directly test repo class methods; (2) Controller Tests, which directly test controller methods (actions); (3) ApiClient Tests, which directly test ApiClient methods; and (4) Endpoint Tests, which test an API endpoint.  Only the Endpoint Tests make use of the Microsoft's WebApplicationFactory.  All other tests use special factory classes that do not derive from WebApplicationFactory.

# Repo Tests

Four abstract classes provide support for testing repo methods.  There is one abstract class for each of the four types of repos.

## ReadonlyRepoTests Class

This class instantiates a ReadonlyRepo for use in directly testing the repo's public methods.  The instantiated repo is exposed as a property called Repo.

### Type Parameters
ReadonlyRepoTests has three type parameters.

| Type Parameter | Constraints |
| --- | --- |
| `TRepo` | The type of the instantiate repo, which must extend ReadonlyRepo<TEntity,TContext> |
| `TEntity` | TEntity is a class with a default constructor and implements IEFCoreTemporalModel |
| `TContext` | TContext extends Microsoft.EntityFrameworkCore.DbContext |

### Constructor
ReadonlyRepoTests has a single constructor with two arguments.

| Parameter | Description |
| --- | --- |
| `ITestOutputHelper output` | The Xunit helper class for piping messages to the test output console |
| `ConfigurationFactory<TRepo> fixture` | A class for finding the applicable appsettings.Development.json file and generating an IConfiguration from that file |

### Properties
ReadonlyRepoTests exposes one public property, the repo itself.

| Property | Description |
| --- | --- |
| `public TRepo Repo` | Provides direct access to the Repo object |

### Example
```C#
public class TodoRepoTests : ReadonlyRepoTests<TodoRepo, Todo, TodoContext> {
        public TodoRepoTests(ITestOutputHelper output, 
                ConfigurationFactory<TodoRepo> fixture): base(output, fixture) { }
 // test methods...
}
```
### Example
[StateAgencyBackgroundCheckRepoTests](https://github.com/denmitchell/EDennis.AspNetCore.Base/blob/master/EDennis.Samples.Hr.InternalApi2.Tests/StateAgencyBackgroundCheckRepoTests.cs)


## ReadonlyTemporalRepoTests Class
_(to be continued)_
## WriteableRepoTests Class
_(to be continued)_
## WriteableTemporalRepoTests Class
_(to be continued)_

# Controller Tests
_(to be continued)_
## TestRepoFactory Class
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
