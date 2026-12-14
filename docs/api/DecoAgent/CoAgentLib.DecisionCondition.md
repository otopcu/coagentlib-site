---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DecisionCondition Class

Matches a proposition in the specified part of a decision context\.

```csharp
public record DecisionCondition : System.IEquatable<CoAgentLib.DecisionCondition>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DecisionCondition

Derived<br>
↳ [GoalPriorityCondition](CoAgentLib.GoalPriorityCondition.md 'CoAgentLib\.GoalPriorityCondition')

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[DecisionCondition](CoAgentLib.DecisionCondition.md 'CoAgentLib\.DecisionCondition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.DecisionCondition.DecisionCondition(CoAgentLib.DecisionFactSource,string,CoAgentLib.DecisionFactValue)'></a>

### DecisionCondition\(DecisionFactSource, string, DecisionFactValue\) Constructor

Matches a proposition in the specified part of a decision context\.

```csharp
public DecisionCondition(CoAgentLib.DecisionFactSource Source, string PropositionId, CoAgentLib.DecisionFactValue Is);
```

**Parameters**

<a name='CoAgentLib.DecisionCondition.DecisionCondition(CoAgentLib.DecisionFactSource,string,CoAgentLib.DecisionFactValue).Source'></a>

`Source` [DecisionFactSource](CoAgentLib.DecisionFactSource.md 'CoAgentLib\.DecisionFactSource')

The type of record to read\.

<a name='CoAgentLib.DecisionCondition.DecisionCondition(CoAgentLib.DecisionFactSource,string,CoAgentLib.DecisionFactValue).PropositionId'></a>

`PropositionId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier of the proposition\.

<a name='CoAgentLib.DecisionCondition.DecisionCondition(CoAgentLib.DecisionFactSource,string,CoAgentLib.DecisionFactValue).Is'></a>

`Is` [DecisionFactValue](CoAgentLib.DecisionFactValue.md 'CoAgentLib\.DecisionFactValue')

The value that satisfies the condition\.

## Properties

<a name='CoAgentLib.DecisionCondition.Is'></a>

### DecisionCondition\.Is Property

The value that satisfies the condition\.

```csharp
public CoAgentLib.DecisionFactValue Is { get; init; }
```

**Property Value**

[DecisionFactValue](CoAgentLib.DecisionFactValue.md 'CoAgentLib\.DecisionFactValue')

<a name='CoAgentLib.DecisionCondition.PropositionId'></a>

### DecisionCondition\.PropositionId Property

The identifier of the proposition\.

```csharp
public string PropositionId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.DecisionCondition.Source'></a>

### DecisionCondition\.Source Property

The type of record to read\.

```csharp
public CoAgentLib.DecisionFactSource Source { get; init; }
```

**Property Value**

[DecisionFactSource](CoAgentLib.DecisionFactSource.md 'CoAgentLib\.DecisionFactSource')
