---
Modified: 2026-12-14
---

[API reference](../index.md) / [PecoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PeCoNetworkRunner Class

Maps a CoMeta contact association model to the PeCo runtime\.

```csharp
public static class PeCoNetworkRunner
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PeCoNetworkRunner

## Properties

<a name='CoAgentLib.PeCoNetworkRunner.DefaultSettings'></a>

### PeCoNetworkRunner\.DefaultSettings Property

Gets the association settings used when a document omits a threshold\.

```csharp
public static CoAgentLib.PeCoAssociationSettings DefaultSettings { get; }
```

**Property Value**

[PeCoAssociationSettings](CoAgentLib.PeCoAssociationSettings.md 'CoAgentLib\.PeCoAssociationSettings')

## Methods

<a name='CoAgentLib.PeCoNetworkRunner.ReadSettings(CoherenceFramework.CoMeta.INetwork)'></a>

### PeCoNetworkRunner\.ReadSettings\(INetwork\) Method

Reads the association settings for authored or live tracks\.

```csharp
public static CoAgentLib.PeCoAssociationSettings ReadSettings(CoherenceFramework.CoMeta.INetwork model);
```

**Parameters**

<a name='CoAgentLib.PeCoNetworkRunner.ReadSettings(CoherenceFramework.CoMeta.INetwork).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

**Returns**

[PeCoAssociationSettings](CoAgentLib.PeCoAssociationSettings.md 'CoAgentLib\.PeCoAssociationSettings')

<a name='CoAgentLib.PeCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork)'></a>

### PeCoNetworkRunner\.Run\(INetwork\) Method

Evaluates the authored reference and candidate tracks with the saved settings\.

```csharp
public static CoAgentLib.PeCoNetworkAssessment Run(CoherenceFramework.CoMeta.INetwork model);
```

**Parameters**

<a name='CoAgentLib.PeCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

**Returns**

[PeCoNetworkAssessment](CoAgentLib.PeCoNetworkAssessment.md 'CoAgentLib\.PeCoNetworkAssessment')
