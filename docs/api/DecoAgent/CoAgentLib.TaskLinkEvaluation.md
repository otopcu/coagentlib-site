---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskLinkEvaluation Class

Reports the runtime degree for a link, its selected effect, and the evaluated alternatives\.

```csharp
public sealed record TaskLinkEvaluation : System.IEquatable<CoAgentLib.TaskLinkEvaluation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskLinkEvaluation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[TaskLinkEvaluation](CoAgentLib.TaskLinkEvaluation.md 'CoAgentLib\.TaskLinkEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.TaskLinkEvaluation.TaskLinkEvaluation(double,CoAgentLib.TaskEffectCase,System.Collections.Immutable.ImmutableArray_CoAgentLib.TaskEffectEvaluation_)'></a>

### TaskLinkEvaluation\(double, TaskEffectCase, ImmutableArray&lt;TaskEffectEvaluation\>\) Constructor

Reports the runtime degree for a link, its selected effect, and the evaluated alternatives\.

```csharp
public TaskLinkEvaluation(double Degree, CoAgentLib.TaskEffectCase? AppliedEffect, System.Collections.Immutable.ImmutableArray<CoAgentLib.TaskEffectEvaluation> Effects);
```

**Parameters**

<a name='CoAgentLib.TaskLinkEvaluation.TaskLinkEvaluation(double,CoAgentLib.TaskEffectCase,System.Collections.Immutable.ImmutableArray_CoAgentLib.TaskEffectEvaluation_).Degree'></a>

`Degree` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The support degree used at runtime\.

<a name='CoAgentLib.TaskLinkEvaluation.TaskLinkEvaluation(double,CoAgentLib.TaskEffectCase,System.Collections.Immutable.ImmutableArray_CoAgentLib.TaskEffectEvaluation_).AppliedEffect'></a>

`AppliedEffect` [TaskEffectCase](CoAgentLib.TaskEffectCase.md 'CoAgentLib\.TaskEffectCase')

The selected effect case, or null when the authored degree applies\.

<a name='CoAgentLib.TaskLinkEvaluation.TaskLinkEvaluation(double,CoAgentLib.TaskEffectCase,System.Collections.Immutable.ImmutableArray_CoAgentLib.TaskEffectEvaluation_).Effects'></a>

`Effects` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[TaskEffectEvaluation](CoAgentLib.TaskEffectEvaluation.md 'CoAgentLib\.TaskEffectEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The evaluation of each effect case\.

## Properties

<a name='CoAgentLib.TaskLinkEvaluation.AppliedEffect'></a>

### TaskLinkEvaluation\.AppliedEffect Property

The selected effect case, or null when the authored degree applies\.

```csharp
public CoAgentLib.TaskEffectCase? AppliedEffect { get; init; }
```

**Property Value**

[TaskEffectCase](CoAgentLib.TaskEffectCase.md 'CoAgentLib\.TaskEffectCase')

<a name='CoAgentLib.TaskLinkEvaluation.Degree'></a>

### TaskLinkEvaluation\.Degree Property

The support degree used at runtime\.

```csharp
public double Degree { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.TaskLinkEvaluation.Effects'></a>

### TaskLinkEvaluation\.Effects Property

The evaluation of each effect case\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.TaskEffectEvaluation> Effects { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[TaskEffectEvaluation](CoAgentLib.TaskEffectEvaluation.md 'CoAgentLib\.TaskEffectEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')
