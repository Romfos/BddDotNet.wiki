# Welcome to BddDotNet
BddDotNet is modern and opensource BDD framework for C# and .NET with gherkin support

# Alternative implementations
- [Reqnroll](https://github.com/reqnroll/Reqnroll)
- [Specflow](https://www.nuget.org/packages/specflow/) (Deprecated, source code no longer available)

# Comparing with alternatives

Comparing with Reqnroll (or Specflow, other popular framework in .NET Ecosystem) this framework has following difference:
- Microsoft.Extensions.* based
- Microsoft testing platform as a backend. No hell with different unit tests providers as it was before in Specflow/Reqnroll
- Source generator for features compilation & step registration
- Code first approach with builder pattern
- Extensibility via public interfaces and DI
- Modular. Small and fast library. All extra features are provided as separate nuget packages
- No or limited reflection usage. Most of the code is totally reflection free.
- Support .NET 10+ runtimes (.NET 11 is recommended as best option)
- AOT & Trimming friendly. More info: [Native AOT deployment](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/)
- Nullable reference types and other modern dotnet features support
- Runtime async is supported for .NET 11+. More info: [Runtime async](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime#runtime-async)


