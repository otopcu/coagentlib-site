---
Modified: 2026-12-14
---

[API reference](../index.md) / [PecoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PeCoAssociation Class

Reports a perceptual association, with a selected index when the match is unique\.

```csharp
public sealed record PeCoAssociation : System.IEquatable<CoAgentLib.PeCoAssociation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PeCoAssociation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PeCoAssociation](CoAgentLib.PeCoAssociation.md 'CoAgentLib\.PeCoAssociation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PeCoAssociation.PeCoAssociation(CoAgentLib.PeCoAssociationStatus,System.Nullable_int_,System.Collections.Generic.IReadOnlyList_CoAgentLib.PeCoCandidateAssessment_)'></a>

### PeCoAssociation\(PeCoAssociationStatus, Nullable&lt;int\>, IReadOnlyList&lt;PeCoCandidateAssessment\>\) Constructor

Reports a perceptual association, with a selected index when the match is unique\.

```csharp
public PeCoAssociation(CoAgentLib.PeCoAssociationStatus Status, System.Nullable<int> CandidateIndex, System.Collections.Generic.IReadOnlyList<CoAgentLib.PeCoCandidateAssessment> Candidates);
```

**Parameters**

<a name='CoAgentLib.PeCoAssociation.PeCoAssociation(CoAgentLib.PeCoAssociationStatus,System.Nullable_int_,System.Collections.Generic.IReadOnlyList_CoAgentLib.PeCoCandidateAssessment_).Status'></a>

`Status` [PeCoAssociationStatus](CoAgentLib.PeCoAssociationStatus.md 'CoAgentLib\.PeCoAssociationStatus')

The outcome of the association\.

<a name='CoAgentLib.PeCoAssociation.PeCoAssociation(CoAgentLib.PeCoAssociationStatus,System.Nullable_int_,System.Collections.Generic.IReadOnlyList_CoAgentLib.PeCoCandidateAssessment_).CandidateIndex'></a>

`CandidateIndex` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The zero\-based index of the matched candidate, or null without a unique match\.

<a name='CoAgentLib.PeCoAssociation.PeCoAssociation(CoAgentLib.PeCoAssociationStatus,System.Nullable_int_,System.Collections.Generic.IReadOnlyList_CoAgentLib.PeCoCandidateAssessment_).Candidates'></a>

`Candidates` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[PeCoCandidateAssessment](CoAgentLib.PeCoCandidateAssessment.md 'CoAgentLib\.PeCoCandidateAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The assessments in candidate order\.

## Properties

<a name='CoAgentLib.PeCoAssociation.CandidateIndex'></a>

### PeCoAssociation\.CandidateIndex Property

The zero\-based index of the matched candidate, or null without a unique match\.

```csharp
public System.Nullable<int> CandidateIndex { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoAgentLib.PeCoAssociation.Candidates'></a>

### PeCoAssociation\.Candidates Property

The assessments in candidate order\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.PeCoCandidateAssessment> Candidates { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[PeCoCandidateAssessment](CoAgentLib.PeCoCandidateAssessment.md 'CoAgentLib\.PeCoCandidateAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoAgentLib.PeCoAssociation.Status'></a>

### PeCoAssociation\.Status Property

The outcome of the association\.

```csharp
public CoAgentLib.PeCoAssociationStatus Status { get; init; }
```

**Property Value**

[PeCoAssociationStatus](CoAgentLib.PeCoAssociationStatus.md 'CoAgentLib\.PeCoAssociationStatus')
