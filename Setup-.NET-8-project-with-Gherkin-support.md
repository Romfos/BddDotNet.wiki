0. Before project setup make sure that you install requried prerequisites: [Prerequisites](https://github.com/Romfos/BddDotNet/wiki/Prerequisites)
1. Create new Console application in Visual Studio or via .NET cli

<img width="893" height="601" alt="image" src="https://github.com/user-attachments/assets/f5147fd8-32d5-481e-b038-9974ac0f965a" />

2. Install required nuget packages
- https://www.nuget.org/packages/BddDotNet
- https://www.nuget.org/packages/BddDotNet.Gherkin.SourceGenerator

As the resoult your .NET project should looks like 
```csproj
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<TargetFrameworks>net8.0</TargetFrameworks>
		<OutputType>Exe</OutputType>
		<ImplicitUsings>enable</ImplicitUsings>
		<Nullable>enable</Nullable>
	</PropertyGroup>

	<ItemGroup>
		<PackageReference Include="BddDotNet" Version="1.0.0-beta2" />
		<PackageReference Include="BddDotNet.Gherkin.SourceGenerator" Version="1.0.0-beta5">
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

4. Now you can add your `Feature1.feature` files in application

For example you can add Feature1.feature:
```gherkin
Feature: Feature1

A short summary of the feature

@tag1
Scenario: demo scenario
    Given this is simple given step
    When this is simple when step
    Then this is simple then step
```

4. Add services with steps

For example you can add `Steps.cs` with following content:
```csharp
namespace DemoApp.Steps;

internal sealed class Steps
{
    [Given("this is simple given step")]
    public void Step1()
    {
    }

    [When("this is simple when step")]
    public void Step2()
    {
    }

    [Then("this is simple then step")]
    public void Step3()
    {
    }
}

```

As the result your solution explorer could looks like this

<img width="165" height="125" alt="image" src="https://github.com/user-attachments/assets/dfb8cf8b-9dd0-4b18-9049-b4514d5ca8a9" />

If you will try to run you application you will see that you scenario is executed

<img width="984" height="290" alt="image" src="https://github.com/user-attachments/assets/65f2c61e-9e7a-4c99-acc9-fb2a26559878" />
