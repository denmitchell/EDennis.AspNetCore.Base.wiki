(Under construction)

The EDennis.AspNetCore.Base library supports two abstraction patterns which, in multi-tier applications, represent a parallel architecture of sorts.

The first abstraction pattern, the repository, provides a light wrapper around Entity Framework operations.  With the repository pattern, read and write operations on a database are exposed as regular POCO methods.  Operations such as inserting, updating, and deleting and automatically saved. When relevant, temporal operations (e.g., saving to a history table) are performed automatically.  In web applications or APIs, repositories are dependency injected into controllers, which invoke the repository methods.  For more information on the repository pattern, see [Pro ASP.NET Core MVC](https://www.apress.com/us/book/9781484203972) and [Pro Entity Framework Core 2 for ASP.NET Core MVC](https://www.apress.com/us/book/9781484234341) by Adam Freeman.

The second abstraction pattern, the API client (sometimes called a service proxy), provides a wrapper around HttpClient operations.  With the API client pattern, calls to GET, POST, PUT, and DELETE endpoints of an API are exposed as regular POCO events, just like repository methods.  In web applications or APIs, API clients are dependency injected into controllers, which invoke the API client methods.  For more information on API clients, see Steve Gordon's post on [HttpClientFactory and Typed Clients](https://www.stevejgordon.co.uk/httpclientfactory-named-typed-clients-aspnetcore)

The benefits of abstraction in programming are well-known.  In brief, by hiding implementation details behind a functional interface, abstractions such as repositories and API clients make it much easier for consuming code (e.g., controller methods) to perform various actions and also allow implementation details to change without changing the consuming code. 

![Parallel Architecture Image](https://github.com/denmitchell/EDennis.AspNetCore.Base/blob/master/ParallelArchitecture.jpg)
