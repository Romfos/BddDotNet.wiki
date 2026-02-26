# Description

You can use `IAfterStep` for create custom logic that will be executed after each step:

```csharp
namespace BddDotNet.Steps;

public interface IAfterStep
{
    Task AfterStepAsync(StepContext context, Exception? exception);
}
```

# Example of usage

1) Create class with custom logic
```csharp
internal sealed class MyAfterStep : IAfterStep
{
    public async Task AfterStepAsync(StepContext context, Exception? exception)
    {
        Console.WriteLine($"MyAfterStep {context.Type}, {context.Text}");
    }
}
```
2) Register it in `Program.cs` pipeline via `AfterStep` extension method on `IServiceCollection`

```csharp
using BddDotNet;
using BddDotNet.Steps;
using Microsoft.Testing.Platform.Builder;

var builder = await TestApplication.CreateBuilderAsync(args);

var services = builder.AddBddDotNet();

services.AfterStep<MyAfterStep>();

services.SourceGeneratedGherkinScenarios();
services.SourceGeneratedGherkinSteps();

using var testApp = await builder.BuildAsync();
return await testApp.RunAsync();
```

Result:

<img alt="image" src="https://github.com/user-attachments/assets/23572dd0-271b-4fff-89f2-f84bedb1a049" />
