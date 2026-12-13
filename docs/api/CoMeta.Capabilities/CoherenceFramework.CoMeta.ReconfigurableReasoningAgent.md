---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# ReconfigurableReasoningAgent Class

Combines replaceable ExCo explanations and DdCo proofs with a bound DeCo policy\.

```csharp
public abstract class ReconfigurableReasoningAgent : CoAgentLib.ReconfigurableDeCoAgent, CoAgentLib.IExCoAgent, CoAgentLib.IDdCoAgent
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged') → [ViewModelBase](../Agent/CoAgentLib.Helpers.ViewModelBase.md 'CoAgentLib\.Helpers\.ViewModelBase') → [Agent](../Agent/CoAgentLib.Agent.md 'CoAgentLib\.Agent') → [CoAgent](../CoAgentLib/CoAgentLib.CoAgent.md 'CoAgentLib\.CoAgent') → [ReconfigurableDeCoAgent](../CoAgentLib/CoAgentLib.ReconfigurableDeCoAgent.md 'CoAgentLib\.ReconfigurableDeCoAgent') → ReconfigurableReasoningAgent

Derived<br>
↳ [ComposedAgent](CoherenceFramework.CoMeta.ComposedAgent.md 'CoherenceFramework\.CoMeta\.ComposedAgent')

Implements [IExCoAgent](../ExcoAgent/CoAgentLib.IExCoAgent.md 'CoAgentLib\.IExCoAgent'), [IDdCoAgent](../DdcoAgent/CoAgentLib.IDdCoAgent.md 'CoAgentLib\.IDdCoAgent')

## Remarks
Load DeCo first\. Install both reasoning models before the first step, then replace either
or both between steps\. An adopted hypothesis may name a DeCo goal\. Only a proof can satisfy a
mandatory task requirement\. The host supplies the fixed policy for adopting a hypothesis\.
A [ComposedAgent](CoherenceFramework.CoMeta.ComposedAgent.md 'CoherenceFramework\.CoMeta\.ComposedAgent') installs only the inputs declared in its document\.

## Constructors

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ReconfigurableReasoningAgent(System.Collections.Generic.IEnumerable_CoAgentLib.TaskPreconditionRule_,double,double)'></a>

### ReconfigurableReasoningAgent\(IEnumerable&lt;TaskPreconditionRule\>, double, double\) Constructor

Creates an agent with a fixed policy for adopting hypotheses\.

```csharp
protected ReconfigurableReasoningAgent(System.Collections.Generic.IEnumerable<CoAgentLib.TaskPreconditionRule> requirements, double adoptionMargin, double adoptedPriority);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ReconfigurableReasoningAgent(System.Collections.Generic.IEnumerable_CoAgentLib.TaskPreconditionRule_,double,double).requirements'></a>

