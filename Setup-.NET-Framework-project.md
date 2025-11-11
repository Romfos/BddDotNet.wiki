> [!WARNING]
> We recommend to use .NET 8+ runtime if possible. Use .NET Framework only if no other option.

.NET Framework project setup is the same as for .NET 10, but it require some additional configuration.

Main guide for project setup: [Setup .NET 10 project with Gherkin support](https://github.com/Romfos/BddDotNet/wiki/Setup-.NET-10-project-with-Gherkin-support)


### 1. Minimal supported version of .NET Framework is 4.7.2

Target framework should be at least `net472`. We recommend to use latest if possible `net481` or `net48`.

Official MS guide: [Framework targeting overview](https://learn.microsoft.com/en-us/visualstudio/ide/visual-studio-multi-targeting-overview)

### 2. .NET SDK should be installed and used for project building

BddDotNet support only [.NET project SDKs](https://learn.microsoft.com/en-us/dotnet/core/project-sdk/overview) and uses [Source Generators](https://devblogs.microsoft.com/dotnet/introducing-c-source-generators/) for Gherkin support

by this reason .NET 8+ SDK should be installed and used for building even if you are using .NET Framework as a runtime

### 3. Modern versions of Visual Studio are required

BddDotNet support only Visual Studio 2022+ or Visual Studio Code. Older versions of Visual Studio are not tested and not supported

### 4. Need to setup `LangVersion` project property

Minimal supported `LangVersion` is `12`. We recommend set it to `latest`. See more [Configure C# language version](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/configure-language-version). Example:
```csproj
<Project>
  <PropertyGroup>
    <LangVersion>latest</LangVersion>
  </PropertyGroup>
</Project>
```

Example of the full project file:

```csproj
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<TargetFrameworks>net48</TargetFrameworks>
		<OutputType>Exe</OutputType>
		<ImplicitUsings>enable</ImplicitUsings>
		<Nullable>enable</Nullable>
		<LangVersion>latest</LangVersion>
	</PropertyGroup>

	<ItemGroup>
		<PackageReference Include="BddDotNet" Version="1.3.0" />
		<PackageReference Include="BddDotNet.Gherkin.SourceGenerator" Version="1.3.0">
			<PrivateAssets>all</PrivateAssets>
			<IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
		</PackageReference>
	</ItemGroup>

</Project>
```

