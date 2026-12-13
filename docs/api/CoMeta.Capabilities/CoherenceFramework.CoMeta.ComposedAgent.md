---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# ComposedAgent Class

An agent composed from a DeCo policy and up to six typed reasoning inputs\.

```csharp
public sealed class ComposedAgent : CoherenceFramework.CoMeta.ReconfigurableReasoningAgent
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged') → [ViewModelBase](../Agent/CoAgentLib.Helpers.ViewModelBase.md 'CoAgentLib\.Helpers\.ViewModelBase') → [Agent](../Agent/CoAgentLib.Agent.md 'CoAgentLib\.Agent') → [CoAgent](../CoAgentLib/CoAgentLib.CoAgent.md 'CoAgentLib\.CoAgent') → [ReconfigurableDeCoAgent](../CoAgentLib/CoAgentLib.ReconfigurableDeCoAgent.md 'CoAgentLib\.ReconfigurableDeCoAgent') → [ReconfigurableReasoningAgent](CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.md 'CoherenceFramework\.CoMeta\.ReconfigurableReasoningAgent') → ComposedAgent

## Remarks
The host supplies plans and observations\. Load and step on the agent's simulation thread\.

## Properties

<a name='CoherenceFramework.CoMeta.ComposedAgent.ActiveExecution'></a>

### ComposedAgent\.ActiveExecution Property

The running execution, or null if no plan is active\.

```csharp
public CoherenceFramework.CoMeta.Episode? ActiveExecution { get; }
```

**Property Value**

[Episode](CoherenceFramework.CoMeta.Episode.md 'CoherenceFramework\.CoMeta\.Episode')

<a name='CoherenceFramework.CoMeta.ComposedAgent.AllowCancellation'></a>

### ComposedAgent\.AllowCancellation Property

Whether RequestCancellation may stop a tracked plan\.

```csharp
public bool AllowCancellation { get; set; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.ComposedAgent.BlockedPlans'></a>

### ComposedAgent\.BlockedPlans Property

IDs of the plans that are excluded until AllowRetry releases them\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> BlockedPlans { get; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoherenceFramework.CoMeta.ComposedAgent.CanRollback'></a>

### ComposedAgent\.CanRollback Property

True if a previous composition can be restored\.

```csharp
public bool CanRollback { get; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.ComposedAgent.Memory'></a>

### ComposedAgent\.Memory Property

The history of finished executions\.

```csharp
public CoherenceFramework.CoMeta.CognitiveMemory Memory { get; }
```

**Property Value**

[CognitiveMemory](CoherenceFramework.CoMeta.CognitiveMemory.md 'CoherenceFramework\.CoMeta\.CognitiveMemory')

<a name='CoherenceFramework.CoMeta.ComposedAgent.ReplanOnMissedGoal'></a>

### ComposedAgent\.ReplanOnMissedGoal Property

Whether a failed goal effect blocks its plan and requests a new decision\.

```csharp
public bool ReplanOnMissedGoal { get; set; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.ComposedAgent.RevisionId'></a>

### ComposedAgent\.RevisionId Property

The ID of the installed composition revision\.

```csharp
public System.Guid RevisionId { get; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

## Methods

<a name='CoherenceFramework.CoMeta.ComposedAgent.AllowRetry(string)'></a>

### ComposedAgent\.AllowRetry\(string\) Method

Explicitly release a failed plan after the host has dealt with its cause\.

```csharp
public bool AllowRetry(string planId);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.AllowRetry(string).planId'></a>

`planId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.ComposedAgent.Approve(System.Guid)'></a>

### ComposedAgent\.Approve\(Guid\) Method

Installs the pending proposal after repeating its replay\.

```csharp
public void Approve(System.Guid ticket);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.Approve(System.Guid).ticket'></a>

`ticket` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The ticket of the pending review\.

<a name='CoherenceFramework.CoMeta.ComposedAgent.ClearExperienceRule()'></a>

### ComposedAgent\.ClearExperienceRule\(\) Method

Removes the rule set by UseExperience and requests a decision\.

```csharp
public void ClearExperienceRule();
```

<a name='CoherenceFramework.CoMeta.ComposedAgent.Decide(System.TimeSpan)'></a>

### ComposedAgent\.Decide\(TimeSpan\) Method

Request a fresh decision and step once, respecting the current plan's completion\.

```csharp
public void Decide(System.TimeSpan simulationTime);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.Decide(System.TimeSpan).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoherenceFramework.CoMeta.ComposedAgent.GetGoal(string)'></a>

### ComposedAgent\.GetGoal\(string\) Method

Gets the progress of a goal in the current revision\. The outcome is Unknown until an effect is recorded\.

```csharp
public CoherenceFramework.CoMeta.GoalProgress GetGoal(string goalId);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.GetGoal(string).goalId'></a>

`goalId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

A goal ID of the installed policy\.

**Returns**

[GoalProgress](CoherenceFramework.CoMeta.GoalProgress.md 'CoherenceFramework\.CoMeta\.GoalProgress')

<a name='CoherenceFramework.CoMeta.ComposedAgent.IsBlocked(string)'></a>

### ComposedAgent\.IsBlocked\(string\) Method

Returns true if the plan is blocked after a failure\.

```csharp
protected override bool IsBlocked(string planId);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.IsBlocked(string).planId'></a>

`planId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The plan key\.

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.ComposedAgent.IsPlanComplete(string,System.TimeSpan)'></a>

### ComposedAgent\.IsPlanComplete\(string, TimeSpan\) Method

Checks the active plan, applies cancellation and time limits and records the finished episode\.

```csharp
protected override bool IsPlanComplete(string planId, System.TimeSpan time);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.IsPlanComplete(string,System.TimeSpan).planId'></a>

`planId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The plan key\.

<a name='CoherenceFramework.CoMeta.ComposedAgent.IsPlanComplete(string,System.TimeSpan).time'></a>

`time` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The current simulation time\.

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
True if the plan has ended\.

<a name='CoherenceFramework.CoMeta.ComposedAgent.LearnPriority(double[])'></a>

### ComposedAgent\.LearnPriority\(double\[\]\) Method

Search supplied priorities\. Prefer no regressions and then the smallest effective edit\.

```csharp
public CoherenceFramework.CoMeta.RevisionReview LearnPriority(params double[] values);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.LearnPriority(double[]).values'></a>

`values` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[\[\]](https://learn.microsoft.com/en-us/dotnet/api/system.array 'System\.Array')

**Returns**

[RevisionReview](CoherenceFramework.CoMeta.RevisionReview.md 'CoherenceFramework\.CoMeta\.RevisionReview')

<a name='CoherenceFramework.CoMeta.ComposedAgent.Load(string,System.Collections.Generic.IEnumerable_CoAgentLib.IPlan_)'></a>

### ComposedAgent\.Load\(string, IEnumerable&lt;IPlan\>\) Method

Validate the complete document, its sibling models and all plan bindings before returning\.

```csharp
public static CoherenceFramework.CoMeta.ComposedAgent Load(string path, System.Collections.Generic.IEnumerable<CoAgentLib.IPlan> plans);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.Load(string,System.Collections.Generic.IEnumerable_CoAgentLib.IPlan_).path'></a>

`path` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ComposedAgent.Load(string,System.Collections.Generic.IEnumerable_CoAgentLib.IPlan_).plans'></a>

`plans` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[IPlan](../Agent/CoAgentLib.IPlan.md 'CoAgentLib\.IPlan')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

**Returns**

[ComposedAgent](CoherenceFramework.CoMeta.ComposedAgent.md 'CoherenceFramework\.CoMeta\.ComposedAgent')

<a name='CoherenceFramework.CoMeta.ComposedAgent.OnIndividualModelChanged()'></a>

### ComposedAgent\.OnIndividualModelChanged\(\) Method

Assigns a new revision ID and discards the rollback point\.

```csharp
protected override void OnIndividualModelChanged();
```

<a name='CoherenceFramework.CoMeta.ComposedAgent.RecordEffect(System.Guid,CoherenceFramework.CoMeta.GoalEffect)'></a>

### ComposedAgent\.RecordEffect\(Guid, GoalEffect\) Method

Attach a separately observed effect to the original goal, even after reconfiguration\.

```csharp
public void RecordEffect(System.Guid execution, CoherenceFramework.CoMeta.GoalEffect effect);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.RecordEffect(System.Guid,CoherenceFramework.CoMeta.GoalEffect).execution'></a>

`execution` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

<a name='CoherenceFramework.CoMeta.ComposedAgent.RecordEffect(System.Guid,CoherenceFramework.CoMeta.GoalEffect).effect'></a>

`effect` [GoalEffect](CoherenceFramework.CoMeta.GoalEffect.md 'CoherenceFramework\.CoMeta\.GoalEffect')

<a name='CoherenceFramework.CoMeta.ComposedAgent.ReplaceComposition(string)'></a>

### ComposedAgent\.ReplaceComposition\(string\) Method

Stage all bindings on a private agent\. No plans are started by validation\.

```csharp
public void ReplaceComposition(string path);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.ReplaceComposition(string).path'></a>

`path` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ComposedAgent.RequestCancellation()'></a>

### ComposedAgent\.RequestCancellation\(\) Method

Requests that the active tracked plan stop at the next step\.

```csharp
public bool RequestCancellation();
```

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
False if cancellation is not allowed, no tracked plan is active or a stop is already requested\.

<a name='CoherenceFramework.CoMeta.ComposedAgent.ReviewComposition(string)'></a>

### ComposedAgent\.ReviewComposition\(string\) Method

Compare a proposed set under identical inputs and current plan availability\.

```csharp
public CoherenceFramework.CoMeta.RevisionReview ReviewComposition(string path);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.ReviewComposition(string).path'></a>

`path` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[RevisionReview](CoherenceFramework.CoMeta.RevisionReview.md 'CoherenceFramework\.CoMeta\.RevisionReview')

<a name='CoherenceFramework.CoMeta.ComposedAgent.Rollback()'></a>

### ComposedAgent\.Rollback\(\) Method

Restore the last complete set, with fresh revision identifiers\.

```csharp
public void Rollback();
```

<a name='CoherenceFramework.CoMeta.ComposedAgent.Run(CoAgentLib.Envi)'></a>

### ComposedAgent\.Run\(Envi\) Method

Sets the environment of the agent\. Use Step or Decide to advance it\.

```csharp
public override void Run(CoAgentLib.Envi world);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.Run(CoAgentLib.Envi).world'></a>

`world` [Envi](../Agent/CoAgentLib.Envi.md 'CoAgentLib\.Envi')

The environment\.

<a name='CoherenceFramework.CoMeta.ComposedAgent.StartPlan(string,CoAgentLib.IPlan,System.TimeSpan)'></a>

### ComposedAgent\.StartPlan\(string, IPlan, TimeSpan\) Method

Starts a plan and records its decision context\.

```csharp
protected override void StartPlan(string planId, CoAgentLib.IPlan plan, System.TimeSpan time);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.StartPlan(string,CoAgentLib.IPlan,System.TimeSpan).planId'></a>

`planId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The plan key\.

<a name='CoherenceFramework.CoMeta.ComposedAgent.StartPlan(string,CoAgentLib.IPlan,System.TimeSpan).plan'></a>

`plan` [IPlan](../Agent/CoAgentLib.IPlan.md 'CoAgentLib\.IPlan')

The plan to start\.

<a name='CoherenceFramework.CoMeta.ComposedAgent.StartPlan(string,CoAgentLib.IPlan,System.TimeSpan).time'></a>

`time` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The current simulation time\.

<a name='CoherenceFramework.CoMeta.ComposedAgent.UseExperience(string,double,string[])'></a>

### ComposedAgent\.UseExperience\(string, double, string\[\]\) Method

Use the latest achieved episode with matching positive cues to prioritize one goal\.

```csharp
public void UseExperience(string goal, double priority, params string[] cues);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.UseExperience(string,double,string[]).goal'></a>

`goal` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ComposedAgent.UseExperience(string,double,string[]).priority'></a>

`priority` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoherenceFramework.CoMeta.ComposedAgent.UseExperience(string,double,string[]).cues'></a>

`cues` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[\[\]](https://learn.microsoft.com/en-us/dotnet/api/system.array 'System\.Array')

<a name='CoherenceFramework.CoMeta.ComposedAgent.VerifyChoice(System.Guid,string,string)'></a>

### ComposedAgent\.VerifyChoice\(Guid, string, string\) Method

Use an independent reference decision\. Completion is never a training label\.

```csharp
public void VerifyChoice(System.Guid execution, string expectedPlan, string evidenceId);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ComposedAgent.VerifyChoice(System.Guid,string,string).execution'></a>

`execution` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

<a name='CoherenceFramework.CoMeta.ComposedAgent.VerifyChoice(System.Guid,string,string).expectedPlan'></a>

`expectedPlan` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ComposedAgent.VerifyChoice(System.Guid,string,string).evidenceId'></a>

`evidenceId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
