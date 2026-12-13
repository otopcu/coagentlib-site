---
Modified: 2026-12-14
---

[API reference](../index.md) / [DdcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DdCoNetworkRunner Class

Maps authored CoMeta deductions and contradictions to the runtime model\.

```csharp
public static class DdCoNetworkRunner
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DdCoNetworkRunner

## Methods

<a name='CoAgentLib.DdCoNetworkRunner.Map(CoherenceFramework.CoMeta.INetwork)'></a>

### DdCoNetworkRunner\.Map\(INetwork\) Method

Converts a DdCo network without using its authored input strengths\.

```csharp
public static CoAgentLib.DdCoModel Map(CoherenceFramework.CoMeta.INetwork network);
```

**Parameters**

<a name='CoAgentLib.DdCoNetworkRunner.Map(CoherenceFramework.CoMeta.INetwork).network'></a>

`network` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

**Returns**

[DdCoModel](CoAgentLib.DdCoModel.md 'CoAgentLib\.DdCoModel')
