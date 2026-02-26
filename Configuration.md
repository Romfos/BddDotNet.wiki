# BddDotNet configuration

You can use `Configure` extension with configuration properties to configure framework behavior. 
Example:

```cs
services.Configure(new BddDotNetOptions()
{
    MaxConcurrentTasks = 5
});
```

## Concurrent execution

> [!WARNING]
> This feature now in preview mode and could be changed in future

You can run scenarios in concurrent mode via `MaxConcurrentTasks` property:
```cs
services.Configure(new() { MaxConcurrentTasks = 5 });
```

