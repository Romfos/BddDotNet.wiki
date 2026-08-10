> [!CAUTION]
> .NET Framework support is deprecated. We recommend to use modern .NET 10+ runtimes.
>
> Version `2.2.0` is the latest with .NET Framework support.

.NET Framework project setup is the same as for .NET 10, but it require some additional configuration.

Main guide for project setup: [Setup .NET project with Gherkin support](https://github.com/Romfos/BddDotNet/wiki/Setup-.NET-project-with-Gherkin-support)


### 1. Minimal supported version of .NET Framework is 4.8

Target framework should be at least `net48`. We recommend to use latest `net481` if possible.

Official MS guide: [Framework targeting overview](https://learn.microsoft.com/en-us/visualstudio/ide/visual-studio-multi-targeting-overview)

### 2. .NET SDK should be installed and used for project building

BddDotNet support only [.NET project SDKs](https://learn.microsoft.com/en-us/dotnet/core/project-sdk/overview) and uses [Source Generators](https://devblogs.microsoft.com/dotnet/introducing-c-source-generators/) for Gherkin support

by this reason .NET 10+ SDK should be installed and used for building even if you are using .NET Framework as a runtime

### 3. Modern versions of Visual Studio are required

BddDotNet support only Visual Studio 2026+ or Visual Studio Code. Older versions of Visual Studio are not tested and not supported

### 4. Need to setup `LangVersion` project property

`LangVersion` should be set to `14` or `latest`. See more [Configure C# language version](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/configure-language-version). Example:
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
		<PackageReference Include="BddDotNet" Version="2.2.0" />
		<PackageReference Include="BddDotNet.Gherkin.SourceGenerator" Version="2.2.0">
			<PrivateAssets>all</PrivateAssets>
			<IncludeAssets>runtime; build; native; contentfiles; analyzers</IncludeAssets>
		</PackageReference>
	</ItemGroup>

</Project>
```

