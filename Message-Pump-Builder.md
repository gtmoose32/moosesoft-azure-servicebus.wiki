Beginning with v2.1, a builder pattern has been added to support fluent syntax for wiring up an Azure Service Bus message handler to your [IMessageReceiver](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.servicebus.core.imessagereceiver?view=azure-dotnet).  

Example usage:

```csharp
IMessageReceiver receiver = new MessageReceiver(connection, entityPath);

receiver.ConfigureMessagePump()
    .WithMessageProcessor<SampleMessageProcessor>()
    .WithCloneFailurePolicy(e => e is InvalidOperationException)
    .WithExponentialBackOffDelayStrategy()
    .BuildMessagePump(ExceptionReceivedHandler);
```

There is also a .Net Core console sample located [here](https://github.com/gtmoose32/moosesoft-azure-servicebus/tree/master/samples/MessagePumpConsoleSample) that can be run locally.

