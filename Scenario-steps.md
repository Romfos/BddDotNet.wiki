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

# Fallback

You can use `Fallback` extension to execute code in case if no relevant step found:

```cs
services.Scenario("feature1", "scenario1", async scenario =>
{
    await scenario.Given("this is given step");
    await scenario.Then("this is stpe without handler");
});

services.Given(new("this is given step"), () =>
{
    Console.WriteLine("This is the given step.");
});

services.Fallback(async context =>
{
    Console.WriteLine($"This is fallback for `{context.Type} {context.Text}`");
});
```

Result:

<img alt="image" src="https://github.com/user-attachments/assets/ee67ffec-8acb-498c-8eae-a1b54827e49b" />


# Gherkin data table argument

You can use tables is gherkin to pass data arguments

```gherkin
When set following values:
| Name                  | Value      |
| checkout > first name | first_name |
| checkout > last name  | last_name  |
```

As the result you can get this data in step as last `string[][]` argument

```csharp
[When(@"set following values:")]
public async Task WhenSetFollowingValuesToFields(string[][] values)
{
    foreach (var (path, value) in values.AsNameValueTable())
    {
        await routingService.GetComponent<ISetValue<string>>(path).SetValueAsync(value);
    }
}
```

