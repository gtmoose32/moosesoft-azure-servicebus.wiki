The library now has a builder pattern to support fluent builder like syntax for wiring up an Azure Service Bus message handler to your [IMessageReceiver](https://docs.microsoft.com/en-us/dotnet/api/microsoft.azure.servicebus.core.imessagereceiver?view=azure-dotnet).  Please see example below:

```csharp
receiver.ConfigureMessagePump()
    .WithMessageProcessor(new SampleMessageProcessor())
    .WithDeferFailurePolicy(e => e is InvalidOperationException)
    .WithBackOffDelayStrategy(ExponentialBackOffDelayStrategy.Default)
    .BuildMessagePump(ExceptionReceivedHandler);
```

