# About Microsoft.Testing.Platform

BddDotNet is based on Microsoft.Testing.Platform. [Read more about Microsoft.Testing.Platform](https://learn.microsoft.com/en-us/dotnet/core/testing/microsoft-testing-platform-intro?tabs=dotnetcli)

Typical empty Microsoft.Testing.Platform app looks like:
```csharp
using Microsoft.Testing.Platform.Builder;

var builder = await TestApplication.CreateBuilderAsync(args);
using var testApp = await builder.BuildAsync();
return await testApp.RunAsync();
```

To configure BddDotNet you need to use `AddBddDotNet` extension method

```csharp
using BddDotNet;
using Microsoft.Testing.Platform.Builder;

var builder = await TestApplication.CreateBuilderAsync(args);

var services = builder.AddBddDotNet(); // new line

using var testApp = await builder.BuildAsync();
return await testApp.RunAsync();
```

This method will return `IServiceCollection` instance for further configuration
