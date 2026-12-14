---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# GoalPriorityEvaluation Class

Reports the priority supplied to the solver and the conditions that determined it\.

```csharp
public sealed record GoalPriorityEvaluation : System.IEquatable<CoAgentLib.GoalPriorityEvaluation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → GoalPriorityEvaluation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[GoalPriorityEvaluation](CoAgentLib.GoalPriorityEvaluation.md 'CoAgentLib\.GoalPriorityEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.GoalPriorityEvaluation.GoalPriorityEvaluation(double,bool,System.Collections.Immutable.ImmutableArray_CoAgentLib.GoalPriorityConditionResult_)'></a>

### GoalPriorityEvaluation\(double, bool, ImmutableArray&lt;GoalPriorityConditionResult\>\) Constructor

Reports the priority supplied to the solver and the conditions that determined it\.

```csharp
public GoalPriorityEvaluation(double Priority, bool Matched, System.Collections.Immutable.ImmutableArray<CoAgentLib.GoalPriorityConditionResult> Conditions);
```

**Parameters**

<a name='CoAgentLib.GoalPriorityEvaluation.GoalPriorityEvaluation(double,bool,System.Collections.Immutable.ImmutableArray_CoAgentLib.GoalPriorityConditionResult_).Priority'></a>

`Priority` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The priority supplied to the solver\.

<a name='CoAgentLib.GoalPriorityEvaluation.GoalPriorityEvaluation(double,bool,System.Collections.Immutable.ImmutableArray_CoAgentLib.GoalPriorityConditionResult_).Matched'></a>

`Matched` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether all conditions matched\.

<a name='CoAgentLib.GoalPriorityEvaluation.GoalPriorityEvaluation(double,bool,System.Collections.Immutable.ImmutableArray_CoAgentLib.GoalPriorityConditionResult_).Conditions'></a>

`Conditions` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[GoalPriorityConditionResult](CoAgentLib.GoalPriorityConditionResult.md 'CoAgentLib\.GoalPriorityConditionResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The result of each condition\.

## Properties

<a name='CoAgentLib.GoalPriorityEvaluation.Conditions'></a>

### GoalPriorityEvaluation\.Conditions Property

The result of each condition\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.GoalPriorityConditionResult> Conditions { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[GoalPriorityConditionResult](CoAgentLib.GoalPriorityConditionResult.md 'CoAgentLib\.GoalPriorityConditionResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.GoalPriorityEvaluation.Matched'></a>

### GoalPriorityEvaluation\.Matched Property

Whether all conditions matched\.

```csharp
public bool Matched { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.GoalPriorityEvaluation.Priority'></a>

### GoalPriorityEvaluation\.Priority Property

The priority supplied to the solver\.

```csharp
public double Priority { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
