---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# RevisionReview Class

A comparison of a proposed composition with the installed one\.

```csharp
public sealed record RevisionReview : System.IEquatable<CoherenceFramework.CoMeta.RevisionReview>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → RevisionReview

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[RevisionReview](CoherenceFramework.CoMeta.RevisionReview.md 'CoherenceFramework\.CoMeta\.RevisionReview')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.RevisionReview.RevisionReview(System.Guid,System.Guid,System.Nullable_double_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ReplayResult_)'></a>

### RevisionReview\(Guid, Guid, Nullable&lt;double\>, ImmutableArray&lt;ReplayResult\>\) Constructor

A comparison of a proposed composition with the installed one\.

```csharp
public RevisionReview(System.Guid Ticket, System.Guid BaselineRevision, System.Nullable<double> ProposedPriority, System.Collections.Immutable.ImmutableArray<CoherenceFramework.CoMeta.ReplayResult> Results);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.RevisionReview.RevisionReview(System.Guid,System.Guid,System.Nullable_double_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ReplayResult_).Ticket'></a>

`Ticket` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The ID to pass to Approve\.

<a name='CoherenceFramework.CoMeta.RevisionReview.RevisionReview(System.Guid,System.Guid,System.Nullable_double_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ReplayResult_).BaselineRevision'></a>

`BaselineRevision` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The installed revision used for the comparison\.

<a name='CoherenceFramework.CoMeta.RevisionReview.RevisionReview(System.Guid,System.Guid,System.Nullable_double_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ReplayResult_).ProposedPriority'></a>

`ProposedPriority` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The proposed ExCo goal priority, or null without ExCo\.

<a name='CoherenceFramework.CoMeta.RevisionReview.RevisionReview(System.Guid,System.Guid,System.Nullable_double_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ReplayResult_).Results'></a>

`Results` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[ReplayResult](CoherenceFramework.CoMeta.ReplayResult.md 'CoherenceFramework\.CoMeta\.ReplayResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The replay results\.

## Properties

<a name='CoherenceFramework.CoMeta.RevisionReview.After'></a>

### RevisionReview\.After Property

The number of correct choices by the proposed composition\.

```csharp
public int After { get; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoherenceFramework.CoMeta.RevisionReview.BaselineRevision'></a>

### RevisionReview\.BaselineRevision Property

The installed revision used for the comparison\.

```csharp
public System.Guid BaselineRevision { get; init; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

<a name='CoherenceFramework.CoMeta.RevisionReview.Before'></a>

### RevisionReview\.Before Property

The number of correct choices by the installed composition\.

```csharp
public int Before { get; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoherenceFramework.CoMeta.RevisionReview.Improves'></a>

### RevisionReview\.Improves Property

True if the proposal makes more correct choices without any regression\.

```csharp
public bool Improves { get; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.RevisionReview.ProposedPriority'></a>

### RevisionReview\.ProposedPriority Property

The proposed ExCo goal priority, or null without ExCo\.

```csharp
public System.Nullable<double> ProposedPriority { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.RevisionReview.Results'></a>

### RevisionReview\.Results Property

The replay results\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoherenceFramework.CoMeta.ReplayResult> Results { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[ReplayResult](CoherenceFramework.CoMeta.ReplayResult.md 'CoherenceFramework\.CoMeta\.ReplayResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoherenceFramework.CoMeta.RevisionReview.Ticket'></a>

### RevisionReview\.Ticket Property

The ID to pass to Approve\.

```csharp
public System.Guid Ticket { get; init; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')
