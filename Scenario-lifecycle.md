# Description

You can write custom code for scenario lifecycle via following interfaces:

```csharp
namespace BddDotNet.Scenarios;

public interface IBeforeScenario
{
    Task BeforeScenarioAsync(ScenarioContext context);
}
```
```csharp
namespace BddDotNet.Scenarios;

public interface IAfterScenario
{
    Task AfterScenarioAsync(ScenarioContext context, Exception? exception);
}
```

# When it could be useful

IBeforeScenario and IAfterScenario are two public interfaces that you can use for create custom logic that will be execute before and after scenario 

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

internal sealed class MyAfterScenario : IAfterScenario
{
    public async Task AfterScenarioAsync(ScenarioContext context, Exception? exception)
    {
        Console.WriteLine($"MyBeforeScenario {context.Scenario}, {context.Feature}");
    }
}
```
2) Register it in `Program.cs` pipeline via `ArgumentTransformation` extension method on `IServiceCollection`

```csharp
using BddDotNet;
using BddDotNet.Scenarios;
using Microsoft.Testing.Platform.Builder;

var builder = await TestApplication.CreateBuilderAsync(args);

var services = builder.AddBddDotNet();

services.BeforeScenario<MyBeforeScenario>();
services.AfterScenario<MyAfterScenario>();

services.SourceGeneratedGherkinScenarios();
services.SourceGeneratedGherkinSteps();

using var testApp = await builder.BuildAsync();
return await testApp.RunAsync();
```

Result:
<img width="718" height="279" alt="image" src="https://github.com/user-attachments/assets/6411786e-14da-40d6-b4c2-237c9579cdfa" />

