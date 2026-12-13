---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# WorldModel Class

Stores an agent's perception history, current observations, and current beliefs\.

```csharp
public sealed class WorldModel
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → WorldModel

## Remarks
Update the model from the owning agent's execution loop\. Its views reflect updates to that model\.

## Constructors

<a name='CoAgentLib.WorldModel.WorldModel()'></a>

### WorldModel\(\) Constructor

Creates an empty world model for an agent\.

```csharp
public WorldModel();
```

## Properties

<a name='CoAgentLib.WorldModel.Applicability'></a>

### WorldModel\.Applicability Property

Gets the latest precondition assessment for each checked task\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<string,CoAgentLib.PlanApplicability> Applicability { get; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[PlanApplicability](CoAgentLib.PlanApplicability.md 'CoAgentLib\.PlanApplicability')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.WorldModel.Assessments'></a>

### WorldModel\.Assessments Property

Gets the latest assessment of each proposition by each model\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<(string ModelId,string PropositionId),CoAgentLib.PropositionAssessment> Assessments { get; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[PropositionAssessment](CoAgentLib.PropositionAssessment.md 'CoAgentLib\.PropositionAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.WorldModel.Beliefs'></a>

### WorldModel\.Beliefs Property

Gets the propositions the agent currently holds as beliefs, indexed by proposition identifier\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<string,CoAgentLib.Belief> Beliefs { get; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[Belief](CoAgentLib.Belief.md 'CoAgentLib\.Belief')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.WorldModel.Observations'></a>

### WorldModel\.Observations Property

Gets the latest observation for each proposition, indexed by proposition identifier\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<string,CoAgentLib.Observation> Observations { get; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[Observation](CoAgentLib.Observation.md 'CoAgentLib\.Observation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.WorldModel.PerceptionHistory'></a>

### WorldModel\.PerceptionHistory Property

Gets recorded percepts in arrival order\. Use their timestamps to assess temporal relationships\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.Percept> PerceptionHistory { get; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[Percept](CoAgentLib.Percept.md 'CoAgentLib\.Percept')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

## Methods

<a name='CoAgentLib.WorldModel.Clear()'></a>

### WorldModel\.Clear\(\) Method

Clears the percepts, observations, and beliefs recorded for the current session\.

```csharp
public void Clear();
```

<a name='CoAgentLib.WorldModel.CreateDecisionContext(System.TimeSpan)'></a>

### WorldModel\.CreateDecisionContext\(TimeSpan\) Method

Captures the currently recorded observations and beliefs available for a decision\.

```csharp
public CoAgentLib.DecisionContext CreateDecisionContext(System.TimeSpan simulationTime);
```

**Parameters**

<a name='CoAgentLib.WorldModel.CreateDecisionContext(System.TimeSpan).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

**Returns**

[DecisionContext](CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

## Remarks
The context is independent of subsequent updates to this model\.

<a name='CoAgentLib.WorldModel.ExpireObservations(System.TimeSpan)'></a>

### WorldModel\.ExpireObservations\(TimeSpan\) Method

Withdraws expired readings and their dependent judgments on the agent's clock\.

```csharp
public void ExpireObservations(System.TimeSpan simulationTime);
```

**Parameters**

<a name='CoAgentLib.WorldModel.ExpireObservations(System.TimeSpan).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.WorldModel.RecordApplicability(CoAgentLib.PlanApplicability)'></a>

### WorldModel\.RecordApplicability\(PlanApplicability\) Method

Records a task's current applicability unless a newer check is available\.

```csharp
public void RecordApplicability(CoAgentLib.PlanApplicability assessment);
```

**Parameters**

<a name='CoAgentLib.WorldModel.RecordApplicability(CoAgentLib.PlanApplicability).assessment'></a>

`assessment` [PlanApplicability](CoAgentLib.PlanApplicability.md 'CoAgentLib\.PlanApplicability')

<a name='CoAgentLib.WorldModel.RecordAssessment(CoAgentLib.PropositionAssessment)'></a>

### WorldModel\.RecordAssessment\(PropositionAssessment\) Method

Records a proposition assessment unless a more recent assessment is available\.

```csharp
public void RecordAssessment(CoAgentLib.PropositionAssessment assessment);
```

**Parameters**

<a name='CoAgentLib.WorldModel.RecordAssessment(CoAgentLib.PropositionAssessment).assessment'></a>

`assessment` [PropositionAssessment](CoAgentLib.PropositionAssessment.md 'CoAgentLib\.PropositionAssessment')

<a name='CoAgentLib.WorldModel.RecordObservation(CoAgentLib.Observation)'></a>

### WorldModel\.RecordObservation\(Observation\) Method

Replaces an observation and retires judgments that depended on the previous reading\.

```csharp
public bool RecordObservation(CoAgentLib.Observation observation);
```

**Parameters**

<a name='CoAgentLib.WorldModel.RecordObservation(CoAgentLib.Observation).observation'></a>

`observation` [Observation](CoAgentLib.Observation.md 'CoAgentLib\.Observation')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
True if the observation was accepted\. A later arrival can replace one with the same timestamp\.

<a name='CoAgentLib.WorldModel.RecordPercept(CoAgentLib.Percept)'></a>

### WorldModel\.RecordPercept\(Percept\) Method

Records a percept once per identifier\.

```csharp
public bool RecordPercept(CoAgentLib.Percept percept);
```

**Parameters**

<a name='CoAgentLib.WorldModel.RecordPercept(CoAgentLib.Percept).percept'></a>

`percept` [Percept](CoAgentLib.Percept.md 'CoAgentLib\.Percept')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
True if the percept was added\.

<a name='CoAgentLib.WorldModel.SetBelief(CoAgentLib.Belief)'></a>

### WorldModel\.SetBelief\(Belief\) Method

Sets an explicit belief, replacing any tracked support for the same claim\.

```csharp
public void SetBelief(CoAgentLib.Belief belief);
```

**Parameters**

<a name='CoAgentLib.WorldModel.SetBelief(CoAgentLib.Belief).belief'></a>

`belief` [Belief](CoAgentLib.Belief.md 'CoAgentLib\.Belief')

<a name='CoAgentLib.WorldModel.SupportBelief(string,CoAgentLib.Proposition,bool,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_)'></a>

### WorldModel\.SupportBelief\(string, Proposition, bool, TimeSpan, ImmutableArray&lt;string\>\) Method

Records a source's judgment grounded in all the specified observations\.

```csharp
public void SupportBelief(string sourceId, CoAgentLib.Proposition claim, bool holds, System.TimeSpan assessedAt, params System.Collections.Immutable.ImmutableArray<string> observationIds);
```

**Parameters**

<a name='CoAgentLib.WorldModel.SupportBelief(string,CoAgentLib.Proposition,bool,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).sourceId'></a>

`sourceId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.WorldModel.SupportBelief(string,CoAgentLib.Proposition,bool,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).claim'></a>

