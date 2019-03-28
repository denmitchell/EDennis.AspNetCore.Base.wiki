This class is a generic implementation of Microsoft.EntityFrameworkCore.Design.IDesignTimeDbContextFactory.  The class makes it easier to use Entity Framework Migrations with DbContext classes that have only a single constructor taking DbContextOptions<SomeDbContext> as a parameter.  

**Special Note**: The class targets SQL Server only, and it requires the following NuGet package: [EDennis.MigrationsExtensions](https://github.com/denmitchell/EDennis.MigrationsExtensions)

### Usage Steps
1. Create a subclass of MigrationsExtensionsDbContextDesignTimeFactory, where the type parameter is the name of your DbContext class.
2. Create a ConnectionStrings object in appsettings.Development.json and add a property whose key is the name of your DbContext class and whose value is the connection string. 

### Example 
```C#
    public class AgencyInvestigatorCheckContextDesignTimeFactory :
        MigrationsExtensionsDbContextDesignTimeFactory<AgencyInvestigatorCheckContext> { }
```