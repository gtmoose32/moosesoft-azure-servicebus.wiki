Failure policies are used to handle message processing failures.  A failure policy is used when an exception occurs while processing a message and essentially defines 2 things:

1. Should the failure policy handle the exception.
2. What to do with the message when an exception occurs that you want to handle.

All failure policies must implement the interface [IFailurePolicy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/Abstractions/IFailurePolicy.cs).  Currently there are three different failure policy implementations included, [AbandonMessageFailurePolicy ](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/FailurePolicy/AbandonMessageFailurePolicy.cs), [CloneMessageFailurePolicy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/FailurePolicy/CloneMessageFailurePolicy.cs) and [DeferMessageFailurePolicy](https://github.com/gtmoose32/moosesoft-azure-servicebus/blob/master/src/MooseSoft.Azure.ServiceBus/FailurePolicy/DeferMessageFailurePolicy.cs).  

### AbandonMessageFailurePolicy

