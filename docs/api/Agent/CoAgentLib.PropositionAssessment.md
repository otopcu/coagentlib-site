---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PropositionAssessment Class

Records a model's assessment of a proposition at a decision time\.

```csharp
public sealed record PropositionAssessment : System.IEquatable<CoAgentLib.PropositionAssessment>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PropositionAssessment

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PropositionAssessment](CoAgentLib.PropositionAssessment.md 'CoAgentLib\.PropositionAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PropositionAssessment.PropositionAssessment(string,CoAgentLib.Proposition,double,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_)'></a>

### PropositionAssessment\(string, Proposition, double, TimeSpan, ImmutableArray&lt;string\>\) Constructor

Records a model's assessment of a proposition at a decision time\.

```csharp
public PropositionAssessment(string ModelId, CoAgentLib.Proposition Proposition, double Activation, System.TimeSpan AssessedAt, System.Collections.Immutable.ImmutableArray<string> EvidenceIds);
```

**Parameters**

<a name='CoAgentLib.PropositionAssessment.PropositionAssessment(string,CoAgentLib.Proposition,double,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).ModelId'></a>

`ModelId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.PropositionAssessment.PropositionAssessment(string,CoAgentLib.Proposition,double,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).Proposition'></a>

`Proposition` [Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

<a name='CoAgentLib.PropositionAssessment.PropositionAssessment(string,CoAgentLib.Proposition,double,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).Activation'></a>

`Activation` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.PropositionAssessment.PropositionAssessment(string,CoAgentLib.Proposition,double,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).AssessedAt'></a>

`AssessedAt` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.PropositionAssessment.PropositionAssessment(string,CoAgentLib.Proposition,double,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).EvidenceIds'></a>

`EvidenceIds` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

## Properties

<a name='CoAgentLib.PropositionAssessment.Activation'></a>

### PropositionAssessment\.Activation Property

```csharp
public double Activation { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.PropositionAssessment.AssessedAt'></a>

### PropositionAssessment\.AssessedAt Property

```csharp
public System.TimeSpan AssessedAt { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.PropositionAssessment.EvidenceIds'></a>

### PropositionAssessment\.EvidenceIds Property

```csharp
public System.Collections.Immutable.ImmutableArray<string> EvidenceIds { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.PropositionAssessment.ModelId'></a>

### PropositionAssessment\.ModelId Property

```csharp
public string ModelId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.PropositionAssessment.Proposition'></a>

### PropositionAssessment\.Proposition Property

```csharp
public CoAgentLib.Proposition Proposition { get; init; }
```

**Property Value**

[Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')
