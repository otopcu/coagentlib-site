---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# LocalMessageBus&lt;TMessage\> Class

In\-process, point\-to\-point delivery\. Each bus is an independent addressing scope\.

```csharp
public sealed class LocalMessageBus<TMessage>
    where TMessage : class, CoAgentLib.Communication.IAgentMessage
```

**Type parameters**

<a name='CoAgentLib.Communication.LocalMessageBus_TMessage_.TMessage'></a>

`TMessage`

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → LocalMessageBus&lt;TMessage\>

## Methods

<a name='CoAgentLib.Communication.LocalMessageBus_TMessage_.Connect(string,int)'></a>

### LocalMessageBus&lt;TMessage\>\.Connect\(string, int\) Method

Connects an agent to the bus\. Dispose the endpoint to disconnect\.

```csharp
public CoAgentLib.Communication.CommunicationCapability<TMessage> Connect(string address, int capacity=256);
```

**Parameters**

<a name='CoAgentLib.Communication.LocalMessageBus_TMessage_.Connect(string,int).address'></a>

`address` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The unique address of the agent\.

<a name='CoAgentLib.Communication.LocalMessageBus_TMessage_.Connect(string,int).capacity'></a>

`capacity` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The maximum number of queued messages\.

**Returns**

[CoAgentLib\.Communication\.CommunicationCapability&lt;](CoAgentLib.Communication.CommunicationCapability_TMessage_.md 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>')[TMessage](CoAgentLib.Communication.LocalMessageBus_TMessage_.md#CoAgentLib.Communication.LocalMessageBus_TMessage_.TMessage 'CoAgentLib\.Communication\.LocalMessageBus&lt;TMessage\>\.TMessage')[&gt;](CoAgentLib.Communication.CommunicationCapability_TMessage_.md 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>')<br>
The endpoint of the agent\.
