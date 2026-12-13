---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskTimingPolicy Class

One\-step scheduling for tasks competing for a single, non\-preemptive execution slot\.

```csharp
public static class TaskTimingPolicy
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskTimingPolicy

## Methods

<a name='CoAgentLib.TaskTimingPolicy.Evaluate(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IReadOnlyDictionary_string,double_)'></a>

### TaskTimingPolicy\.Evaluate\(DecisionContext, IEnumerable&lt;TaskTiming\>, IReadOnlyDictionary&lt;string,double\>\) Method

Only a unique, still attainable deadline at risk changes the priorities of timed goals\.

```csharp
public static System.Collections.Generic.IReadOnlyList<CoAgentLib.TaskTimeEvaluation> Evaluate(CoAgentLib.DecisionContext context, System.Collections.Generic.IEnumerable<CoAgentLib.TaskTiming> timings, System.Collections.Generic.IReadOnlyDictionary<string,double> priorities);
```

**Parameters**

<a name='CoAgentLib.TaskTimingPolicy.Evaluate(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IReadOnlyDictionary_string,double_).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.TaskTimingPolicy.Evaluate(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IReadOnlyDictionary_string,double_).timings'></a>

`timings` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TaskTiming](CoAgentLib.TaskTiming.md 'CoAgentLib\.TaskTiming')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.TaskTimingPolicy.Evaluate(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.TaskTiming_,System.Collections.Generic.IReadOnlyDictionary_string,double_).priorities'></a>

`priorities` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[TaskTimeEvaluation](CoAgentLib.TaskTimeEvaluation.md 'CoAgentLib\.TaskTimeEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
