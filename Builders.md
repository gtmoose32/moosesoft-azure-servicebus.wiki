Executable sample code can be found [here](https://github.com/gtmoose32/moosesoft-azure-servicebus/tree/master/samples/).

## Message Pump

Example usage:

```csharp
var connection = new ServiceBusConnection(connectionString);
var receiver = new MessageReceiver(connection, entityPath);

//Create message pump options
var options = new MessagePumpBuilderOptions(ExceptionReceivedHandler)
{
    MaxConcurrentCalls = 10, 
    ShouldCompleteOnException = ex => ex is ArgumentOutOfRangeException
};

//Setup message pump with failure policy and back off delay strategy.
receiver.ConfigureMessagePump()
    .WithMessageProcessor<SampleMessageProcessor>()
    .WithCloneMessageFailurePolicy(e => e is InvalidOperationException)
    .WithExponentialBackOffDelayStrategy()
    .Build(options);
```



