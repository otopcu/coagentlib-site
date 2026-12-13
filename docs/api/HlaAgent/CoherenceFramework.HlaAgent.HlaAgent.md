---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.HLA](index.md 'index') / [CoherenceFramework\.HlaAgent](index.md#CoherenceFramework.HlaAgent 'CoherenceFramework\.HlaAgent')

# HlaAgent Class

A cognitive agent with HLA services and FIPA ACL messaging through Fora\.

```csharp
public abstract class HlaAgent : CoAgentLib.CoAgent, CoherenceFramework.HlaAgent.IHlaAgent
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged') → [ViewModelBase](../Agent/CoAgentLib.Helpers.ViewModelBase.md 'CoAgentLib\.Helpers\.ViewModelBase') → [Agent](../Agent/CoAgentLib.Agent.md 'CoAgentLib\.Agent') → [CoAgent](../CoAgentLib/CoAgentLib.CoAgent.md 'CoAgentLib\.CoAgent') → HlaAgent

Implements [IHlaAgent](CoherenceFramework.HlaAgent.IHlaAgent.md 'CoherenceFramework\.HlaAgent\.IHlaAgent')

## Constructors

<a name='CoherenceFramework.HlaAgent.HlaAgent.HlaAgent(Fora.Abstractions.IForaClient)'></a>

### HlaAgent\(IForaClient\) Constructor

Creates an agent that uses an application\-owned Fora client\.

```csharp
protected HlaAgent(Fora.Abstractions.IForaClient rti);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.HlaAgent.HlaAgent(Fora.Abstractions.IForaClient).rti'></a>

`rti` [Fora\.Abstractions\.IForaClient](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.iforaclient 'Fora\.Abstractions\.IForaClient')

The client for this agent's federate\.

## Properties

<a name='CoherenceFramework.HlaAgent.HlaAgent.Hla'></a>

### HlaAgent\.Hla Property

The HLA capability used by this agent\.

```csharp
public CoherenceFramework.HlaAgent.HlaCapability Hla { get; }
```

Implements [Hla](CoherenceFramework.HlaAgent.IHlaAgent.md#CoherenceFramework.HlaAgent.IHlaAgent.Hla 'CoherenceFramework\.HlaAgent\.IHlaAgent\.Hla')

**Property Value**

[HlaCapability](CoherenceFramework.HlaAgent.HlaCapability.md 'CoherenceFramework\.HlaAgent\.HlaCapability')

<a name='CoherenceFramework.HlaAgent.HlaAgent.Rti'></a>

### HlaAgent\.Rti Property

The Fora client used by this agent for HLA services\.

```csharp
public Fora.Abstractions.IForaClient Rti { get; }
```

**Property Value**

[Fora\.Abstractions\.IForaClient](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.iforaclient 'Fora\.Abstractions\.IForaClient')

## Remarks
The application manages connection, federation membership, and client disposal\.

## Methods

<a name='CoherenceFramework.HlaAgent.HlaAgent.BindFipaAclAsync(System.Threading.CancellationToken)'></a>

### HlaAgent\.BindFipaAclAsync\(CancellationToken\) Method

Binds FIPA ACL messaging to this agent's current federation\.

```csharp
public System.Threading.Tasks.Task<CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction> BindFipaAclAsync(System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.HlaAgent.BindFipaAclAsync(System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

**Returns**

[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[FipaAclInteraction](CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclInteraction')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')

## Remarks
Call after joining a federation with the FIPA ACL FOM\. Bind again after another join\.
