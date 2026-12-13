---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.HLA](index.md 'index') / [CoherenceFramework\.HlaAgent\.FipaAcl](index.md#CoherenceFramework.HlaAgent.FipaAcl 'CoherenceFramework\.HlaAgent\.FipaAcl')

# FipaAclCommunication Class

One ACL mailbox bound to a joined federation\. The host owns publication and subscription\.

```csharp
public sealed class FipaAclCommunication : CoAgentLib.Communication.CommunicationCapability<CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [CoAgentLib\.Communication\.CommunicationCapability&lt;](../CoAgentLib/CoAgentLib.Communication.CommunicationCapability_TMessage_.md 'CoAgentLib\.Communication\.CommunicationCapability\`1')[FipaAclMessage](CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclMessage')[&gt;](../CoAgentLib/CoAgentLib.Communication.CommunicationCapability_TMessage_.md 'CoAgentLib\.Communication\.CommunicationCapability\`1') → FipaAclCommunication

## Constructors

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.FipaAclCommunication(string,CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction,System.Collections.Generic.IReadOnlyDictionary_string,Fora.Abstractions.Handles.FederateHandle_,int)'></a>

### FipaAclCommunication\(string, FipaAclInteraction, IReadOnlyDictionary&lt;string,FederateHandle\>, int\) Constructor

Creates a mailbox for an agent in the current federation\.

```csharp
public FipaAclCommunication(string address, CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction binding, System.Collections.Generic.IReadOnlyDictionary<string,Fora.Abstractions.Handles.FederateHandle> peers, int capacity=256);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.FipaAclCommunication(string,CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction,System.Collections.Generic.IReadOnlyDictionary_string,Fora.Abstractions.Handles.FederateHandle_,int).address'></a>

`address` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

This agent's ACL address\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.FipaAclCommunication(string,CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction,System.Collections.Generic.IReadOnlyDictionary_string,Fora.Abstractions.Handles.FederateHandle_,int).binding'></a>

`binding` [FipaAclInteraction](CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclInteraction')

Interaction handles resolved after joining the current federation\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.FipaAclCommunication(string,CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction,System.Collections.Generic.IReadOnlyDictionary_string,Fora.Abstractions.Handles.FederateHandle_,int).peers'></a>

`peers` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[Fora\.Abstractions\.Handles\.FederateHandle](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.handles.federatehandle 'Fora\.Abstractions\.Handles\.FederateHandle')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

Allowed peer addresses and their producing federates for this session\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.FipaAclCommunication(string,CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction,System.Collections.Generic.IReadOnlyDictionary_string,Fora.Abstractions.Handles.FederateHandle_,int).capacity'></a>

`capacity` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

Maximum number of unread messages\.

## Methods

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.ConnectionLost(string)'></a>

### FipaAclCommunication\.ConnectionLost\(string\) Method

Notify the mailbox of a lost RTI connection\. Rebind after joining again\.

```csharp
public void ConnectionLost(string description);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.ConnectionLost(string).description'></a>

`description` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.ReceiveInteraction(Fora.Abstractions.Handles.InteractionClassHandle,System.Collections.Generic.IReadOnlyDictionary_Fora.Abstractions.Handles.ParameterHandle,System.ReadOnlyMemory_byte__,Fora.Abstractions.Handles.FederateHandle)'></a>

### FipaAclCommunication\.ReceiveInteraction\(InteractionClassHandle, IReadOnlyDictionary&lt;ParameterHandle,ReadOnlyMemory&lt;byte\>\>, FederateHandle\) Method

Forward a receive\-order callback here\. No RTI calls or deliberation run in this method\.

```csharp
public CoAgentLib.Communication.DeliveryResult ReceiveInteraction(Fora.Abstractions.Handles.InteractionClassHandle interactionClass, System.Collections.Generic.IReadOnlyDictionary<Fora.Abstractions.Handles.ParameterHandle,System.ReadOnlyMemory<byte>> parameters, Fora.Abstractions.Handles.FederateHandle producer);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.ReceiveInteraction(Fora.Abstractions.Handles.InteractionClassHandle,System.Collections.Generic.IReadOnlyDictionary_Fora.Abstractions.Handles.ParameterHandle,System.ReadOnlyMemory_byte__,Fora.Abstractions.Handles.FederateHandle).interactionClass'></a>

`interactionClass` [Fora\.Abstractions\.Handles\.InteractionClassHandle](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.handles.interactionclasshandle 'Fora\.Abstractions\.Handles\.InteractionClassHandle')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.ReceiveInteraction(Fora.Abstractions.Handles.InteractionClassHandle,System.Collections.Generic.IReadOnlyDictionary_Fora.Abstractions.Handles.ParameterHandle,System.ReadOnlyMemory_byte__,Fora.Abstractions.Handles.FederateHandle).parameters'></a>

`parameters` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[Fora\.Abstractions\.Handles\.ParameterHandle](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.handles.parameterhandle 'Fora\.Abstractions\.Handles\.ParameterHandle')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.ReadOnlyMemory&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.readonlymemory-1 'System\.ReadOnlyMemory\`1')[System\.Byte](https://learn.microsoft.com/en-us/dotnet/api/system.byte 'System\.Byte')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.readonlymemory-1 'System\.ReadOnlyMemory\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.ReceiveInteraction(Fora.Abstractions.Handles.InteractionClassHandle,System.Collections.Generic.IReadOnlyDictionary_Fora.Abstractions.Handles.ParameterHandle,System.ReadOnlyMemory_byte__,Fora.Abstractions.Handles.FederateHandle).producer'></a>

`producer` [Fora\.Abstractions\.Handles\.FederateHandle](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.handles.federatehandle 'Fora\.Abstractions\.Handles\.FederateHandle')

**Returns**

[DeliveryResult](../CoAgentLib/CoAgentLib.Communication.DeliveryResult.md 'CoAgentLib\.Communication\.DeliveryResult')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.SendCoreAsync(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,System.Threading.CancellationToken)'></a>

### FipaAclCommunication\.SendCoreAsync\(FipaAclMessage, CancellationToken\) Method

Sends a message to a known peer through the federation\.

```csharp
protected override System.Threading.Tasks.Task SendCoreAsync(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage message, System.Threading.CancellationToken cancellationToken);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.SendCoreAsync(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,System.Threading.CancellationToken).message'></a>

`message` [FipaAclMessage](CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclMessage')

The message to send\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.SendCoreAsync(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancels the send\.

**Returns**

[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')
