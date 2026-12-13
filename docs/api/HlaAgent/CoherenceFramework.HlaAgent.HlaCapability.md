---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.HLA](index.md 'index') / [CoherenceFramework\.HlaAgent](index.md#CoherenceFramework.HlaAgent 'CoherenceFramework\.HlaAgent')

# HlaCapability Class

Provides access to HLA services through an application\-owned Fora client\.

```csharp
public sealed class HlaCapability
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → HlaCapability

## Constructors

<a name='CoherenceFramework.HlaAgent.HlaCapability.HlaCapability(Fora.Abstractions.IForaClient)'></a>

### HlaCapability\(IForaClient\) Constructor

Provides access to HLA services through an application\-owned Fora client\.

```csharp
public HlaCapability(Fora.Abstractions.IForaClient rti);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.HlaCapability.HlaCapability(Fora.Abstractions.IForaClient).rti'></a>

`rti` [Fora\.Abstractions\.IForaClient](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.iforaclient 'Fora\.Abstractions\.IForaClient')

The Fora client of the federate\.

## Properties

<a name='CoherenceFramework.HlaAgent.HlaCapability.Rti'></a>

### HlaCapability\.Rti Property

The client used for this agent's federate\.

```csharp
public Fora.Abstractions.IForaClient Rti { get; }
```

**Property Value**

[Fora\.Abstractions\.IForaClient](https://learn.microsoft.com/en-us/dotnet/api/fora.abstractions.iforaclient 'Fora\.Abstractions\.IForaClient')
