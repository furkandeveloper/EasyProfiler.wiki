## Usage
Install `EasyProfiler.SQLServer` from [Nuget Package](https://www.nuget.org/packages/EasyProfiler.SQLServer/)

Initilaze `EasyProfilerDbContext` in `Program.cs` to save the results.
#### Sample
```csharp
builder.Services.AddEasyProfilerDbContext(options =>
{
   options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection"));
}, options=>
{
   options.Resulation = Resulation.HIGH;
});
```

or

```csharp
builder.Services.AddEasyProfilerDbContext(options =>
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
builder.Services.AddDbContext<OwnDbContext>(options =>
{
    options.UseSqlServer(Configuration.GetConnectionString("DefaultConnection"))
    .AddEasyProfiler(services);
});
```

### Migrations
Use the `MigrateEasyProfiler` extension method for pending migrations.

#### Sample

```csharp
var app = builder.Build();

app.MigrateEasyProfiler();
```