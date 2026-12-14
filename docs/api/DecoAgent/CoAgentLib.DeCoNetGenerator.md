---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DeCoNetGenerator Class

Converts CoMeta deliberation networks to CoLib DeCo networks\.

```csharp
public static class DeCoNetGenerator
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DeCoNetGenerator

## Methods

<a name='CoAgentLib.DeCoNetGenerator.Generate(CoherenceFramework.CoMeta.INetwork)'></a>

### DeCoNetGenerator\.Generate\(INetwork\) Method

Creates the runtime network for a DeCo model\.

```csharp
public static CoLib.DeCo.DeCoNet Generate(CoherenceFramework.CoMeta.INetwork model);
```

**Parameters**

<a name='CoAgentLib.DeCoNetGenerator.Generate(CoherenceFramework.CoMeta.INetwork).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The DeCo network\.

**Returns**

[CoLib\.DeCo\.DeCoNet](https://learn.microsoft.com/en-us/dotnet/api/colib.deco.deconet 'CoLib\.DeCo\.DeCoNet')<br>
The CoLib network\.

<a name='CoAgentLib.DeCoNetGenerator.GetAuthoredPriority(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.IUnit)'></a>

### DeCoNetGenerator\.GetAuthoredPriority\(INetwork, IUnit\) Method

The saved priority, or null when the goal has no special input\.

```csharp
public static System.Nullable<double> GetAuthoredPriority(CoherenceFramework.CoMeta.INetwork model, CoherenceFramework.CoMeta.IUnit goal);
```

**Parameters**

<a name='CoAgentLib.DeCoNetGenerator.GetAuthoredPriority(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.IUnit).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

<a name='CoAgentLib.DeCoNetGenerator.GetAuthoredPriority(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.IUnit).goal'></a>

`goal` [IUnit](../CoMeta.Models/CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

**Returns**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoAgentLib.DeCoNetGenerator.GetSupportGroupWeightPerDirection(int)'></a>

### DeCoNetGenerator\.GetSupportGroupWeightPerDirection\(int\) Method

Returns the weight a joint support group contributes to each direction of each member pair\.

```csharp
public static double GetSupportGroupWeightPerDirection(int actionCount);
```

**Parameters**

<a name='CoAgentLib.DeCoNetGenerator.GetSupportGroupWeightPerDirection(int).actionCount'></a>

`actionCount` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
