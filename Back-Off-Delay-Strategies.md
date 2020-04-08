Back off delay strategies all implement the [IBackOffDelayStrategy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/Abstractions/IBackOffDelayStrategy.cs) interface.  These strategies provide calculations for a delay based on the number of attempt.

```csharp
public interface IBackOffDelayStrategy
{
    TimeSpan Calculate(int attempts);
}
```