`claim` [Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

<a name='CoAgentLib.WorldModel.SupportBelief(string,CoAgentLib.Proposition,bool,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).holds'></a>

`holds` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.WorldModel.SupportBelief(string,CoAgentLib.Proposition,bool,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).assessedAt'></a>

`assessedAt` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.WorldModel.SupportBelief(string,CoAgentLib.Proposition,bool,System.TimeSpan,System.Collections.Immutable.ImmutableArray_string_).observationIds'></a>

`observationIds` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

## Remarks
Use distinct source IDs for independent assessments of a claim\. Opposing judgments
suspend the belief until the sources agree or one loses its grounds\.

<a name='CoAgentLib.WorldModel.WithdrawBelief(string)'></a>

### WorldModel\.WithdrawBelief\(string\) Method

Withdraws a belief so the proposition has no active belief in the model\.

```csharp
public bool WithdrawBelief(string propositionId);
```

**Parameters**

<a name='CoAgentLib.WorldModel.WithdrawBelief(string).propositionId'></a>

`propositionId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
True if a belief was withdrawn\.

<a name='CoAgentLib.WorldModel.WithdrawObservation(string)'></a>

### WorldModel\.WithdrawObservation\(string\) Method

Withdraws an observation when it no longer represents the current situation\.

```csharp
public bool WithdrawObservation(string propositionId);
```

**Parameters**

<a name='CoAgentLib.WorldModel.WithdrawObservation(string).propositionId'></a>

`propositionId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
True if an observation was withdrawn\.

<a name='CoAgentLib.WorldModel.WithdrawSupport(string,string)'></a>

### WorldModel\.WithdrawSupport\(string, string\) Method

Retracts one model's judgment and reconciles the remaining independent grounds\.

```csharp
public bool WithdrawSupport(string sourceId, string claimId);
```

**Parameters**

<a name='CoAgentLib.WorldModel.WithdrawSupport(string,string).sourceId'></a>

`sourceId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.WorldModel.WithdrawSupport(string,string).claimId'></a>

`claimId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')
