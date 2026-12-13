---
Modified: 2026-12-13
---

# 5. Runtime reconfiguration

[Set up ManualLab](../coagentlib.md#set-up-the-console-project). A survey vessel already knows how to patrol, take a sample and read a probe. Suppose its mission changes from routine coverage to investigating pollution. Keep the executable operations fixed and change what makes them useful.

## Bind a new mission

The field **Registered plan ID (optional)** stores `ProposedPlan` on a DeCo action. Use the trimmed registry key, or leave the field blank to use the action ID. The display name can change independently. Keep the same IDs across files when other models refer to them.

[![Runtime-investigate in CoMeta with Measure turbidity bound to the inspect operation](../images/cometa-runtime.png)](../images/cometa-runtime.png)

*CoMeta can evaluate an action even if the application has no implementation. The runtime checks every binding before it installs a document.*

```csharp
using CogAgentLib;

const string folder = "CaseStudies/Usv.Experiments/RuntimeChange";
var vessel = new Survey();
foreach (var id in new[] { "patrol", "sample", "inspect" })
    vessel.Plans.Add(id, new Operation(id));

int tick = 0;
foreach (var model in new[] { "patrol", "investigate", "shared" })
{
    vessel.ReplaceModel($"{folder}/{model}.cometa");
    vessel.Step(TimeSpan.FromSeconds(tick++));
    var decision = vessel.LastDecision!;
    Console.WriteLine($"r{decision.Revision} {model} -> {decision.Selected?.PlanId}");
}

try
{
    vessel.ReplaceModel("Docs/Samples/AnCo/AnCo-RelayTransfer.cometa");
}
catch (InvalidDataException e)
{
    Console.WriteLine($"Kept r{vessel.ModelRevision}. {e.Message}");
}

sealed class Survey : ReconfigurableDeCoAgent
{
    public override void Run(Envi world) => World = world;
}

sealed class Operation(string id) : IPlan
{
    public string Name { get; set; } = id;
    public bool IsEnabled { get; set; } = true;
    public bool Execute()
    {
        Console.WriteLine($"Executing {Name}");
        return true;
    }
}
```

| Revision | Model change | Selected plan |
| --- | --- | --- |
| 1 | Patrol has the higher priority | `patrol` |
| 2 | A new pollution goal favors measuring turbidity | `inspect` |
| 3 | Taking a sample also supports the new goal | `sample` |

The last load fails because the document is AnCo. Revision 3 stays installed. The shared model uses an additional ordinary action-to-goal link. A [joint support group](../cometa-editor.md#model-joint-support) has different semantics.

### What replacement guarantees

- `ReplaceModel(path)` and `ReplaceModel(stream)` check the network kind, unit IDs, action bindings, link endpoints and priorities, then perform a trial evaluation and validate cross-model bindings. Catch file access errors separately from invalid documents.
- A successful replacement increments `ModelRevision` and requests a decision. It neither watches a directory nor interrupts an active plan. At the next eligible step, disabled operations are excluded before solving.
- Inspect `LastDecision.Revision` to see which revision produced a choice. Actions are ranked by descending activation, then by ordinal action ID. `Selected` is the first accepted action, or `null` when none qualifies.
- A new goal or action can reuse an existing implementation. A genuinely new physical operation needs code and registration. Preserve a known-good file if you want to restore an earlier policy. Loading it again creates a new revision.

## Revise two reasoning models

Use the same four observed facts throughout the next listing. Evidence of runoff can raise the importance of investigation. Sampling also requires proof that the station has been identified. The original proof requires a tag, which the vessel cannot read. A replacement deduction lets a shore fix and a marker jointly establish the station.

```csharp
using CogAgentLib;
using CoherenceFramework.CoMeta;

const string folder = "CaseStudies/Usv.Experiments/ModelRevision";
var agent = new Investigator(TaskPreconditionRule.Load($"{folder}/requirements.json"));
foreach (var id in new[] { "patrol", "sample", "inspect" })
    agent.Plans[id] = new TrialPlan(id);
var time = TimeSpan.Zero;
foreach (var id in new[] { "turbid", "conductivity", "shore", "marker" })
    agent.WorldModel.RecordObservation(new(new(id, id), time, true, [id]));
var context = agent.WorldModel.CreateDecisionContext(time);
agent.ReplaceModel($"{folder}/Mission-DeCo.cometa");
agent.ReplaceReasoning($"{folder}/Water-ExCo.cometa", $"{folder}/Station-DdCo.cometa");
Inspect();
agent.ReplaceReasoning(exCoPath: $"{folder}/Runoff-ExCo.cometa");
Inspect();
agent.ReplaceReasoning(ddCoPath: $"{folder}/Survey-DdCo.cometa");
Inspect();
agent.Step(time);
Console.WriteLine($"Started {agent.ActivePlanId}");

void Inspect()
{
    var (reasoning, decision) = agent.Preview(context);
    Console.WriteLine($"Ex {reasoning.ExCoRevision}, Dd {reasoning.DdCoRevision} " +
        $"{reasoning.Adopted ?? "none"} / {reasoning.Checks.Single().Status} " +
        $"-> {decision.Selected?.PlanId}");
}

sealed class Investigator(IEnumerable<TaskPreconditionRule> rules)
    : ReconfigurableReasoningAgent(rules, 0.05, 0.95)
{
    public override void Run(Envi world) => World = world;
}

sealed class TrialPlan(string id) : IPlan
{
    public string Name { get; set; } = id;
    public bool IsEnabled { get; set; } = true;
    public bool Execute() => true;
}
```

The previews select **patrol → patrol → sample**. Adopting `runoff` changes the priority, but the sample still lacks its required proof and patrol retains the lead. The new deduction supplies it. Only the final `Step` starts a plan.

Load the mission before the reasoning models. The first `ReplaceReasoning` needs both files. Later calls can update either or both. The agent checks the hypothesis-to-goal and requirement-to-action bindings before accepting supplied revisions. Here `0.05` is the adoption margin and `0.95` is the priority used for a linked adopted hypothesis.

**Diagnostic check.** Log `LastReasoning` together with `LastDecision`. Record all three revisions, the adopted hypothesis, the evidence for each requirement, candidate scores and the chosen plan. A preview uses the supplied context without replacing the execution record. Keep the registry and model versions stable during each comparison.

[Try the edits in CoMeta](../cometa-editor.md#change-a-running-usv-mission) · [Next · Feedback and learning](feedback.md)
