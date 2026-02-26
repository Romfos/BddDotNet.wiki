# Description

You can use `IAfterScenario` for create custom logic that will be executed after each scenario:

```csharp
namespace BddDotNet.Scenarios;

public interface IAfterScenario
{
    Task AfterScenarioAsync(ScenarioContext context, Exception? exception);
}
```

# Example of usage

1) Create class with custom logic
```csharp
internal sealed class MyAfterScenario : IAfterScenario
{
    public async Task AfterScenarioAsync(ScenarioContext context, Exception? exception)
    {
        Console.WriteLine($"MyBeforeScenario {context.Scenario}, {context.Feature}");
    }
}
```
2) Register it in `Program.cs` pipeline via ``AfterScenario` extension method on `IServiceCollection`

```csharp
using BddDotNet;
using BddDotNet.Scenarios;
using Microsoft.Testing.Platform.Builder;

var builder = await TestApplication.CreateBuilderAsync(args);

var services = builder.AddBddDotNet();

services.AfterScenario<MyAfterScenario>();

services.SourceGeneratedGherkinScenarios();
services.SourceGeneratedGherkinSteps();

using var testApp = await builder.BuildAsync();
return await testApp.RunAsync();
```

Result:

<img alt="image" src="https://github.com/user-attachments/assets/e543e7b3-fd9a-4af9-a0a9-221d0b910cf2" />