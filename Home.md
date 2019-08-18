A cross-platform library supporting netstandard2.0, Moosesoft.Azure.ServiceBus extends the functionality of [Microsoft.Azure.Service](https://github.com/Azure/azure-service-bus) by adding a failure policies to automatically handle any message processing failures.  Failure policies can be configured to use different back off delay strategies for resending messages back to originating queues/topics.

Install via NuGet first: 

```
Install-Package Moosesoft.Azure.Servicebus
```

or via the .NET Core command line interface:

```
dotnet add package Moosesoft.Azure.Servicebus
```
