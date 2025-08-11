0. Before project setup make sure that you install requried prerequisites: [Prerequisites](https://github.com/Romfos/BddDotNet/wiki/Prerequisites)
1. Create new Console application in Visual Studio or via .NET cli

<img width="893" height="601" alt="image" src="https://github.com/user-attachments/assets/f5147fd8-32d5-481e-b038-9974ac0f965a" />

2. Install required nuget packages
- https://www.nuget.org/packages/BddDotNet
- https://www.nuget.org/packages/BddDotNet.Gherkin.SourceGenerator

As the result your .NET project file should looks like:
```csproj
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<TargetFrameworks>net8.0</TargetFrameworks>
		<OutputType>Exe</OutputType>
		<ImplicitUsings>enable</ImplicitUsings>
		<Nullable>enable</Nullable>
	</PropertyGroup>

	<ItemGroup>
		<PackageReference Include="BddDotNet" Version="1.0.0" />
		<PackageReference Include="BddDotNet.Gherkin.SourceGenerator" Version="1.0.0">
			<PrivateAssets>all</PrivateAssets>
			<IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
		</PackageReference>
	</ItemGroup>

</Project>
```

3. Configure test application in Program.cs. Example
```csharp
using BddDotNet;
using Microsoft.Testing.Platform.Builder;

var builder = await TestApplication.CreateBuilderAsync(args);

var services = builder.AddBddDotNet();
services.SourceGeneratedGherkinScenarios();
services.SourceGeneratedGherkinSteps();

using var testApp = await builder.BuildAsync();
return await testApp.RunAsync();
```

4. Adding `*.feature` files

For example you can add `Feature1.feature` file in your application with following content:
```gherkin
Feature: Feature1

A short summary of the feature

@tag1
Scenario: demo scenario
    Given this is simple given step
    When this is simple when step
    Then this is simple then step
```

4. Adding step services

For example you can add `Steps.cs` with following content:
```csharp
namespace DemoApp.Steps;

internal sealed class Steps
{
    [Given("this is simple given step")]
    public void Step1()
    {
        Console.WriteLine("This is a simple given step.");
    }

    [When("this is simple when step")]
    public void Step2()
    {
        Console.WriteLine("This is a simple when step.");
    }

    [Then("this is simple then step")]
    public void Step3()
    {
        Console.WriteLine("This is a simple then step.");
    }
}

```

As the result your solution explorer could looks like this

<img width="165" height="125" alt="image" src="https://github.com/user-attachments/assets/dfb8cf8b-9dd0-4b18-9049-b4514d5ca8a9" />

If you will try to run you application you will see that you scenario is executed

<img width="994" height="337" alt="image" src="https://github.com/user-attachments/assets/e2e818ca-af79-4f6e-bfe1-ab4a1328029c" />