`requirements` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TaskPreconditionRule](../DdcoAgent/CoAgentLib.TaskPreconditionRule.md 'CoAgentLib\.TaskPreconditionRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The preconditions that DdCo must prove for DeCo actions\.

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ReconfigurableReasoningAgent(System.Collections.Generic.IEnumerable_CoAgentLib.TaskPreconditionRule_,double,double).adoptionMargin'></a>

`adoptionMargin` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The activation lead required to adopt a hypothesis, from 0 to 2\.

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ReconfigurableReasoningAgent(System.Collections.Generic.IEnumerable_CoAgentLib.TaskPreconditionRule_,double,double).adoptedPriority'></a>

`adoptedPriority` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The priority given to the goal of an adopted hypothesis, from 0 to 1\.

## Properties

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.DdCo'></a>

### ReconfigurableReasoningAgent\.DdCo Property

The capability that evaluates deductions\.

```csharp
public CoAgentLib.DdCoCapability DdCo { get; }
```

Implements [DdCo](../DdcoAgent/CoAgentLib.IDdCoAgent.md#CoAgentLib.IDdCoAgent.DdCo 'CoAgentLib\.IDdCoAgent\.DdCo')

**Property Value**

[DdCoCapability](../DdcoAgent/CoAgentLib.DdCoCapability.md 'CoAgentLib\.DdCoCapability')

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.DdCoRevision'></a>

### ReconfigurableReasoningAgent\.DdCoRevision Property

The installed DdCo revision, or 0 if none is installed\.

```csharp
public int DdCoRevision { get; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ExCo'></a>

### ReconfigurableReasoningAgent\.ExCo Property

The capability that evaluates explanations\.

```csharp
public CoAgentLib.ExCoCapability ExCo { get; }
```

Implements [ExCo](../ExcoAgent/CoAgentLib.IExCoAgent.md#CoAgentLib.IExCoAgent.ExCo 'CoAgentLib\.IExCoAgent\.ExCo')

**Property Value**

[ExCoCapability](../ExcoAgent/CoAgentLib.ExCoCapability.md 'CoAgentLib\.ExCoCapability')

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ExCoRevision'></a>

### ReconfigurableReasoningAgent\.ExCoRevision Property

The installed ExCo revision, or 0 if none is installed\.

```csharp
public int ExCoRevision { get; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.LastReasoning'></a>

### ReconfigurableReasoningAgent\.LastReasoning Property

The reasoning behind the latest decision, or null if there is none\.

```csharp
public CoherenceFramework.CoMeta.ReasoningDecision? LastReasoning { get; }
```

**Property Value**

[ReasoningDecision](CoherenceFramework.CoMeta.ReasoningDecision.md 'CoherenceFramework\.CoMeta\.ReasoningDecision')

## Methods

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ConsiderObservations(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.BinaryCheck_,int)'></a>

### ReconfigurableReasoningAgent\.ConsiderObservations\(DecisionContext, IEnumerable&lt;BinaryCheck\>, int\) Method

Finds a conditional sequence of measurements for the current models and budget\.
Reconsider after each actual reading, model revision or change in availability\.

```csharp
public CoAgentLib.InquiryPolicy ConsiderObservations(CoAgentLib.DecisionContext context, System.Collections.Generic.IEnumerable<CoAgentLib.BinaryCheck> checks, int budget);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ConsiderObservations(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.BinaryCheck_,int).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ConsiderObservations(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.BinaryCheck_,int).checks'></a>

`checks` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[BinaryCheck](../CoAgentLib/CoAgentLib.BinaryCheck.md 'CoAgentLib\.BinaryCheck')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ConsiderObservations(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.BinaryCheck_,int).budget'></a>

`budget` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

**Returns**

[InquiryPolicy](../CoAgentLib/CoAgentLib.InquiryPolicy.md 'CoAgentLib\.InquiryPolicy')

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.EvaluateContext(CoAgentLib.DecisionContext)'></a>

### ReconfigurableReasoningAgent\.EvaluateContext\(DecisionContext\) Method

Evaluates the reasoning models to supply goal priorities and action exclusions\.

```csharp
protected override (System.Collections.Generic.IReadOnlyDictionary<string,double> Priorities,System.Collections.Generic.IEnumerable<string> Excluded) EvaluateContext(CoAgentLib.DecisionContext context);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.EvaluateContext(CoAgentLib.DecisionContext).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

The observations and beliefs at decision time\.

**Returns**

[&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[,](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.Preview(CoAgentLib.DecisionContext)'></a>

### ReconfigurableReasoningAgent\.Preview\(DecisionContext\) Method

Evaluates the installed models without changing the execution trace or starting a plan\.

```csharp
public (CoherenceFramework.CoMeta.ReasoningDecision Reasoning,CoAgentLib.ModelDecision Decision) Preview(CoAgentLib.DecisionContext context);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.Preview(CoAgentLib.DecisionContext).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

**Returns**

[&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[ReasoningDecision](CoherenceFramework.CoMeta.ReasoningDecision.md 'CoherenceFramework\.CoMeta\.ReasoningDecision')[,](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[ModelDecision](../CoAgentLib/CoAgentLib.ModelDecision.md 'CoAgentLib\.ModelDecision')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ReplaceReasoning(string,string)'></a>

### ReconfigurableReasoningAgent\.ReplaceReasoning\(string, string\) Method

Validate all supplied documents and their bindings before publishing either revision\.

```csharp
public void ReplaceReasoning(string? exCoPath=null, string? ddCoPath=null);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ReplaceReasoning(string,string).exCoPath'></a>

`exCoPath` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ReplaceReasoning(string,string).ddCoPath'></a>

`ddCoPath` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ResetDecisionCycle()'></a>

### ReconfigurableReasoningAgent\.ResetDecisionCycle\(\) Method

Resets the decision cycle and clears the last reasoning\. The installed models are kept\.

```csharp
protected override void ResetDecisionCycle();
```

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ValidateBindings(CoAgentLib.ReconfigurableDeCoAgent.ModelIds)'></a>

### ReconfigurableReasoningAgent\.ValidateBindings\(ModelIds\) Method

Checks that the installed reasoning models still refer to known goals and actions\.

```csharp
protected override void ValidateBindings(CoAgentLib.ReconfigurableDeCoAgent.ModelIds candidate);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.ValidateBindings(CoAgentLib.ReconfigurableDeCoAgent.ModelIds).candidate'></a>

`candidate` [ModelIds](../CoAgentLib/CoAgentLib.ReconfigurableDeCoAgent.ModelIds.md 'CoAgentLib\.ReconfigurableDeCoAgent\.ModelIds')

The IDs of the DeCo model to be installed\.
