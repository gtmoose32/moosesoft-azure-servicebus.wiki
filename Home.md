Moosesoft.Azure.Servicebus is a .Net standard library that extends the functionality of [Microsoft.Azure.ServiceBus](https://github.com/Azure/azure-service-bus) by adding failure policies to automatically handle any message processing failures.  Failure policies can be configured to use different back off delay strategies for resending messages back to originating queues/topics.

Install via NuGet first: 

```
dotnet add package Moosesoft.Azure.Servicebus
```
