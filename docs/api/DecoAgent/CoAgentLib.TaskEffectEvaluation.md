---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskEffectEvaluation Class

Reports a candidate task effect and the context used to evaluate it\.

```csharp
public sealed record TaskEffectEvaluation : System.IEquatable<CoAgentLib.TaskEffectEvaluation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskEffectEvaluation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[TaskEffectEvaluation](CoAgentLib.TaskEffectEvaluation.md 'CoAgentLib\.TaskEffectEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.TaskEffectEvaluation.TaskEffectEvaluation(CoAgentLib.TaskEffectCase,bool,System.Collections.Immutable.ImmutableArray_CoAgentLib.TaskEffectConditionResult_)'></a>

### TaskEffectEvaluation\(TaskEffectCase, bool, ImmutableArray&lt;TaskEffectConditionResult\>\) Constructor

Reports a candidate task effect and the context used to evaluate it\.

```csharp
public TaskEffectEvaluation(CoAgentLib.TaskEffectCase Effect, bool Matched, System.Collections.Immutable.ImmutableArray<CoAgentLib.TaskEffectConditionResult> Conditions);
```

**Parameters**

<a name='CoAgentLib.TaskEffectEvaluation.TaskEffectEvaluation(CoAgentLib.TaskEffectCase,bool,System.Collections.Immutable.ImmutableArray_CoAgentLib.TaskEffectConditionResult_).Effect'></a>

`Effect` [TaskEffectCase](CoAgentLib.TaskEffectCase.md 'CoAgentLib\.TaskEffectCase')

The evaluated effect case\.

<a name='CoAgentLib.TaskEffectEvaluation.TaskEffectEvaluation(CoAgentLib.TaskEffectCase,bool,System.Collections.Immutable.ImmutableArray_CoAgentLib.TaskEffectConditionResult_).Matched'></a>

`Matched` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether all conditions matched\.

<a name='CoAgentLib.TaskEffectEvaluation.TaskEffectEvaluation(CoAgentLib.TaskEffectCase,bool,System.Collections.Immutable.ImmutableArray_CoAgentLib.TaskEffectConditionResult_).Conditions'></a>

`Conditions` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[TaskEffectConditionResult](CoAgentLib.TaskEffectConditionResult.md 'CoAgentLib\.TaskEffectConditionResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The result of each condition\.

## Properties

<a name='CoAgentLib.TaskEffectEvaluation.Conditions'></a>

### TaskEffectEvaluation\.Conditions Property

The result of each condition\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.TaskEffectConditionResult> Conditions { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[TaskEffectConditionResult](CoAgentLib.TaskEffectConditionResult.md 'CoAgentLib\.TaskEffectConditionResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.TaskEffectEvaluation.Effect'></a>

### TaskEffectEvaluation\.Effect Property

The evaluated effect case\.

```csharp
public CoAgentLib.TaskEffectCase Effect { get; init; }
```

**Property Value**

[TaskEffectCase](CoAgentLib.TaskEffectCase.md 'CoAgentLib\.TaskEffectCase')

<a name='CoAgentLib.TaskEffectEvaluation.Matched'></a>

### TaskEffectEvaluation\.Matched Property

Whether all conditions matched\.

```csharp
public bool Matched { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')
