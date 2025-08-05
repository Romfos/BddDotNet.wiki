# How to enable gherkin support

0. **Prerequisites**. Setup BddDotNet project
1. Add `BddDotNet.Gherkin.SourceGenerator` nuget package
```
<PackageReference Include="BddDotNet.Gherkin.SourceGenerator" Version="1.0.0-beta2" />
```
1. Add using directive with you assembly name to `Program.cs` file
2. Use `SourceGeneratedGherkinScenarios` and `SourceGeneratedGherkinSteps` extensions for configuration

Example:

<img width="543" height="229" alt="image" src="https://github.com/user-attachments/assets/0307027f-028f-4101-91bf-8baf41358c61" />

# How it works

Every time when you try to build your current project source generator will produce these method with content like this:

```csharp
using BddDotNet;
using Microsoft.Extensions.DependencyInjection;

namespace DemoApp;
public static partial class GherkinSourceGeneratorExtensions
{
    public static partial void SourceGeneratedGherkinScenarios(this IServiceCollection services)
    {
        services.Scenario("DemoApp", "DemoApp", "Feature1", "demo scenario", """E:\dev\BDDNugetTest\BDDNugetTest\Features\Feature1.feature""", 6, async context =>
        {
#line (7, 5) - (8, 1) 12 "E:\dev\BDDNugetTest\BDDNugetTest\Features\Feature1.feature"
            await context.Given("""this is simple given step""");
#line (8, 5) - (9, 1) 12 "E:\dev\BDDNugetTest\BDDNugetTest\Features\Feature1.feature"
            await context.When("""this is simple when step""");
#line (9, 5) - (10, 1) 12 "E:\dev\BDDNugetTest\BDDNugetTest\Features\Feature1.feature"
            await context.Then("""this is simple then step""");
#line default
        });
    }
}
```

```csharp
using BddDotNet;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;

namespace DemoApp;
public static partial class GherkinSourceGeneratorExtensions
{
    public static partial void SourceGeneratedGherkinSteps(this IServiceCollection services)
    {
        services.TryAddScoped<global::DemoApp.Steps.Steps>();
        services.Given(new("this is simple given step"), services => services.GetRequiredService<global::DemoApp.Steps.Steps>().Step1);
        services.When(new("this is simple when step"), services => services.GetRequiredService<global::DemoApp.Steps.Steps>().Step2);
        services.Then(new("this is simple then step"), services => services.GetRequiredService<global::DemoApp.Steps.Steps>().Step3);
    }
}
```