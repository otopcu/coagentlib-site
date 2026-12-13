---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ReconfigurableDeCoAgent Class

Runs a replaceable DeCo policy over plans supplied by the application\.

```csharp
public abstract class ReconfigurableDeCoAgent : CoAgentLib.CoAgent, CoAgentLib.IDeCoAgent
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [ViewModelBase](../Agent/CoAgentLib.Helpers.ViewModelBase.md 'CoAgentLib\.Helpers\.ViewModelBase') → [Agent](../Agent/CoAgentLib.Agent.md 'CoAgentLib\.Agent') → [CoAgent](CoAgentLib.CoAgent.md 'CoAgentLib\.CoAgent') → ReconfigurableDeCoAgent

Implements [IDeCoAgent](../DecoAgent/CoAgentLib.IDeCoAgent.md 'CoAgentLib\.IDeCoAgent')

## Remarks
Register plans before loading\. Call ReplaceModel and Step serially on the simulation thread\.
Replacement requests a decision but never interrupts the active plan or clears the World Model\.

## Properties

<a name='CoAgentLib.ReconfigurableDeCoAgent.CurrentIds'></a>

### ReconfigurableDeCoAgent\.CurrentIds Property

The IDs of the installed model, or null before the first load\.

```csharp
protected CoAgentLib.ReconfigurableDeCoAgent.ModelIds? CurrentIds { protected get; }
```

**Property Value**

[ModelIds](CoAgentLib.ReconfigurableDeCoAgent.ModelIds.md 'CoAgentLib\.ReconfigurableDeCoAgent\.ModelIds')

<a name='CoAgentLib.ReconfigurableDeCoAgent.CurrentPolicy'></a>

### ReconfigurableDeCoAgent\.CurrentPolicy Property

The installed policy\. Throws if no policy is loaded\.

```csharp
protected CoAgentLib.ReconfigurableDeCoAgent.Policy CurrentPolicy { protected get; }
```

**Property Value**

[Policy](CoAgentLib.ReconfigurableDeCoAgent.Policy.md 'CoAgentLib\.ReconfigurableDeCoAgent\.Policy')

<a name='CoAgentLib.ReconfigurableDeCoAgent.DeCo'></a>

### ReconfigurableDeCoAgent\.DeCo Property

The capability that evaluates DeCo models\.

```csharp
public CoAgentLib.DeCoCapability DeCo { get; }
```

Implements [DeCo](../DecoAgent/CoAgentLib.IDeCoAgent.md#CoAgentLib.IDeCoAgent.DeCo 'CoAgentLib\.IDeCoAgent\.DeCo')

**Property Value**

[DeCoCapability](../DecoAgent/CoAgentLib.DeCoCapability.md 'CoAgentLib\.DeCoCapability')

<a name='CoAgentLib.ReconfigurableDeCoAgent.LastDecision'></a>

### ReconfigurableDeCoAgent\.LastDecision Property

The latest decision made during a step, or null if there is none\.

```csharp
public CoAgentLib.ModelDecision? LastDecision { get; }
```

**Property Value**

[ModelDecision](CoAgentLib.ModelDecision.md 'CoAgentLib\.ModelDecision')

<a name='CoAgentLib.ReconfigurableDeCoAgent.ModelRevision'></a>

### ReconfigurableDeCoAgent\.ModelRevision Property

The installed DeCo revision, or 0 before the first load\.

```csharp
public int ModelRevision { get; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

## Methods

<a name='CoAgentLib.ReconfigurableDeCoAgent.EvaluateContext(CoAgentLib.DecisionContext)'></a>

### ReconfigurableDeCoAgent\.EvaluateContext\(DecisionContext\) Method

Supply goal priorities and additional action exclusions for this decision only\.

```csharp
protected virtual (System.Collections.Generic.IReadOnlyDictionary<string,double> Priorities,System.Collections.Generic.IEnumerable<string> Excluded) EvaluateContext(CoAgentLib.DecisionContext context);
```

**Parameters**

<a name='CoAgentLib.ReconfigurableDeCoAgent.EvaluateContext(CoAgentLib.DecisionContext).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

**Returns**

[&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[,](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')[System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.valuetuple 'System\.ValueTuple')

<a name='CoAgentLib.ReconfigurableDeCoAgent.InstallPolicy(CoAgentLib.ReconfigurableDeCoAgent.Policy)'></a>

### ReconfigurableDeCoAgent\.InstallPolicy\(Policy\) Method

Installs a validated policy as a new revision and requests a decision\.

```csharp
protected void InstallPolicy(CoAgentLib.ReconfigurableDeCoAgent.Policy candidate);
```

**Parameters**

<a name='CoAgentLib.ReconfigurableDeCoAgent.InstallPolicy(CoAgentLib.ReconfigurableDeCoAgent.Policy).candidate'></a>

`candidate` [Policy](CoAgentLib.ReconfigurableDeCoAgent.Policy.md 'CoAgentLib\.ReconfigurableDeCoAgent\.Policy')

The policy to install\. Its plans must be registered\.

<a name='CoAgentLib.ReconfigurableDeCoAgent.IsBlocked(string)'></a>

### ReconfigurableDeCoAgent\.IsBlocked\(string\) Method

Returns true to exclude a registered plan from selection\. By default no plan is blocked\.

```csharp
protected virtual bool IsBlocked(string planId);
```

**Parameters**

<a name='CoAgentLib.ReconfigurableDeCoAgent.IsBlocked(string).planId'></a>

`planId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The plan key\.

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.ReconfigurableDeCoAgent.OnIndividualModelChanged()'></a>

### ReconfigurableDeCoAgent\.OnIndividualModelChanged\(\) Method

Called after a single model is replaced\.

```csharp
protected virtual void OnIndividualModelChanged();
```

<a name='CoAgentLib.ReconfigurableDeCoAgent.RankActions(CoAgentLib.DecisionContext,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_string_)'></a>

### ReconfigurableDeCoAgent\.RankActions\(DecisionContext, IReadOnlyDictionary&lt;string,double\>, IEnumerable&lt;string\>\) Method

Scores a snapshot without starting a plan or replacing the previous execution record\.

```csharp
protected CoAgentLib.ModelDecision RankActions(CoAgentLib.DecisionContext context, System.Collections.Generic.IReadOnlyDictionary<string,double> priorities, System.Collections.Generic.IEnumerable<string> excluded);
```

**Parameters**

<a name='CoAgentLib.ReconfigurableDeCoAgent.RankActions(CoAgentLib.DecisionContext,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_string_).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.ReconfigurableDeCoAgent.RankActions(CoAgentLib.DecisionContext,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_string_).priorities'></a>

`priorities` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.ReconfigurableDeCoAgent.RankActions(CoAgentLib.DecisionContext,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_string_).excluded'></a>

`excluded` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

**Returns**

[ModelDecision](CoAgentLib.ModelDecision.md 'CoAgentLib\.ModelDecision')

<a name='CoAgentLib.ReconfigurableDeCoAgent.ReplaceModel(string)'></a>

### ReconfigurableDeCoAgent\.ReplaceModel\(string\) Method

Loads a saved CoMeta document\. A failed load leaves the current policy in place\.

```csharp
public void ReplaceModel(string path);
```

**Parameters**

<a name='CoAgentLib.ReconfigurableDeCoAgent.ReplaceModel(string).path'></a>

`path` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.ReconfigurableDeCoAgent.ReplaceModel(System.IO.Stream)'></a>

### ReconfigurableDeCoAgent\.ReplaceModel\(Stream\) Method

Validates a private snapshot before installing it\. The caller owns the stream\.

```csharp
public void ReplaceModel(System.IO.Stream document);
```

**Parameters**

<a name='CoAgentLib.ReconfigurableDeCoAgent.ReplaceModel(System.IO.Stream).document'></a>

`document` [System\.IO\.Stream](https://learn.microsoft.com/en-us/dotnet/api/system.io.stream 'System\.IO\.Stream')

<a name='CoAgentLib.ReconfigurableDeCoAgent.ResetDecisionCycle()'></a>

### ReconfigurableDeCoAgent\.ResetDecisionCycle\(\) Method

Resets the decision cycle and clears the last decision\. The installed model is kept\.

```csharp
protected override void ResetDecisionCycle();
```

<a name='CoAgentLib.ReconfigurableDeCoAgent.SelectPlan(System.TimeSpan)'></a>

### ReconfigurableDeCoAgent\.SelectPlan\(TimeSpan\) Method

Ranks the actions of the installed model and returns the selected plan key\.

```csharp
protected override string? SelectPlan(System.TimeSpan simulationTime);
```

**Parameters**

<a name='CoAgentLib.ReconfigurableDeCoAgent.SelectPlan(System.TimeSpan).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The time of the decision\.

**Returns**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')<br>
The plan key, or null if no action was accepted or no model is loaded\.

<a name='CoAgentLib.ReconfigurableDeCoAgent.ValidateBindings(CoAgentLib.ReconfigurableDeCoAgent.ModelIds)'></a>

### ReconfigurableDeCoAgent\.ValidateBindings\(ModelIds\) Method

Reject a candidate that would break a binding from another capability\.

```csharp
protected virtual void ValidateBindings(CoAgentLib.ReconfigurableDeCoAgent.ModelIds candidate);
```

**Parameters**

<a name='CoAgentLib.ReconfigurableDeCoAgent.ValidateBindings(CoAgentLib.ReconfigurableDeCoAgent.ModelIds).candidate'></a>

`candidate` [ModelIds](CoAgentLib.ReconfigurableDeCoAgent.ModelIds.md 'CoAgentLib\.ReconfigurableDeCoAgent\.ModelIds')
