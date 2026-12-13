---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# Observation Class

Records a proposition and the value supported by percepts or another observation source\.

```csharp
public sealed record Observation : System.IEquatable<CoAgentLib.Observation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → Observation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[Observation](CoAgentLib.Observation.md 'CoAgentLib\.Observation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.Observation.Observation(CoAgentLib.Proposition,System.TimeSpan,bool,System.Collections.Immutable.ImmutableArray_string_)'></a>

### Observation\(Proposition, TimeSpan, bool, ImmutableArray&lt;string\>\) Constructor

Records a proposition and the value supported by percepts or another observation source\.

```csharp
public Observation(CoAgentLib.Proposition Proposition, System.TimeSpan ObservedAt, bool Holds, System.Collections.Immutable.ImmutableArray<string> EvidenceIds);
```

**Parameters**

<a name='CoAgentLib.Observation.Observation(CoAgentLib.Proposition,System.TimeSpan,bool,System.Collections.Immutable.ImmutableArray_string_).Proposition'></a>

`Proposition` [Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

The proposition being observed\.

<a name='CoAgentLib.Observation.Observation(CoAgentLib.Proposition,System.TimeSpan,bool,System.Collections.Immutable.ImmutableArray_string_).ObservedAt'></a>

`ObservedAt` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The time of the observation on the agent's clock\.

<a name='CoAgentLib.Observation.Observation(CoAgentLib.Proposition,System.TimeSpan,bool,System.Collections.Immutable.ImmutableArray_string_).Holds'></a>

`Holds` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether the evidence indicates that the proposition holds\.

<a name='CoAgentLib.Observation.Observation(CoAgentLib.Proposition,System.TimeSpan,bool,System.Collections.Immutable.ImmutableArray_string_).EvidenceIds'></a>

`EvidenceIds` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

Identifiers for the percepts or reports used to derive the observation\.

## Properties

<a name='CoAgentLib.Observation.EvidenceIds'></a>

### Observation\.EvidenceIds Property

Identifiers for the percepts or reports used to derive the observation\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> EvidenceIds { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.Observation.ExpiresAt'></a>

### Observation\.ExpiresAt Property

First instant at which the observation is stale\. Omit for explicit withdrawal\.

```csharp
public System.Nullable<System.TimeSpan> ExpiresAt { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoAgentLib.Observation.Holds'></a>

### Observation\.Holds Property

Whether the evidence indicates that the proposition holds\.

```csharp
public bool Holds { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.Observation.ObservedAt'></a>

### Observation\.ObservedAt Property

The time of the observation on the agent's clock\.

```csharp
public System.TimeSpan ObservedAt { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.Observation.Proposition'></a>

### Observation\.Proposition Property

The proposition being observed\.

```csharp
public CoAgentLib.Proposition Proposition { get; init; }
```

**Property Value**

[Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')
