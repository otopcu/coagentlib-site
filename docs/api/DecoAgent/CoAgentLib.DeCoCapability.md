---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DeCoCapability Class

Provides deliberative coherence for a CoMeta network\.

```csharp
public sealed class DeCoCapability
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DeCoCapability

## Methods

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork)'></a>

### DeCoCapability\.Deliberate\(INetwork\) Method

Evaluates the goals and actions of a network with its configured acceptance threshold\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.DeCoDecision> Deliberate(CoherenceFramework.CoMeta.INetwork model);
```

**Parameters**

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The DeCo network to evaluate\.

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[DeCoDecision](CoAgentLib.DeCoDecision.md 'CoAgentLib\.DeCoDecision')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')<br>
The final activation and acceptance decision for each goal or action\.

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_)'></a>

### DeCoCapability\.Deliberate\(INetwork, DecisionContext, IEnumerable&lt;GoalPriorityRule\>\) Method

Evaluates a DeCo network using goal priorities derived from the decision context\.

```csharp
public CoAgentLib.DeCoDeliberation Deliberate(CoherenceFramework.CoMeta.INetwork model, CoAgentLib.DecisionContext context, System.Collections.Generic.IEnumerable<CoAgentLib.GoalPriorityRule> rules);
```

**Parameters**

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_).rules'></a>

`rules` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[GoalPriorityRule](CoAgentLib.GoalPriorityRule.md 'CoAgentLib\.GoalPriorityRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

**Returns**

[DeCoDeliberation](CoAgentLib.DeCoDeliberation.md 'CoAgentLib\.DeCoDeliberation')

## Remarks
Effective priorities apply only to this run\. The authored model retains its saved values\.

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_)'></a>

### DeCoCapability\.Deliberate\(INetwork, DecisionContext, IEnumerable&lt;GoalPriorityRule\>, IEnumerable&lt;TaskEffectRule\>\) Method

Evaluates a DeCo network with contextual priorities and expected task effects\.

```csharp
public CoAgentLib.DeCoDeliberation Deliberate(CoherenceFramework.CoMeta.INetwork model, CoAgentLib.DecisionContext context, System.Collections.Generic.IEnumerable<CoAgentLib.GoalPriorityRule> rules, System.Collections.Generic.IEnumerable<CoAgentLib.TaskEffectRule> taskEffects);
```

**Parameters**

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_).rules'></a>

`rules` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[GoalPriorityRule](CoAgentLib.GoalPriorityRule.md 'CoAgentLib\.GoalPriorityRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_).taskEffects'></a>

`taskEffects` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TaskEffectRule](CoAgentLib.TaskEffectRule.md 'CoAgentLib\.TaskEffectRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

**Returns**

[DeCoDeliberation](CoAgentLib.DeCoDeliberation.md 'CoAgentLib\.DeCoDeliberation')

## Remarks
Priorities, link degrees, and task applicability apply to the runtime network for this run\.

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_)'></a>

### DeCoCapability\.Deliberate\(INetwork, DecisionContext, IEnumerable&lt;GoalPriorityRule\>, IEnumerable&lt;TaskEffectRule\>, IReadOnlyDictionary&lt;string,double\>\) Method

Applies explicit priorities by goal ID after evaluating contextual rules for this decision\.

```csharp
public CoAgentLib.DeCoDeliberation Deliberate(CoherenceFramework.CoMeta.INetwork model, CoAgentLib.DecisionContext context, System.Collections.Generic.IEnumerable<CoAgentLib.GoalPriorityRule> rules, System.Collections.Generic.IEnumerable<CoAgentLib.TaskEffectRule> taskEffects, System.Collections.Generic.IReadOnlyDictionary<string,double> priorityOverrides);
```

**Parameters**

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_).rules'></a>

