---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# Belief Class

Records the agent's current acceptance of a proposition or its negation\.

```csharp
public sealed record Belief : System.IEquatable<CoAgentLib.Belief>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → Belief

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[Belief](CoAgentLib.Belief.md 'CoAgentLib\.Belief')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.Belief.Belief(CoAgentLib.Proposition,System.TimeSpan,bool,System.Collections.Immutable.ImmutableArray_string_)'></a>

### Belief\(Proposition, TimeSpan, bool, ImmutableArray&lt;string\>\) Constructor

Records the agent's current acceptance of a proposition or its negation\.

```csharp
public Belief(CoAgentLib.Proposition Proposition, System.TimeSpan AssessedAt, bool Holds, System.Collections.Immutable.ImmutableArray<string> EvidenceIds);
```

**Parameters**

<a name='CoAgentLib.Belief.Belief(CoAgentLib.Proposition,System.TimeSpan,bool,System.Collections.Immutable.ImmutableArray_string_).Proposition'></a>

`Proposition` [Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

The proposition the agent has assessed\.

<a name='CoAgentLib.Belief.Belief(CoAgentLib.Proposition,System.TimeSpan,bool,System.Collections.Immutable.ImmutableArray_string_).AssessedAt'></a>

`AssessedAt` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The time of the assessment on the agent's clock\.

<a name='CoAgentLib.Belief.Belief(CoAgentLib.Proposition,System.TimeSpan,bool,System.Collections.Immutable.ImmutableArray_string_).Holds'></a>

`Holds` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

The truth value the agent currently accepts for the proposition\.

<a name='CoAgentLib.Belief.Belief(CoAgentLib.Proposition,System.TimeSpan,bool,System.Collections.Immutable.ImmutableArray_string_).EvidenceIds'></a>

`EvidenceIds` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

Identifiers of the evidence or assessments on which the belief rests\.

## Properties

<a name='CoAgentLib.Belief.AssessedAt'></a>

### Belief\.AssessedAt Property

The time of the assessment on the agent's clock\.

```csharp
public System.TimeSpan AssessedAt { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.Belief.EvidenceIds'></a>

### Belief\.EvidenceIds Property

Identifiers of the evidence or assessments on which the belief rests\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> EvidenceIds { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.Belief.Holds'></a>

### Belief\.Holds Property

The truth value the agent currently accepts for the proposition\.

```csharp
public bool Holds { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.Belief.Proposition'></a>

### Belief\.Proposition Property

The proposition the agent has assessed\.

```csharp
public CoAgentLib.Proposition Proposition { get; init; }
```

**Property Value**

[Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')
