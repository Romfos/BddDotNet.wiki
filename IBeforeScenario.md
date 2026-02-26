# Description

You can use `IBeforeScenario` for create custom logic that will be executed before each scenario:

```csharp
namespace BddDotNet.Scenarios;

public interface IBeforeScenario
{
    Task BeforeScenarioAsync(ScenarioContext context);
}
```

# Example of usage

1) Create class with custom logic
```csharp
internal sealed class MyBeforeScenario : IBeforeScenario
{
    public async Task BeforeScenarioAsync(ScenarioContext context)
    {
        Console.WriteLine($"MyBeforeScenario {context.Scenario}, {context.Feature}");
    }
}
```
2) Register it in `Program.cs` pipeline via `BeforeScenario` extension method on `IServiceCollection`

```csharp
using BddDotNet;
using BddDotNet.Scenarios;
using Microsoft.Testing.Platform.Builder;

var builder = await TestApplication.CreateBuilderAsync(args);

var services = builder.AddBddDotNet();

services.BeforeScenario<MyBeforeScenario>();

services.SourceGeneratedGherkinScenarios();
services.SourceGeneratedGherkinSteps();

using var testApp = await builder.BuildAsync();
return await testApp.RunAsync();
```

Result:

<img alt="image" src="https://github.com/user-attachments/assets/f5db2799-7dda-43c1-85f2-b96b332a4b3b" />


