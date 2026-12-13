---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.HLA](index.md 'index') / [CoherenceFramework\.HlaAgent\.FipaAcl](index.md#CoherenceFramework.HlaAgent.FipaAcl 'CoherenceFramework\.HlaAgent\.FipaAcl')

# FipaAclInteraction Class

Publishes, subscribes to, and encodes FIPA ACL interactions for a joined Fora federate\.

```csharp
public sealed class FipaAclInteraction
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → FipaAclInteraction

## Fields

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.ClassName'></a>

### FipaAclInteraction\.ClassName Field

The interaction class name in the FOM\.

```csharp
public const string ClassName = "HLAinteractionRoot.FIPA_ACL_Message";
```

**Field Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Properties

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.Handle'></a>

### FipaAclInteraction\.Handle Property

The handle of the interaction class in the current federation\.

```csharp
public Fora.Abstractions.Handles.InteractionClassHandle Handle { get; }
```

**Property Value**

[Fora\.Abstractions\.Handles\.InteractionClassHandle](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.handles.interactionclasshandle 'Fora\.Abstractions\.Handles\.InteractionClassHandle')

## Methods

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.BindAsync(Fora.Abstractions.IForaClient,System.Threading.CancellationToken)'></a>

### FipaAclInteraction\.BindAsync\(IForaClient, CancellationToken\) Method

Resolves handles for the current federation\. Bind again after joining another federation\.

```csharp
public static System.Threading.Tasks.Task<CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction> BindAsync(Fora.Abstractions.IForaClient client, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.BindAsync(Fora.Abstractions.IForaClient,System.Threading.CancellationToken).client'></a>

`client` [Fora\.Abstractions\.IForaClient](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.iforaclient 'Fora\.Abstractions\.IForaClient')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.BindAsync(Fora.Abstractions.IForaClient,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

**Returns**

[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[FipaAclInteraction](CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclInteraction')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.Decode(System.Collections.Generic.IReadOnlyDictionary_Fora.Abstractions.Handles.ParameterHandle,System.ReadOnlyMemory_byte__)'></a>

### FipaAclInteraction\.Decode\(IReadOnlyDictionary&lt;ParameterHandle,ReadOnlyMemory&lt;byte\>\>\) Method

Decodes the parameters of a received interaction with this binding's handle\.

```csharp
public CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage Decode(System.Collections.Generic.IReadOnlyDictionary<Fora.Abstractions.Handles.ParameterHandle,System.ReadOnlyMemory<byte>> values);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.Decode(System.Collections.Generic.IReadOnlyDictionary_Fora.Abstractions.Handles.ParameterHandle,System.ReadOnlyMemory_byte__).values'></a>

`values` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[Fora\.Abstractions\.Handles\.ParameterHandle](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.handles.parameterhandle 'Fora\.Abstractions\.Handles\.ParameterHandle')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.ReadOnlyMemory&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.readonlymemory-1 'System\.ReadOnlyMemory\`1')[System\.Byte](https://learn.microsoft.com/en-us/dotnet/api/system.byte 'System\.Byte')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.readonlymemory-1 'System\.ReadOnlyMemory\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

**Returns**

[FipaAclMessage](CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclMessage')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.LoadFom()'></a>

### FipaAclInteraction\.LoadFom\(\) Method

Loads the embedded FOM module for federation creation or extension\.

```csharp
public static Fora.Abstractions.FomModuleSource LoadFom();
```

**Returns**

[Fora\.Abstractions\.FomModuleSource](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.fommodulesource 'Fora\.Abstractions\.FomModuleSource')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.PublishAsync(System.Threading.CancellationToken)'></a>

### FipaAclInteraction\.PublishAsync\(CancellationToken\) Method

Publishes the interaction class so that this federate can send messages\.

```csharp
public System.Threading.Tasks.Task PublishAsync(System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.PublishAsync(System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancels the request\.

**Returns**

[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.SendAsync(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,System.Threading.CancellationToken)'></a>

### FipaAclInteraction\.SendAsync\(FipaAclMessage, CancellationToken\) Method

Validates, encodes and sends a message\.

```csharp
public System.Threading.Tasks.Task SendAsync(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage message, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.SendAsync(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,System.Threading.CancellationToken).message'></a>

`message` [FipaAclMessage](CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclMessage')

The message to send\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.SendAsync(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancels the send\.

**Returns**

[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.SubscribeAsync(System.Threading.CancellationToken)'></a>

### FipaAclInteraction\.SubscribeAsync\(CancellationToken\) Method

Subscribes to the interaction class so that this federate can receive messages\.

```csharp
public System.Threading.Tasks.Task SubscribeAsync(System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.SubscribeAsync(System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancels the request\.

**Returns**

[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')
