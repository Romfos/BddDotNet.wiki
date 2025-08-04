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

# How to add a scenario

To add a scenario you need to use `Scenario` extension method on this `IServiceCollection`.

For example this is scenario with 3 steps:
```csharp
services.Scenario<Program>("feature1", "scenario1", async context =>
{
    await context.Given("this is given step");
    await context.When("this is when step");
    await context.Then("this is then step");
});
```

# How to add steps

To add a scenario you need to use `Given` or `When` or `Then` extension method on this `IServiceCollection`.

```csharp
services.Given(new("this is given step"), () =>
{
    Console.WriteLine("this is given step");
});

services.When(new("this is when step"), () =>
{
    Console.WriteLine("this is when step");
});

services.Then(new("this is then step"), () =>
{
    Console.WriteLine("this is then step");
});
```

# Conclution

This is example of full content for `Program.cs`

```csharp
using BddDotNet;
using Microsoft.Testing.Platform.Builder;

var builder = await TestApplication.CreateBuilderAsync(args);

var services = builder.AddBddDotNet();

services.Scenario<Program>("feature1", "scenario1", async context =>
{
    await context.Given("this is given step");
    await context.When("this is when step");
    await context.Then("this is then step");
});

services.Given(new("this is given step"), () =>
{
    Console.WriteLine("this is given step");
});

services.When(new("this is when step"), () =>
{
    Console.WriteLine("this is when step");
});

services.Then(new("this is then step"), () =>
{
    Console.WriteLine("this is then step");
});

using var testApp = await builder.BuildAsync();
return await testApp.RunAsync();
```
If you will try to run this application you will see that all 3 steps were executed and this scenario is successfully executed

<img width="999" height="344" alt="image" src="https://github.com/user-attachments/assets/3ebb2531-593c-4d3c-ae61-41b3635d10d6" />

