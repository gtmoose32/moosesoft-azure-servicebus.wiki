Back off delay strategies all implement the [IBackOffDelayStrategy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/Abstractions/IBackOffDelayStrategy.cs) interface.  These strategies can provide specialized delay calculations.

```csharp
public interface IBackOffDelayStrategy
{
    TimeSpan Calculate(int attempts);
}
```
