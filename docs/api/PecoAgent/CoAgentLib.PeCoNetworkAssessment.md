---
Modified: 2026-12-14
---

[API reference](../index.md) / [PecoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PeCoNetworkAssessment Class

Reports the association and the original model units in candidate order\.

```csharp
public sealed record PeCoNetworkAssessment : System.IEquatable<CoAgentLib.PeCoNetworkAssessment>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PeCoNetworkAssessment

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PeCoNetworkAssessment](CoAgentLib.PeCoNetworkAssessment.md 'CoAgentLib\.PeCoNetworkAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PeCoNetworkAssessment.PeCoNetworkAssessment(CoAgentLib.PeCoAssociation,System.Collections.Generic.IReadOnlyList_CoherenceFramework.CoMeta.IUnit_)'></a>

### PeCoNetworkAssessment\(PeCoAssociation, IReadOnlyList&lt;IUnit\>\) Constructor

Reports the association and the original model units in candidate order\.

```csharp
public PeCoNetworkAssessment(CoAgentLib.PeCoAssociation Association, System.Collections.Generic.IReadOnlyList<CoherenceFramework.CoMeta.IUnit> CandidateUnits);
```

**Parameters**

<a name='CoAgentLib.PeCoNetworkAssessment.PeCoNetworkAssessment(CoAgentLib.PeCoAssociation,System.Collections.Generic.IReadOnlyList_CoherenceFramework.CoMeta.IUnit_).Association'></a>

`Association` [PeCoAssociation](CoAgentLib.PeCoAssociation.md 'CoAgentLib\.PeCoAssociation')

The association result\.

<a name='CoAgentLib.PeCoNetworkAssessment.PeCoNetworkAssessment(CoAgentLib.PeCoAssociation,System.Collections.Generic.IReadOnlyList_CoherenceFramework.CoMeta.IUnit_).CandidateUnits'></a>

`CandidateUnits` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[IUnit](../CoMeta.Models/CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The candidate units, indexed by candidate index\.

## Properties

<a name='CoAgentLib.PeCoNetworkAssessment.Association'></a>

### PeCoNetworkAssessment\.Association Property

The association result\.

```csharp
public CoAgentLib.PeCoAssociation Association { get; init; }
```

**Property Value**

[PeCoAssociation](CoAgentLib.PeCoAssociation.md 'CoAgentLib\.PeCoAssociation')

<a name='CoAgentLib.PeCoNetworkAssessment.CandidateUnits'></a>

### PeCoNetworkAssessment\.CandidateUnits Property

The candidate units, indexed by candidate index\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoherenceFramework.CoMeta.IUnit> CandidateUnits { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[IUnit](../CoMeta.Models/CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
