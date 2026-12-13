---
Modified: 2026-12-13
description: Read a DeCo decision in .NET, enable a plan and check its result.
---

# Programming with CoAgentLib

A decision and its effect are two different observations. In the water-sampling example, DeCo decides whether to accept an action. The agent enables a plan, and the simulated environment records whether the plan collected a sample.

## Inspect the decision

The following C# fragment assumes a .NET 11 application with the CoMeta model and DeCo libraries available. Supply the path of the [saved model](cometa-editor.md) as the first argument.

```csharp
using System;
using CoherenceFramework.CoMeta;
using CogAgentLib;

var network = CoMetaModelDocument.Load(args[0]);
var deCo = new DeCoCapability();
foreach (var decision in deCo.Deliberate(network))
{
    Console.WriteLine($"{decision.Unit.Name}  {decision.Activation:F3}  {decision.Accepted}");
}
```

Find the unique action named `Collect water sample`. Bind the plan to the result for that action. Treat a missing or duplicate binding as a model error. A rejected decision is a valid result.

## Execute an enabled plan

For a caller that handles each result directly, use a plan with an explicit return-value contract. In this illustration the caller receives an `IPlan` named `plan` and the matching `decision`.

```csharp
plan.IsEnabled = decision.Accepted;
if (plan.IsEnabled)
{
    bool result = plan.Execute();
    Console.WriteLine($"Plan returned {result}");
}
else
{
    Console.WriteLine("Plan disabled");
}
```

Read the Boolean according to the plan's contract. For example, a heating plan can return `false` because the room is already warm. A skipped plan returns no value because the caller never invoked it.

The default `ExecuteActivePlans()` loop calls each enabled plan once and discards each Boolean. Choose that loop when the plan records its effects in the environment. Avoid executing the same plan a second time just to inspect its return value.

## Check the outcome

The vessel example checks whether a sample was actually recorded. Its console reports that observation separately from action activation. See the [two run results](../examples/water-sampling.md#read-the-results).
