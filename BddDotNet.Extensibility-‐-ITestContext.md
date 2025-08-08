# Description

ITestContext is public interface with following content

```csharp
namespace BddDotNet.Extensibility;

public interface ITestContext
{
    string Feature { get; }
    string Scenario { get; }
}
```

# When it could be useful

You can inject this interface from step definitions to get feature & scenario names for current executable scenario

# Example of usage

```csharp
internal sealed class TraceService(ITestContext testContext)
{
    public void Trace()
    {
        Console.WriteLine($"this is current executable feature name: {testContext.Feature}");
        Console.WriteLine($"this is current executable scenario name: {testContext.Scenario}");
    }
}
```