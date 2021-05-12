## Usage
Install `EasyProfiler.SQLServer` from [Nuget Package](https://www.nuget.org/packages/EasyProfiler.SQLServer/)

Initilaze `EasyProfilerDbContext` in `Startup.cs` to save the results.
#### Sample
```csharp
services.AddEasyProfilerDbContext(options =>
{
   options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection"));
}, options=>
{
   options.Resulation = Resulation.HIGH;
});
```

or

```csharp
services.AddEasyProfilerDbContext(options =>
{
   options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection"));
}, options=>
{
   options.UseCronExpression = true;
   options.CronExpression = "* 1 * * *";
});
```

and `EasyProfilerInterceptor` extensions add for own `DbContext`.

#### Sample
```csharp
services.AddDbContext<OwnDbContext>(options =>
{
    options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection"))
    .AddEasyProfiler(services);
});
```

### Migrations
Use the `ApplyEasyProfilerSQLServer` extension method for pending migrations.

#### Sample

```csharp
public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
{
    app.ApplyEasyProfilerSQLServer();
}
```