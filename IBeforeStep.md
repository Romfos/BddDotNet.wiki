# Description

You can use `IBeforeStep` for create custom logic that will be executed before each step:

```csharp
namespace BddDotNet.Steps;

public interface IBeforeStep
{
    Task BeforeStepAsync(StepContext context);
}
```

# Example of usage

1) Create class with custom logic
```csharp
internal sealed class MyBeforeStep : IBeforeStep
{
    public async Task BeforeStepAsync(StepContext context)
    {
        Console.WriteLine($"MyBeforeStep {context.Type}, {context.Text}");
    }
}
```
2) Register it in `Program.cs` pipeline via `BeforeStep` extension method on `IServiceCollection`

```csharp
using BddDotNet;
using BddDotNet.Steps;
using Microsoft.Testing.Platform.Builder;

var builder = await TestApplication.CreateBuilderAsync(args);

var services = builder.AddBddDotNet();

services.BeforeStep<MyBeforeStep>();

services.SourceGeneratedGherkinScenarios();
services.SourceGeneratedGherkinSteps();

using var testApp = await builder.BuildAsync();
return await testApp.RunAsync();
```

Result:

<img alt="image" src="https://github.com/user-attachments/assets/82ee155c-87e0-4c54-bc9b-4aec710bfd0d" />
