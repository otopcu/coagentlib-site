---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# EmCoDeCoRunner Class

Evaluates the same DeCo decision before and after supplying EmCo's computed goal priorities\.

```csharp
public static class EmCoDeCoRunner
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → EmCoDeCoRunner

## Methods

<a name='CoherenceFramework.CoMeta.EmCoDeCoRunner.Compare(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.INetwork)'></a>

### EmCoDeCoRunner\.Compare\(INetwork, INetwork\) Method

Compares the networks without observations or additional rules\.

```csharp
public static CoherenceFramework.CoMeta.EmCoDeCoComparison Compare(CoherenceFramework.CoMeta.INetwork emCo, CoherenceFramework.CoMeta.INetwork deCo);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.EmCoDeCoRunner.Compare(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.INetwork).emCo'></a>

`emCo` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The EmCo network\.

<a name='CoherenceFramework.CoMeta.EmCoDeCoRunner.Compare(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.INetwork).deCo'></a>

`deCo` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The DeCo network\.

**Returns**

[EmCoDeCoComparison](CoherenceFramework.CoMeta.EmCoDeCoComparison.md 'CoherenceFramework\.CoMeta\.EmCoDeCoComparison')

<a name='CoherenceFramework.CoMeta.EmCoDeCoRunner.Compare(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_)'></a>

### EmCoDeCoRunner\.Compare\(INetwork, INetwork, DecisionContext, IEnumerable&lt;GoalPriorityRule\>, IEnumerable&lt;TaskEffectRule\>\) Method

Compares the networks in a decision context\.

```csharp
public static CoherenceFramework.CoMeta.EmCoDeCoComparison Compare(CoherenceFramework.CoMeta.INetwork emCo, CoherenceFramework.CoMeta.INetwork deCo, CoAgentLib.DecisionContext context, System.Collections.Generic.IEnumerable<CoAgentLib.GoalPriorityRule> rules, System.Collections.Generic.IEnumerable<CoAgentLib.TaskEffectRule> effects);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.EmCoDeCoRunner.Compare(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_).emCo'></a>

`emCo` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The EmCo network\.

<a name='CoherenceFramework.CoMeta.EmCoDeCoRunner.Compare(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_).deCo'></a>

`deCo` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The DeCo network\.

<a name='CoherenceFramework.CoMeta.EmCoDeCoRunner.Compare(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

The observations and beliefs at decision time\.

<a name='CoherenceFramework.CoMeta.EmCoDeCoRunner.Compare(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_).rules'></a>

`rules` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[GoalPriorityRule](../DecoAgent/CoAgentLib.GoalPriorityRule.md 'CoAgentLib\.GoalPriorityRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The DeCo goal priority rules\.

<a name='CoherenceFramework.CoMeta.EmCoDeCoRunner.Compare(CoherenceFramework.CoMeta.INetwork,CoherenceFramework.CoMeta.INetwork,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.GoalPriorityRule_,System.Collections.Generic.IEnumerable_CoAgentLib.TaskEffectRule_).effects'></a>

`effects` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TaskEffectRule](../DecoAgent/CoAgentLib.TaskEffectRule.md 'CoAgentLib\.TaskEffectRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The DeCo task effect rules\.

**Returns**

[EmCoDeCoComparison](CoherenceFramework.CoMeta.EmCoDeCoComparison.md 'CoherenceFramework\.CoMeta\.EmCoDeCoComparison')
