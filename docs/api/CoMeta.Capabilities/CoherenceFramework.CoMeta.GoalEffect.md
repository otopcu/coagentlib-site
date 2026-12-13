---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# GoalEffect Class

An observed effect of an execution on a goal\.

```csharp
public sealed record GoalEffect : System.IEquatable<CoherenceFramework.CoMeta.GoalEffect>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → GoalEffect

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[GoalEffect](CoherenceFramework.CoMeta.GoalEffect.md 'CoherenceFramework\.CoMeta\.GoalEffect')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.GoalEffect.GoalEffect(string,CoAgentLib.PlanOutcome,System.TimeSpan,string)'></a>

### GoalEffect\(string, PlanOutcome, TimeSpan, string\) Constructor

An observed effect of an execution on a goal\.

```csharp
public GoalEffect(string GoalId, CoAgentLib.PlanOutcome Outcome, System.TimeSpan Time, string EvidenceId);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.GoalEffect.GoalEffect(string,CoAgentLib.PlanOutcome,System.TimeSpan,string).GoalId'></a>

`GoalId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The goal ID\.

<a name='CoherenceFramework.CoMeta.GoalEffect.GoalEffect(string,CoAgentLib.PlanOutcome,System.TimeSpan,string).Outcome'></a>

`Outcome` [PlanOutcome](../CoAgentLib/CoAgentLib.PlanOutcome.md 'CoAgentLib\.PlanOutcome')

The observed outcome\.

<a name='CoherenceFramework.CoMeta.GoalEffect.GoalEffect(string,CoAgentLib.PlanOutcome,System.TimeSpan,string).Time'></a>

`Time` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The time of the observation\.

<a name='CoherenceFramework.CoMeta.GoalEffect.GoalEffect(string,CoAgentLib.PlanOutcome,System.TimeSpan,string).EvidenceId'></a>

`EvidenceId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the supporting evidence\.

## Properties

<a name='CoherenceFramework.CoMeta.GoalEffect.EvidenceId'></a>

### GoalEffect\.EvidenceId Property

The ID of the supporting evidence\.

```csharp
public string EvidenceId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.GoalEffect.GoalId'></a>

### GoalEffect\.GoalId Property

The goal ID\.

```csharp
public string GoalId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.GoalEffect.Outcome'></a>

### GoalEffect\.Outcome Property

The observed outcome\.

```csharp
public CoAgentLib.PlanOutcome Outcome { get; init; }
```

**Property Value**

[PlanOutcome](../CoAgentLib/CoAgentLib.PlanOutcome.md 'CoAgentLib\.PlanOutcome')

<a name='CoherenceFramework.CoMeta.GoalEffect.Time'></a>

### GoalEffect\.Time Property

The time of the observation\.

```csharp
public System.TimeSpan Time { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')
