---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskEffectCase Class

Describes an expected effect and the conditions under which it applies\.

```csharp
public sealed record TaskEffectCase : System.IEquatable<CoAgentLib.TaskEffectCase>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskEffectCase

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[TaskEffectCase](CoAgentLib.TaskEffectCase.md 'CoAgentLib\.TaskEffectCase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.TaskEffectCase.TaskEffectCase(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.DecisionCondition_,CoAgentLib.TaskContribution)'></a>

### TaskEffectCase\(string, ImmutableArray&lt;DecisionCondition\>, TaskContribution\) Constructor

Describes an expected effect and the conditions under which it applies\.

```csharp
public TaskEffectCase(string ExpectedEffect, System.Collections.Immutable.ImmutableArray<CoAgentLib.DecisionCondition> WhenAll, CoAgentLib.TaskContribution Contribution);
```

**Parameters**

<a name='CoAgentLib.TaskEffectCase.TaskEffectCase(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.DecisionCondition_,CoAgentLib.TaskContribution).ExpectedEffect'></a>

`ExpectedEffect` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

A description of the expected effect\.

<a name='CoAgentLib.TaskEffectCase.TaskEffectCase(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.DecisionCondition_,CoAgentLib.TaskContribution).WhenAll'></a>

`WhenAll` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[DecisionCondition](CoAgentLib.DecisionCondition.md 'CoAgentLib\.DecisionCondition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The conditions that must all match for the effect to apply\.

<a name='CoAgentLib.TaskEffectCase.TaskEffectCase(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.DecisionCondition_,CoAgentLib.TaskContribution).Contribution'></a>

`Contribution` [TaskContribution](CoAgentLib.TaskContribution.md 'CoAgentLib\.TaskContribution')

How the effect contributes to the goal\.

## Properties

<a name='CoAgentLib.TaskEffectCase.Contribution'></a>

### TaskEffectCase\.Contribution Property

How the effect contributes to the goal\.

```csharp
public CoAgentLib.TaskContribution Contribution { get; init; }
```

**Property Value**

[TaskContribution](CoAgentLib.TaskContribution.md 'CoAgentLib\.TaskContribution')

<a name='CoAgentLib.TaskEffectCase.ExpectedEffect'></a>

### TaskEffectCase\.ExpectedEffect Property

A description of the expected effect\.

```csharp
public string ExpectedEffect { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.TaskEffectCase.WhenAll'></a>

### TaskEffectCase\.WhenAll Property

The conditions that must all match for the effect to apply\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.DecisionCondition> WhenAll { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[DecisionCondition](CoAgentLib.DecisionCondition.md 'CoAgentLib\.DecisionCondition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')
