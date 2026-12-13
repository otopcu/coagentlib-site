---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# EmCoNetworkRunner Class

Returns valences by unit ID and suggested priorities by goal ID without changing the model\.

```csharp
public static class EmCoNetworkRunner
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → EmCoNetworkRunner

## Methods

<a name='CoherenceFramework.CoMeta.EmCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork)'></a>

### EmCoNetworkRunner\.Run\(INetwork\) Method

Evaluates an EmCo network\.

```csharp
public static CoherenceFramework.CoMeta.EmCoEvaluation Run(CoherenceFramework.CoMeta.INetwork model);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.EmCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The EmCo network\.

**Returns**

[EmCoEvaluation](CoherenceFramework.CoMeta.EmCoEvaluation.md 'CoherenceFramework\.CoMeta\.EmCoEvaluation')
