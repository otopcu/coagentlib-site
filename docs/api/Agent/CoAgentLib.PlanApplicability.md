---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PlanApplicability Class

Records applicable, failed, or unresolved preconditions and their grounds\.

```csharp
public sealed record PlanApplicability : System.IEquatable<CoAgentLib.PlanApplicability>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PlanApplicability

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PlanApplicability](CoAgentLib.PlanApplicability.md 'CoAgentLib\.PlanApplicability')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PlanApplicability.PlanApplicability(string,CoAgentLib.PlanApplicabilityStatus,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_)'></a>

### PlanApplicability\(string, PlanApplicabilityStatus, TimeSpan, ImmutableArray&lt;string\>\) Constructor

Records applicable, failed, or unresolved preconditions and their grounds\.

```csharp
public PlanApplicability(string TaskId, CoAgentLib.PlanApplicabilityStatus Status, System.TimeSpan AssessedAt, System.Collections.Immutable.ImmutableArray<string> EvidenceIds);
```

**Parameters**

<a name='CoAgentLib.PlanApplicability.PlanApplicability(string,CoAgentLib.PlanApplicabilityStatus,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).TaskId'></a>

`TaskId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier of the assessed task\.

<a name='CoAgentLib.PlanApplicability.PlanApplicability(string,CoAgentLib.PlanApplicabilityStatus,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).Status'></a>

`Status` [PlanApplicabilityStatus](CoAgentLib.PlanApplicabilityStatus.md 'CoAgentLib\.PlanApplicabilityStatus')

The state of the required preconditions\.

<a name='CoAgentLib.PlanApplicability.PlanApplicability(string,CoAgentLib.PlanApplicabilityStatus,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).AssessedAt'></a>

`AssessedAt` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The simulation time of the assessment\.

<a name='CoAgentLib.PlanApplicability.PlanApplicability(string,CoAgentLib.PlanApplicabilityStatus,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).EvidenceIds'></a>

`EvidenceIds` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The identifiers of the evidence for the status\.

## Properties

<a name='CoAgentLib.PlanApplicability.AssessedAt'></a>

### PlanApplicability\.AssessedAt Property

The simulation time of the assessment\.

```csharp
public System.TimeSpan AssessedAt { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.PlanApplicability.EvidenceIds'></a>

### PlanApplicability\.EvidenceIds Property

The identifiers of the evidence for the status\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> EvidenceIds { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.PlanApplicability.Status'></a>

### PlanApplicability\.Status Property

The state of the required preconditions\.

```csharp
public CoAgentLib.PlanApplicabilityStatus Status { get; init; }
```

**Property Value**

[PlanApplicabilityStatus](CoAgentLib.PlanApplicabilityStatus.md 'CoAgentLib\.PlanApplicabilityStatus')

<a name='CoAgentLib.PlanApplicability.TaskId'></a>

### PlanApplicability\.TaskId Property

The identifier of the assessed task\.

```csharp
public string TaskId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
