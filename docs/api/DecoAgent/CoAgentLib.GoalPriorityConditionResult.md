---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# GoalPriorityConditionResult Class

Reports the actual context value tested by a goal priority condition\.

```csharp
public sealed record GoalPriorityConditionResult : System.IEquatable<CoAgentLib.GoalPriorityConditionResult>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → GoalPriorityConditionResult

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[GoalPriorityConditionResult](CoAgentLib.GoalPriorityConditionResult.md 'CoAgentLib\.GoalPriorityConditionResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.GoalPriorityConditionResult.GoalPriorityConditionResult(CoAgentLib.GoalPriorityCondition,CoAgentLib.DecisionFactValue)'></a>

### GoalPriorityConditionResult\(GoalPriorityCondition, DecisionFactValue\) Constructor

Reports the actual context value tested by a goal priority condition\.

```csharp
public GoalPriorityConditionResult(CoAgentLib.GoalPriorityCondition Condition, CoAgentLib.DecisionFactValue Actual);
```

**Parameters**

<a name='CoAgentLib.GoalPriorityConditionResult.GoalPriorityConditionResult(CoAgentLib.GoalPriorityCondition,CoAgentLib.DecisionFactValue).Condition'></a>

`Condition` [GoalPriorityCondition](CoAgentLib.GoalPriorityCondition.md 'CoAgentLib\.GoalPriorityCondition')

The tested condition\.

<a name='CoAgentLib.GoalPriorityConditionResult.GoalPriorityConditionResult(CoAgentLib.GoalPriorityCondition,CoAgentLib.DecisionFactValue).Actual'></a>

`Actual` [DecisionFactValue](CoAgentLib.DecisionFactValue.md 'CoAgentLib\.DecisionFactValue')

The value found in the decision context\.

## Properties

<a name='CoAgentLib.GoalPriorityConditionResult.Actual'></a>

### GoalPriorityConditionResult\.Actual Property

The value found in the decision context\.

```csharp
public CoAgentLib.DecisionFactValue Actual { get; init; }
```

**Property Value**

[DecisionFactValue](CoAgentLib.DecisionFactValue.md 'CoAgentLib\.DecisionFactValue')

<a name='CoAgentLib.GoalPriorityConditionResult.Condition'></a>

### GoalPriorityConditionResult\.Condition Property

The tested condition\.

```csharp
public CoAgentLib.GoalPriorityCondition Condition { get; init; }
```

**Property Value**

[GoalPriorityCondition](CoAgentLib.GoalPriorityCondition.md 'CoAgentLib\.GoalPriorityCondition')
