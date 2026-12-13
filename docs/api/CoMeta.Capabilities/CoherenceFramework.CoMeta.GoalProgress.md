---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# GoalProgress Class

The latest observed progress toward a goal\.

```csharp
public sealed record GoalProgress : System.IEquatable<CoherenceFramework.CoMeta.GoalProgress>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → GoalProgress

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[GoalProgress](CoherenceFramework.CoMeta.GoalProgress.md 'CoherenceFramework\.CoMeta\.GoalProgress')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.GoalProgress.GoalProgress(string,System.Guid,System.Nullable_System.Guid_,CoAgentLib.PlanOutcome,System.Nullable_System.TimeSpan_,string)'></a>

### GoalProgress\(string, Guid, Nullable&lt;Guid\>, PlanOutcome, Nullable&lt;TimeSpan\>, string\) Constructor

The latest observed progress toward a goal\.

```csharp
public GoalProgress(string GoalId, System.Guid Revision, System.Nullable<System.Guid> Execution, CoAgentLib.PlanOutcome Outcome, System.Nullable<System.TimeSpan> ObservedAt, string? EvidenceId);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.GoalProgress.GoalProgress(string,System.Guid,System.Nullable_System.Guid_,CoAgentLib.PlanOutcome,System.Nullable_System.TimeSpan_,string).GoalId'></a>

`GoalId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The goal ID\.

<a name='CoherenceFramework.CoMeta.GoalProgress.GoalProgress(string,System.Guid,System.Nullable_System.Guid_,CoAgentLib.PlanOutcome,System.Nullable_System.TimeSpan_,string).Revision'></a>

`Revision` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The composition revision\.

<a name='CoherenceFramework.CoMeta.GoalProgress.GoalProgress(string,System.Guid,System.Nullable_System.Guid_,CoAgentLib.PlanOutcome,System.Nullable_System.TimeSpan_,string).Execution'></a>

`Execution` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The execution that produced the outcome, or null if there is none\.

<a name='CoherenceFramework.CoMeta.GoalProgress.GoalProgress(string,System.Guid,System.Nullable_System.Guid_,CoAgentLib.PlanOutcome,System.Nullable_System.TimeSpan_,string).Outcome'></a>

`Outcome` [PlanOutcome](../CoAgentLib/CoAgentLib.PlanOutcome.md 'CoAgentLib\.PlanOutcome')

The observed outcome\.

<a name='CoherenceFramework.CoMeta.GoalProgress.GoalProgress(string,System.Guid,System.Nullable_System.Guid_,CoAgentLib.PlanOutcome,System.Nullable_System.TimeSpan_,string).ObservedAt'></a>

`ObservedAt` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The time of the observation, or null if there is none\.

<a name='CoherenceFramework.CoMeta.GoalProgress.GoalProgress(string,System.Guid,System.Nullable_System.Guid_,CoAgentLib.PlanOutcome,System.Nullable_System.TimeSpan_,string).EvidenceId'></a>

`EvidenceId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the supporting evidence, or null if there is none\.

## Properties

<a name='CoherenceFramework.CoMeta.GoalProgress.EvidenceId'></a>

### GoalProgress\.EvidenceId Property

The ID of the supporting evidence, or null if there is none\.

```csharp
public string? EvidenceId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.GoalProgress.Execution'></a>

### GoalProgress\.Execution Property

The execution that produced the outcome, or null if there is none\.

```csharp
public System.Nullable<System.Guid> Execution { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.GoalProgress.GoalId'></a>

### GoalProgress\.GoalId Property

The goal ID\.

```csharp
public string GoalId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.GoalProgress.ObservedAt'></a>

### GoalProgress\.ObservedAt Property

The time of the observation, or null if there is none\.

```csharp
public System.Nullable<System.TimeSpan> ObservedAt { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.GoalProgress.Outcome'></a>

### GoalProgress\.Outcome Property

The observed outcome\.

```csharp
public CoAgentLib.PlanOutcome Outcome { get; init; }
```

**Property Value**

[PlanOutcome](../CoAgentLib/CoAgentLib.PlanOutcome.md 'CoAgentLib\.PlanOutcome')

<a name='CoherenceFramework.CoMeta.GoalProgress.Revision'></a>

### GoalProgress\.Revision Property

The composition revision\.

```csharp
public System.Guid Revision { get; init; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')
