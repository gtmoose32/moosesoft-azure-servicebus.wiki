Failure policies are used to handle message processing failures.  A failure policy is used when an exception occurs while processing a message and essentially defines 2 things:

1. Should the failure policy handle the exception.
2. What to do with the message when an exception occurs that you want to handle.

All failure policies must implement the interface [IFailurePolicy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/Abstractions/IFailurePolicy.cs).  Currently there are three different failure policy implementations included, [AbandonMessageFailurePolicy ](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/FailurePolicy/AbandonMessageFailurePolicy.cs), [CloneMessageFailurePolicy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/FailurePolicy/CloneMessageFailurePolicy.cs) and [DeferMessageFailurePolicy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/FailurePolicy/DeferMessageFailurePolicy.cs).  

### [AbandonMessageFailurePolicy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/FailurePolicy/AbandonMessageFailurePolicy.cs)

This failure policy will abandon all messages for any exception that occurs during message processing.  Therefore, the [MessageContextProcessor](https://github.com/gtmoose32/moosesoft-azure-servicebus/wiki/MessageContextProcessor) will immediately abandon the message using the [IMessageReceiver](https://github.com/Azure/azure-service-bus-dotnet/blob/dev/src/Microsoft.Azure.ServiceBus/Core/IMessageReceiver.cs) attached to the [MessageContext](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/MessageContext.cs) currently being processed.

### [CloneMessageFailurePolicy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/FailurePolicy/CloneMessageFailurePolicy.cs)

This failure policy is designed to clone the current message and resend them back to the Service Bus entity from which they were retrieved at a scheduled later time.  This behavior is invoked when an exception matches can handle exception logic passed into the ctor.  

### [DeferMessageFailurePolicy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/FailurePolicy/DeferMessageFailurePolicy.cs)

This failure policy is designed to leverage the [Azure Service Bus Defer Message](https://docs.microsoft.com/en-us/azure/service-bus-messaging/message-deferral) capability.  A message pointer will be created by this policy which will serve as a mechanism to locate the deferred message to be received at a later time.  This behavior is invoked when an exception matches can handle exception logic passed into the ctor.  

### Custom Failure Policy

A custom failure policy can be created by implementing [IFailurePolicy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/Abstractions/IFailurePolicy.cs) or inheriting from [FailurePolicyBase](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/Abstractions/FailurePolicyBase.cs).
