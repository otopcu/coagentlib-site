---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# CoCoNetworkRunner Class

Evaluates one entity's attributes and concept relations using the authored threshold\.

```csharp
public static class CoCoNetworkRunner
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CoCoNetworkRunner

## Methods

<a name='CoherenceFramework.CoMeta.CoCoNetworkRunner.Read(CoherenceFramework.CoMeta.INetwork)'></a>

### CoCoNetworkRunner\.Read\(INetwork\) Method

Reads the authored inputs without assigning the observations to a contact\.

```csharp
public static CoherenceFramework.CoMeta.CoCoNetworkInputs Read(CoherenceFramework.CoMeta.INetwork model);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.CoCoNetworkRunner.Read(CoherenceFramework.CoMeta.INetwork).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

**Returns**

[CoCoNetworkInputs](CoherenceFramework.CoMeta.CoCoNetworkInputs.md 'CoherenceFramework\.CoMeta\.CoCoNetworkInputs')

<a name='CoherenceFramework.CoMeta.CoCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork)'></a>

### CoCoNetworkRunner\.Run\(INetwork\) Method

Classifies the observed attributes of a CoCo network\.

```csharp
public static CoAgentLib.CoCoAssessment Run(CoherenceFramework.CoMeta.INetwork model);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.CoCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The CoCo network\.

**Returns**

[CoCoAssessment](../CocoAgent/CoAgentLib.CoCoAssessment.md 'CoAgentLib\.CoCoAssessment')<br>
The classification result\.
