---
Modified: 2026-12-14
---

[API reference](../index.md) / [DdcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskPreconditionEvaluator Class

Checks mandatory task requirements against current evidence and declared deductions\.

```csharp
public static class TaskPreconditionEvaluator
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskPreconditionEvaluator

## Methods

<a name='CoAgentLib.TaskPreconditionEvaluator.Evaluate(CoAgentLib.DdCoModel,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.TaskPreconditionRule_)'></a>

### TaskPreconditionEvaluator\.Evaluate\(DdCoModel, DecisionContext, IEnumerable&lt;TaskPreconditionRule\>\) Method

Evaluates each task's required propositions and retains the evidence used\.

```csharp
public static System.Collections.Generic.IReadOnlyList<CoAgentLib.PlanApplicability> Evaluate(CoAgentLib.DdCoModel model, CoAgentLib.DecisionContext context, System.Collections.Generic.IEnumerable<CoAgentLib.TaskPreconditionRule> rules);
```

**Parameters**

<a name='CoAgentLib.TaskPreconditionEvaluator.Evaluate(CoAgentLib.DdCoModel,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.TaskPreconditionRule_).model'></a>

`model` [DdCoModel](CoAgentLib.DdCoModel.md 'CoAgentLib\.DdCoModel')

<a name='CoAgentLib.TaskPreconditionEvaluator.Evaluate(CoAgentLib.DdCoModel,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.TaskPreconditionRule_).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.TaskPreconditionEvaluator.Evaluate(CoAgentLib.DdCoModel,CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.TaskPreconditionRule_).rules'></a>

`rules` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[TaskPreconditionRule](CoAgentLib.TaskPreconditionRule.md 'CoAgentLib\.TaskPreconditionRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[PlanApplicability](../Agent/CoAgentLib.PlanApplicability.md 'CoAgentLib\.PlanApplicability')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

## Remarks
Evidence must already be current for the supplied decision context\.
