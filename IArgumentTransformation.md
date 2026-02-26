# Description

IArgumentTransformation is public interface with following content:
```csharp
namespace BddDotNet.Arguments;

public interface IArgumentTransformation
{
    ValueTask<object?> TransformAsync(object? input, Type targetType);
}
```

# When it could be useful

You can create class for argument transformation. For example this class will convert `string` argument to `int`

# Example of usage

1) Create argument transformation class
```csharp
internal sealed class IntegerArgumentTransformation : IArgumentTransformation
{
    public ValueTask<object?> TransformAsync(object? input, Type targetType)
    {
        if (input is string stringValue && targetType == typeof(int))
        {
            return new(int.Parse(stringValue));
        }
        return new(input);
    }
}
```
2) Register it in `Program.cs` pipeline via `ArgumentTransformation` extension method on `IServiceCollection`

```csharp
using BddDotNet;
using BddDotNet.Arguments;
using Microsoft.Testing.Platform.Builder;

var builder = await TestApplication.CreateBuilderAsync(args);

var services = builder.AddBddDotNet();
services.SourceGeneratedGherkinScenarios();
services.SourceGeneratedGherkinSteps();

services.ArgumentTransformation<IntegerArgumentTransformation>();

using var testApp = await builder.BuildAsync();
return await testApp.RunAsync();
```

3) Now you can consume `int` arguments in steps
```csharp
[When("this is step with integer argument '(.*)'")]
public void Step3(int actual) // now you can have int arguments
{
}
```
