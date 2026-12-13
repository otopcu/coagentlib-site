---
Modified: 2026-12-13
---

# 4. From evidence to a plan

[Set up ManualLab](../coagentlib.md#set-up-the-console-project). A plan can disappear because a premise is missing, lose support because an expected effect changes, or remain available and score below the threshold. These cases call for different fixes.

## Trace a percept to a plan

Hold the patrol world and observations constant. Change only the separation required between the two best camera matches. This example uses the `Usv.Patrol.CaseStudy` project from the setup commands.

```csharp
using System;
using System.Linq;
using CoherenceFramework.CoMeta;
using CogAgentLib;
using Usv.Patrol;
using Usv.Patrol.Simulation;

const string models = "CaseStudies/Usv.Patrol/Models";
var model = CoMetaModelDocument.Load($"{models}/AmbiguousCamera.cometa");
model.MaximumVelocityDifference = 20;

foreach (double margin in new[] { 0.15, 0.04 })
{
    model.WinnerMargin = margin;
    var agent = new UsvAgent(models, PeCoNetworkRunner.ReadSettings(model));
    agent.Run(new UsvSimulationWorld(PatrolScenario.AmbiguousCamera));

    var frame = agent.Frames.Single(frame => frame.Context.SimulationTime == TimeSpan.FromSeconds(2));
    Console.WriteLine($"{frame.CameraAssociation?.Status} / " +
        $"{frame.Context.Applicability["move-to-point"].Status} / {frame.LastDecision?.SelectedTask}");
}
```

| Winner margin | Association | Movement | Selected task |
| --- | --- | --- | --- |
| 0.15 | Ambiguous | Undetermined | `observe-here` |
| 0.04 | Matched | Applicable | `move-to-point` |

PeCo supplies evidence for position. DdCo checks both `position-confirmed` and `point-reachable`. DeCo ranks the eligible actions. ExCo can support the need for clarification in either case. A higher priority for clarification cannot supply missing position evidence.

To repeat the comparison visually, follow [Compare the USV patrol](../cometa-editor.md#compare-the-usv-patrol-with-edited-peco-thresholds). The editor also lets you vary the cue limits.

## Check mandatory premises

The application must evaluate its required checks. A task without a recorded check is unrestricted by the applicability filter. For a task **with** a check, DeCo requires `Applicable` at the exact decision time. Record the result before taking the snapshot used by DeCo.

```csharp
using CogAgentLib;
using CoherenceFramework.CoMeta;

const string folder = "CaseStudies/Usv.Patrol/Models";
var model = DdCoNetworkRunner.Map(CoMetaModelDocument.Load($"{folder}/Patrol-DdCo.cometa"));
var requirements = TaskPreconditionRule.Load($"{folder}/Patrol-Preconditions.json");
var patrol = CoMetaModelDocument.Load($"{folder}/Patrol-DeCo.cometa");
var memory = new WorldModel();
var t = TimeSpan.Zero;
foreach (var id in new[] { "point-reachable", "position-confirmed" })
{
    memory.RecordObservation(new(new(id, id), t, true, [id]));
    var checks = TaskPreconditionEvaluator.Evaluate(model,
        memory.CreateDecisionContext(t), requirements);
    foreach (var check in checks) memory.RecordApplicability(check);
    var run = new DeCoCapability().Deliberate(patrol, memory.CreateDecisionContext(t), []);
    bool present = run.Decisions.Any(d => d.Unit.Id == "move-to-point");
    Console.WriteLine($"{checks.Single().Status} / candidate = {present}");
}
```

You should see `Undetermined / candidate = False` and then `Applicable / candidate = True`. In this isolated test the caller injects claims directly. The patrol agent derives them. Check `EvidenceIds` to explain a result and distinguish a missing premise from contrary evidence. Membership in the candidate set still leaves the score to be computed.

## Deliberate with world model context

Here the goal is to explain a slowdown. The rule assigns a high priority while there is a slowdown and its explanation is **unknown**. Explicitly recording a negative belief would change the rule match.

```csharp
using System;
using CoherenceFramework.CoMeta;
using CogAgentLib;

const string modelDirectory = "CaseStudies/Usv.ExcoDeco/Models";
var model = CoMetaModelDocument.Load($"{modelDirectory}/USV-DeCo.cometa");
var priorities = GoalPriorityRule.Load($"{modelDirectory}/USV-Priorities.json");
var effects = TaskEffectRule.Load($"{modelDirectory}/USV-TaskEffects.json");

var time = TimeSpan.FromSeconds(1);
var worldModel = new WorldModel();
worldModel.RecordObservation(new Observation(
    new Proposition("slowdown", "The vessel is below its reference speed."), time, true, []));

var deCo = new DeCoCapability();
var before = deCo.Deliberate(model, worldModel.CreateDecisionContext(time), priorities, effects);
Console.WriteLine(before.GoalPriorities["clarify"].Priority); // 1

time = TimeSpan.FromSeconds(3);
worldModel.SetBelief(new Belief(
    new Proposition("slowdown-explained", "The slowdown has a supported explanation."), time, true, []));
var after = deCo.Deliberate(model, worldModel.CreateDecisionContext(time), priorities, effects);
Console.WriteLine(after.GoalPriorities["clarify"].Priority); // 0
```

The first call gives `1` and the second `0`. The caller supplies a belief to isolate the rule. For a live diagnostic agent, use current ExCo results, an adoption policy and [tracked belief support](runtime.md#make-evidence-expire).

| Inspect | Interpretation |
| --- | --- |
| `GoalPriorities` | Effective values and condition results for evaluated goals. Unmodified goals may still use their file values. |
| `TaskLinks` | Effective task-to-goal degrees and the effect conditions that matched. Check the link direction and IDs. |
| `Timings` | Remaining time, estimated finish, slack, urgency and effective priority per eligible timed task. |
| `Decisions` | Final activations and acceptance of the units present in this run. |

[![CoMeta decision context showing an opposing current, evaluated priority and matching task effects](../images/cometa-context.png)](../images/cometa-context.png)

*The editor's Opposing current profile supplies more facts than the two-line test. It also changes the expected effect of drift compensation. Inspect the conditions before comparing scores.*

## Add a deadline

Suppose observation takes three seconds and must finish by second four. Continuing the patrol takes two seconds. Doing that first would leave only two seconds for observation. Try the timing overload with the two task IDs and their primary goals.

```csharp
using CogAgentLib;
using CoherenceFramework.CoMeta;

var patrol = CoMetaModelDocument.Load("CaseStudies/Usv.Patrol/Models/Patrol-DeCo.cometa");
var context = new WorldModel().CreateDecisionContext(TimeSpan.Zero);
var priorities = new Dictionary<string, double>
{
    ["clarify-distress"] = 0.4, ["maintain-patrol"] = 1
};
TimeSpan S(int seconds) => TimeSpan.FromSeconds(seconds);
TaskTiming[] timings =
[
    new("observe-here", "clarify-distress", S(4), S(3)),
    new("continue-patrol", "maintain-patrol", S(12), S(2))
];
var run = new DeCoCapability().Deliberate(patrol, context, [], [],
    priorities, timings, ["move-to-point"]);
foreach (var t in run.Timings)
    Console.WriteLine($"{t.Input.TaskId} slack={t.Slack.TotalSeconds} " +
        $"urgent={t.Urgent} priority={t.EffectivePriority:F2}");
```

Observation has one second of slack and gets priority `0.70`. Patrol has ten and gets `0.50`. Timing is applied after contextual rules and explicit priorities. Supply distinct task IDs and distinct primary goal IDs with positive durations. A deadline is an absolute simulation time.

An eligible task is urgent if it has nonnegative slack, has a competitor and no other eligible task fits into its slack. When exactly one task is urgent, the policy uses `(priority + 1) / 2` for that task and `priority / 2` for its competitors. Otherwise it preserves the base priorities. A missed deadline alone does not remove an action. Pass exclusions explicitly and omit those actions from the timing inputs if they should have no influence on urgency.

## Debug a surprising choice

1. Log the snapshot time, model revision and proposition IDs. Distinguish unknown facts from negative ones.
2. Inspect preconditions and exclusions first. A missing action has no activation to interpret.
3. Inspect priority rules, per-run overrides, timing and task effects. Compare the [joint support contributions](../cometa-editor.md#model-joint-support) with the ordinary link weights.
4. Check acceptance, the application's tie-breaking policy and the actual plan binding. Finally verify the environment effect.

[Next · Runtime reconfiguration](revision.md)
