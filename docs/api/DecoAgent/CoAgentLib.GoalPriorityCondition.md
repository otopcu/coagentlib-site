---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# GoalPriorityCondition Class

Specifies a condition for applying a goal priority\.

```csharp
public sealed record GoalPriorityCondition : CoAgentLib.DecisionCondition, System.IEquatable<CoAgentLib.GoalPriorityCondition>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [DecisionCondition](CoAgentLib.DecisionCondition.md 'CoAgentLib\.DecisionCondition') → GoalPriorityCondition

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[GoalPriorityCondition](CoAgentLib.GoalPriorityCondition.md 'CoAgentLib\.GoalPriorityCondition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.GoalPriorityCondition.GoalPriorityCondition(CoAgentLib.DecisionFactSource,string,CoAgentLib.DecisionFactValue)'></a>

### GoalPriorityCondition\(DecisionFactSource, string, DecisionFactValue\) Constructor

Specifies a condition for applying a goal priority\.

```csharp
public GoalPriorityCondition(CoAgentLib.DecisionFactSource Source, string PropositionId, CoAgentLib.DecisionFactValue Is);
```

**Parameters**

<a name='CoAgentLib.GoalPriorityCondition.GoalPriorityCondition(CoAgentLib.DecisionFactSource,string,CoAgentLib.DecisionFactValue).Source'></a>

`Source` [DecisionFactSource](CoAgentLib.DecisionFactSource.md 'CoAgentLib\.DecisionFactSource')

The type of record to read\.

<a name='CoAgentLib.GoalPriorityCondition.GoalPriorityCondition(CoAgentLib.DecisionFactSource,string,CoAgentLib.DecisionFactValue).PropositionId'></a>

`PropositionId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier of the proposition\.

<a name='CoAgentLib.GoalPriorityCondition.GoalPriorityCondition(CoAgentLib.DecisionFactSource,string,CoAgentLib.DecisionFactValue).Is'></a>

`Is` [DecisionFactValue](CoAgentLib.DecisionFactValue.md 'CoAgentLib\.DecisionFactValue')

The value that satisfies the condition\.
