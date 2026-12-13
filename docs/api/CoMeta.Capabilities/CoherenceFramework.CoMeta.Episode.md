---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# Episode Class

The original inputs and model identity stay attached to delayed feedback\.

```csharp
public sealed record Episode : System.IEquatable<CoherenceFramework.CoMeta.Episode>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → Episode

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[Episode](CoherenceFramework.CoMeta.Episode.md 'CoherenceFramework\.CoMeta\.Episode')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice)'></a>

### Episode\(Guid, Guid, ModelDecision, ReasoningDecision, ImmutableArray&lt;Observation\>, ImmutableArray&lt;Belief\>, ImmutableArray&lt;string\>, ExecutionStatus, bool, Nullable&lt;TimeSpan\>, GoalEffect, VerifiedChoice\) Constructor

The original inputs and model identity stay attached to delayed feedback\.

```csharp
public Episode(System.Guid Id, System.Guid Revision, CoAgentLib.ModelDecision Decision, CoherenceFramework.CoMeta.ReasoningDecision Reasoning, System.Collections.Immutable.ImmutableArray<CoAgentLib.Observation> Observations, System.Collections.Immutable.ImmutableArray<CoAgentLib.Belief> Beliefs, System.Collections.Immutable.ImmutableArray<string> Goals, CoherenceFramework.CoMeta.ExecutionStatus Status, bool ReturnValue, System.Nullable<System.TimeSpan> Finished=null, CoherenceFramework.CoMeta.GoalEffect? Effect=null, CoherenceFramework.CoMeta.VerifiedChoice? Verification=null);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).Id'></a>

`Id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The execution ID\.

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).Revision'></a>

`Revision` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The composition revision that made the decision\.

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).Decision'></a>

`Decision` [ModelDecision](../CoAgentLib/CoAgentLib.ModelDecision.md 'CoAgentLib\.ModelDecision')

The ranked actions and the selected plan\.

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).Reasoning'></a>

`Reasoning` [ReasoningDecision](CoherenceFramework.CoMeta.ReasoningDecision.md 'CoherenceFramework\.CoMeta\.ReasoningDecision')

The reasoning behind the decision\.

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).Observations'></a>

`Observations` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[Observation](../Agent/CoAgentLib.Observation.md 'CoAgentLib\.Observation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The observations available at decision time\.

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).Beliefs'></a>

`Beliefs` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[Belief](../Agent/CoAgentLib.Belief.md 'CoAgentLib\.Belief')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The beliefs available at decision time\.

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).Goals'></a>

`Goals` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The goal IDs of the policy\.

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).Status'></a>

`Status` [ExecutionStatus](CoherenceFramework.CoMeta.ExecutionStatus.md 'CoherenceFramework\.CoMeta\.ExecutionStatus')

The execution status\.

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).ReturnValue'></a>

`ReturnValue` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

The value returned by the plan when it started\.

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).Finished'></a>

`Finished` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The time at which the execution ended, or null while it runs\.

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).Effect'></a>

`Effect` [GoalEffect](CoherenceFramework.CoMeta.GoalEffect.md 'CoherenceFramework\.CoMeta\.GoalEffect')

The observed goal effect, if recorded\.

<a name='CoherenceFramework.CoMeta.Episode.Episode(System.Guid,System.Guid,CoAgentLib.ModelDecision,CoherenceFramework.CoMeta.ReasoningDecision,System.Collections.Immutable.ImmutableArray_CoAgentLib.Observation_,System.Collections.Immutable.ImmutableArray_CoAgentLib.Belief_,System.Collections.Immutable.ImmutableArray_string_,CoherenceFramework.CoMeta.ExecutionStatus,bool,System.Nullable_System.TimeSpan_,CoherenceFramework.CoMeta.GoalEffect,CoherenceFramework.CoMeta.VerifiedChoice).Verification'></a>

`Verification` [VerifiedChoice](CoherenceFramework.CoMeta.VerifiedChoice.md 'CoherenceFramework\.CoMeta\.VerifiedChoice')

The reference choice, if recorded\.

## Properties

<a name='CoherenceFramework.CoMeta.Episode.Beliefs'></a>

### Episode\.Beliefs Property

The beliefs available at decision time\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.Belief> Beliefs { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[Belief](../Agent/CoAgentLib.Belief.md 'CoAgentLib\.Belief')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoherenceFramework.CoMeta.Episode.Decision'></a>

### Episode\.Decision Property

The ranked actions and the selected plan\.

```csharp
public CoAgentLib.ModelDecision Decision { get; init; }
```

**Property Value**

[ModelDecision](../CoAgentLib/CoAgentLib.ModelDecision.md 'CoAgentLib\.ModelDecision')

<a name='CoherenceFramework.CoMeta.Episode.Effect'></a>

### Episode\.Effect Property

The observed goal effect, if recorded\.

```csharp
public CoherenceFramework.CoMeta.GoalEffect? Effect { get; init; }
```

**Property Value**

[GoalEffect](CoherenceFramework.CoMeta.GoalEffect.md 'CoherenceFramework\.CoMeta\.GoalEffect')

<a name='CoherenceFramework.CoMeta.Episode.Finished'></a>

### Episode\.Finished Property

The time at which the execution ended, or null while it runs\.

```csharp
public System.Nullable<System.TimeSpan> Finished { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Episode.Goals'></a>

### Episode\.Goals Property

The goal IDs of the policy\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> Goals { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoherenceFramework.CoMeta.Episode.Id'></a>

### Episode\.Id Property

The execution ID\.

```csharp
public System.Guid Id { get; init; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

<a name='CoherenceFramework.CoMeta.Episode.Observations'></a>

### Episode\.Observations Property

The observations available at decision time\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.Observation> Observations { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[Observation](../Agent/CoAgentLib.Observation.md 'CoAgentLib\.Observation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoherenceFramework.CoMeta.Episode.Reasoning'></a>

### Episode\.Reasoning Property

The reasoning behind the decision\.

```csharp
public CoherenceFramework.CoMeta.ReasoningDecision Reasoning { get; init; }
```

**Property Value**

[ReasoningDecision](CoherenceFramework.CoMeta.ReasoningDecision.md 'CoherenceFramework\.CoMeta\.ReasoningDecision')

<a name='CoherenceFramework.CoMeta.Episode.ReturnValue'></a>

### Episode\.ReturnValue Property

The value returned by the plan when it started\.

```csharp
public bool ReturnValue { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.Episode.Revision'></a>

### Episode\.Revision Property

The composition revision that made the decision\.

```csharp
public System.Guid Revision { get; init; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

<a name='CoherenceFramework.CoMeta.Episode.Status'></a>

### Episode\.Status Property

The execution status\.

```csharp
public CoherenceFramework.CoMeta.ExecutionStatus Status { get; init; }
```

**Property Value**

[ExecutionStatus](CoherenceFramework.CoMeta.ExecutionStatus.md 'CoherenceFramework\.CoMeta\.ExecutionStatus')

<a name='CoherenceFramework.CoMeta.Episode.Verification'></a>

### Episode\.Verification Property

The reference choice, if recorded\.

```csharp
public CoherenceFramework.CoMeta.VerifiedChoice? Verification { get; init; }
```

**Property Value**

[VerifiedChoice](CoherenceFramework.CoMeta.VerifiedChoice.md 'CoherenceFramework\.CoMeta\.VerifiedChoice')
