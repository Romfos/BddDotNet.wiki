# Description

Scenario steps are handlers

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

# Step arguments

Steps could have an arguments

```csharp
services.Then(new("this is given step with argument '(.*)'"), (string argument) =>
{
    Console.WriteLine(argument);
});
```

Scenario:

```csharp
services.Scenario<ScenarioTests>("feature1", "scenario1", async context =>
{
    await context.Given("this is given step with argument 'abcd'");
});
```



