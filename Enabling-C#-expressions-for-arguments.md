# Description

There some cases when could be useful to use C# expressions in gherkin scenario. For example:

```gherkin
Feature: Bootstrap

Scenario: checkout form validation test
    Given navigate to '@HomePageUrl'
    When set following values:
    | Name                  | Value      |
    | checkout > first name | first_name |
    | checkout > last name  | last_name  |
```

`@HomePageUrl` here is a C# expression

# How to enable it

1) You need to install `BddDotNet.Gherkin.CSharpExpressions` nuget package

```csproj
<PackageReference Include="BddDotNet.Gherkin.CSharpExpressions" Version="1.0.0-beta6" />
```
2) Create class with required fields\methods\properties that will be accessible in scenario. For example
```csharp
namespace PlaywrightApp;

public sealed class Expressions
{
    public string HomePageUrl { get; } = "https://getbootstrap.com/docs/4.3/examples/checkout/";
}
```
3) Call `CSharpExpressions<TypeWithExpressisns>()` extension method on `IServiceCollection` type in Program.cs
```csharp
using BddDotNet;
using BddDotNet.Gherkin.CSharpExpressions;
using Microsoft.Testing.Platform.Builder;
using PlaywrightApp;

var builder = await TestApplication.CreateBuilderAsync(args);

var services = builder.AddBddDotNet();
services.CSharpExpressions<Expressions>();

using var testApp = await builder.BuildAsync();
return await testApp.RunAsync();
```
# Impact

It uses Roslyn api from `Microsoft.CodeAnalysis.CSharp.Scripting` nuget package. Some important moments:
1) Unfortunately this package is not AOT\Trimmed compatible. By this reason this feature cannot be used is AOT\Trimmed applications.
2) Another important moment is that this C# parser is not super fast and `< 1 milisecond` execution time is not possible. Use it only when you need it

