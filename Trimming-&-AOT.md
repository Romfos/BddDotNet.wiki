# What is it about?

Microsoft have good articles about these technologies:
- [Native AOT deployment](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot)
- [Trim self-contained deployments and executables](https://learn.microsoft.com/en-us/dotnet/core/deploying/trimming/trim-self-contained)

# Compatibility

BddDotNet support Trimming & AOT. Most of the features are available with some exceptions:
- `BddDotNet.Gherkin.CSharpExpressions` doesn't support Trimming & AOT. This package is based on Roslyn platform that is not Trimming & AOT compatible.

# Benefits

AOT allow you to build small apps with good startup time executable application that are **compiled to native code**

For example `BddDotNetAot` project made with AOT have only ~8MB in size for .NET 10 (Windows x64 build)

<img width="750" height="434" alt="image" src="https://github.com/user-attachments/assets/ce28f0ae-320e-4671-b173-d4f479252f40" />