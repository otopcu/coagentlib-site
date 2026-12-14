---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskEffectConditionResult Class

Reports the context value tested by a task effect condition\.

```csharp
public sealed record TaskEffectConditionResult : System.IEquatable<CoAgentLib.TaskEffectConditionResult>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskEffectConditionResult

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[TaskEffectConditionResult](CoAgentLib.TaskEffectConditionResult.md 'CoAgentLib\.TaskEffectConditionResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.TaskEffectConditionResult.TaskEffectConditionResult(CoAgentLib.DecisionCondition,CoAgentLib.DecisionFactValue)'></a>

### TaskEffectConditionResult\(DecisionCondition, DecisionFactValue\) Constructor

Reports the context value tested by a task effect condition\.

```csharp
public TaskEffectConditionResult(CoAgentLib.DecisionCondition Condition, CoAgentLib.DecisionFactValue Actual);
```

**Parameters**

<a name='CoAgentLib.TaskEffectConditionResult.TaskEffectConditionResult(CoAgentLib.DecisionCondition,CoAgentLib.DecisionFactValue).Condition'></a>

`Condition` [DecisionCondition](CoAgentLib.DecisionCondition.md 'CoAgentLib\.DecisionCondition')

The tested condition\.

<a name='CoAgentLib.TaskEffectConditionResult.TaskEffectConditionResult(CoAgentLib.DecisionCondition,CoAgentLib.DecisionFactValue).Actual'></a>

`Actual` [DecisionFactValue](CoAgentLib.DecisionFactValue.md 'CoAgentLib\.DecisionFactValue')

The value found in the decision context\.

## Properties

<a name='CoAgentLib.TaskEffectConditionResult.Actual'></a>

### TaskEffectConditionResult\.Actual Property

The value found in the decision context\.

```csharp
public CoAgentLib.DecisionFactValue Actual { get; init; }
```

**Property Value**

[DecisionFactValue](CoAgentLib.DecisionFactValue.md 'CoAgentLib\.DecisionFactValue')

<a name='CoAgentLib.TaskEffectConditionResult.Condition'></a>

### TaskEffectConditionResult\.Condition Property

The tested condition\.

```csharp
public CoAgentLib.DecisionCondition Condition { get; init; }
```

**Property Value**

[DecisionCondition](CoAgentLib.DecisionCondition.md 'CoAgentLib\.DecisionCondition')