`rules` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[GoalPriorityRule](CoAgentLib.GoalPriorityRule.md 'CoAgentLib\.GoalPriorityRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_).taskEffects'></a>

`taskEffects` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TaskEffectRule](CoAgentLib.TaskEffectRule.md 'CoAgentLib\.TaskEffectRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_).priorityOverrides'></a>

`priorityOverrides` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

**Returns**

[DeCoDeliberation](CoAgentLib.DeCoDeliberation.md 'CoAgentLib\.DeCoDeliberation')

## Remarks
A direct priority takes precedence for its goal and has no rule conditions\. Other goals,
task effects, applicability and the saved network retain their usual semantics\.

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_)'></a>

### DeCoCapability\.Deliberate\(INetwork, DecisionContext, IEnumerable&lt;GoalPriorityRule\>, IEnumerable&lt;TaskEffectRule\>, IReadOnlyDictionary&lt;string,double\>, IEnumerable&lt;TaskTiming\>\) Method

Applies task timing after contextual and explicit priorities, before solving the network\.

```csharp
public CoAgentLib.DeCoDeliberation Deliberate(CoherenceFramework.CoMeta.INetwork model, CoAgentLib.DecisionContext context, System.Collections.Generic.IEnumerable<CoAgentLib.GoalPriorityRule> rules, System.Collections.Generic.IEnumerable<CoAgentLib.TaskEffectRule> taskEffects, System.Collections.Generic.IReadOnlyDictionary<string,double> priorityOverrides, System.Collections.Generic.IEnumerable<CoAgentLib.TaskTiming> timings);
```

**Parameters**

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_).rules'></a>

`rules` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[GoalPriorityRule](CoAgentLib.GoalPriorityRule.md 'CoAgentLib\.GoalPriorityRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_).taskEffects'></a>

`taskEffects` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TaskEffectRule](CoAgentLib.TaskEffectRule.md 'CoAgentLib\.TaskEffectRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_).priorityOverrides'></a>

`priorityOverrides` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_).timings'></a>

`timings` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TaskTiming](CoAgentLib.TaskTiming.md 'CoAgentLib\.TaskTiming')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

**Returns**

[DeCoDeliberation](CoAgentLib.DeCoDeliberation.md 'CoAgentLib\.DeCoDeliberation')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IEnumerable_string_)'></a>

### DeCoCapability\.Deliberate\(INetwork, DecisionContext, IEnumerable&lt;GoalPriorityRule\>, IEnumerable&lt;TaskEffectRule\>, IReadOnlyDictionary&lt;string,double\>, IEnumerable&lt;TaskTiming\>, IEnumerable&lt;string\>\) Method

Excludes unavailable action IDs before solving, without modifying the decision context\.

```csharp
public CoAgentLib.DeCoDeliberation Deliberate(CoherenceFramework.CoMeta.INetwork model, CoAgentLib.DecisionContext context, System.Collections.Generic.IEnumerable<CoAgentLib.GoalPriorityRule> rules, System.Collections.Generic.IEnumerable<CoAgentLib.TaskEffectRule> taskEffects, System.Collections.Generic.IReadOnlyDictionary<string,double> priorityOverrides, System.Collections.Generic.IEnumerable<CoAgentLib.TaskTiming> timings, System.Collections.Generic.IEnumerable<string> excludedActions);
```

**Parameters**

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IEnumerable_string_).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IEnumerable_string_).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IEnumerable_string_).rules'></a>

`rules` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[GoalPriorityRule](CoAgentLib.GoalPriorityRule.md 'CoAgentLib\.GoalPriorityRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IEnumerable_string_).taskEffects'></a>

`taskEffects` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TaskEffectRule](CoAgentLib.TaskEffectRule.md 'CoAgentLib\.TaskEffectRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IEnumerable_string_).priorityOverrides'></a>

`priorityOverrides` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IEnumerable_string_).timings'></a>

`timings` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TaskTiming](CoAgentLib.TaskTiming.md 'CoAgentLib\.TaskTiming')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.DeCoCapability.Deliberate(CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_,System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IEnumerable_string_).excludedActions'></a>

`excludedActions` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

**Returns**

[DeCoDeliberation](CoAgentLib.DeCoDeliberation.md 'CoAgentLib\.DeCoDeliberation')
