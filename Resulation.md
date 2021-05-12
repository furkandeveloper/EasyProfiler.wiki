## Summary
EasyProfiler, uses cron jobs when write query logs.
<br/>
EasyProfiler some pre-defined Resulations include.
<br/>
Thanks to resulations is written query logs.
<br/>
**Choose your own resulation;**
```csharp
public enum Resulation
{
    /// <summary>
    /// Low Resulation
    /// </summary>
    [ResulationCron("*/5 * * * *")]
    LOW = 1,
    /// <summary>
    /// Mid. Resulation
    /// </summary>
    [ResulationCron("*/2 * * * *")]
    MEDIUM,
    /// <summary>
    /// High Resulation
    /// </summary>
    [ResulationCron("* * * * *")]
    HIGH
}
```