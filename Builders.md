##Message Pump

Example usage:

```csharp
var connection = new ServiceBusConnection(connectionString);
//Replace entity path with path to real entity on your ServiceBus namespace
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

There is also a .Net Core console sample located [here](https://github.com/gtmoose32/moosesoft-azure-servicebus/tree/master/samples/MessagePumpConsoleSample) that can be run locally.

