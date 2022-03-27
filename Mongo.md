## Usage

Install `EasyProfiler.Mongo` from [Nuget Package](https://www.nuget.org/packages/EasyProfiler.Mongo/)

Initilaze `EasyProfilerDbContext` in `Program.cs` to save the results.
#### Sample
```csharp
builder.Services.AddEasyProfilerDbContext(options =>
{
  options.ConnectionString = "mongodb://localhost:27017";
  options.Database = "{yourDatabaseName}";
}, options=>
{
  options.Resulation = EasyProfiler.CronJob.Common.Resulation.HIGH;
});
```

and `EasyProfilerInterceptor` extensions add for own `MongoContext`.

#### Sample
```csharp
public MongoContext(IServiceProvider serviceProvider)
{
    var client = new MongoClient(new MongoClientSettings
    {
        Server = new MongoServerAddress("{yourHost}"),
        ClusterConfigurator = cb =>
        {
            cb.Subscribe<CommandStartedEvent>(e =>
            {
                e.InitilazeStartedEvent(serviceProvider);
            });
            cb.Subscribe<CommandSucceededEvent>(e =>
            {
                e.InitilazeSucceededEvent(serviceProvider);
            });
        }
    });
}
```