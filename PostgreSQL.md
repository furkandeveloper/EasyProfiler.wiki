### Usage
Install `EasyProfiler.PostgreSQL` from [Nuget Package](https://www.nuget.org/packages/EasyProfiler.PostgreSQL/)

Initilaze `EasyProfilerDbContext` in `Program.cs` to save the results.
#### Sample
```csharp
builder.Services.AddEasyProfilerDbContext(options =>
{
   options.UseNpgsql(Configuration.GetConnectionString("DefaultConnection"));
}, options=>
{
   options.Resulation = Resulation.HIGH;
});
```
or

```csharp
builder.Services.AddEasyProfilerDbContext(options =>
{
   options.UseNpgsql(Configuration.GetConnectionString("DefaultConnection"));
}, options=>
{
   options.UseCronExpression = true;
   options.CronExpression = "* 1 * * *";
});
```

and `EasyProfilerInterceptor` extensions add for own `DbContext`.

#### Sample
```csharp
builder.Services.AddDbContext<SampleDbContext>(options =>
{
    options.UseNpsql(Configuration.GetConnectionString("DefaultConnection"))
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