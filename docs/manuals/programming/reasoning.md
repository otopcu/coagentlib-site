---
Modified: 2026-12-13
---

# 3. Seven coherence types

[Set up ManualLab](../coagentlib.md#set-up-the-console-project). Pick a capability by the question your agent has to answer. The application decides which results become observations, beliefs, priorities or candidate actions. You can use one capability without running the other six.

| Question | Capability | Result and next use |
| --- | --- | --- |
| Which readings refer to one object? | [PeCo · perceptual](../cometa-editor.md#model-and-run-peco) | A match, ambiguity or lack of a match. Supply location evidence only when warranted. |
| What could account for a slowdown? | [ExCo · explanatory](../cometa-editor.md#model-and-run-exco) | Hypothesis activations. Apply an adoption rule before asserting a belief. |
| Do the premises support this conclusion? | [DdCo · deductive](../cometa-editor.md#model-and-run-ddco) | Proposition assessments. Check mandatory premises separately when deciding eligibility. |
| Which actions support the current goals? | [DeCo · deliberative](../cometa-editor.md#run-deco) | Goal and action decisions. Bind accepted actions to executable plans. |
| Has a similar relation occurred before? | [AnCo · analogical](../cometa-editor.md#compare-plan-selection-with-anco) | Role mappings and proposals. Evaluate the proposed explanation and action. |
| Which categories fit together? | [CoCo · conceptual](../cometa-editor.md#compare-plan-selection-with-coco) | Accepted and undetermined concepts. Defer classification when evidence ties. |
| How should the consequences of delay change urgency? | [EmCo · emotional](../cometa-editor.md#compare-plan-selection-with-emco) | Valences and adjusted goal priorities. Re-evaluate DeCo for this decision. |

## Inspect perception, explanation and deduction

Use three independent networks to see the evidence each consumes. The camera has two close candidates. In the second network, a flow measurement helps distinguish two possible causes of a slowdown. In the third, a sensor-health check and a range check jointly support a distance reading.

```csharp
using CogAgentLib;
using CoherenceFramework.CoMeta;

var camera = CoMetaModelDocument.Load(
    "CaseStudies/Usv.Patrol/Models/AmbiguousCamera.cometa");
Console.WriteLine(PeCoNetworkRunner.Run(camera).Association.Status);

var diagnosis = CoMetaModelDocument.Load(
    "CaseStudies/Usv.ExcoDeco/Models/USV-ExCo.cometa");
var measured = new Dictionary<string, double> { ["slowdown"] = 1, ["flow"] = 1 };
foreach (var result in new ExCoCapability().Explain(diagnosis, measured)
    .Where(r => r.Unit.Kind == UnitKind.Hypothesis))
    Console.WriteLine($"{result.Unit.Id} {result.Activation:F4}");

var distance = CoMetaModelDocument.Load(
    "Docs/Samples/DdCo/Docking-Distance-Validation.cometa");
var inputs = distance.Units
    .Where(u => u.Kind == UnitKind.Proposition && u.Activation.HasValue)
    .ToDictionary(u => u.Id, u => u.Activation.GetValueOrDefault());
var model = DdCoNetworkRunner.Map(distance);
foreach (var result in new DdCoCapability().Assess(model, inputs))
    Console.WriteLine($"{result.Proposition.Statement} {result.Accepted}");
```

Look for `Ambiguous`, stronger support for `current` than `fault`, and acceptance of `Valid distance`. The explicit evidence dictionary **replaces** authored ExCo strengths. Omit `flow` and repeat. A missing motor reading supplies no evidence. Calling `Explain(diagnosis)` uses the file's observation activations.

[![The ambiguous camera network has two competing candidates with equal activation](../images/cometa-run-peco.png)](../images/cometa-run-peco.png)

*PeCo separates the quality of a candidate from the margin over the runner-up. [Replay the decision](deliberation.md#trace-a-percept-to-a-plan) to see what happens downstream.*

For DdCo, assign signed support in `[-1, 1]` by proposition ID. Unspecified propositions receive zero independent input. DdCo uses a **strict** threshold comparison. A high activation alone does not establish that every premise is present.

## Transfer a case and classify a contact

The relay case has two interchangeable sensor roles. Count mappings and distinct proposals separately to avoid dispatching the same response twice. Then inspect a separate classification where two compatible concepts can both be accepted.

```csharp
using CoherenceFramework.CoMeta;

var cases = CoMetaModelDocument.Load("Docs/Samples/AnCo/AnCo-RelayTransfer.cometa");
var mappings = AnCoNetworkRunner.Run(cases);
var proposals = mappings.Select(m => (m.Entity, m.Explanation, m.Plan)).Distinct();
Console.WriteLine($"{mappings.Count} mappings, {proposals.Count()} proposal(s)");
foreach (var p in proposals) Console.WriteLine($"{p.Entity} / {p.Explanation} / {p.Plan}");

var contact = CoMetaModelDocument.Load("Docs/Samples/CoCo/CoCo-SurveyCraft.cometa");
var concepts = CoCoNetworkRunner.Run(contact);
Console.WriteLine($"Accepted = {string.Join(", ", concepts.Accepted)}");
Console.WriteLine($"Undetermined = {string.Join(", ", concepts.Undetermined)}");
Console.WriteLine($"Score = {concepts.Score:F2}");
```

Expect two mappings and one proposal. A transfer can introduce a candidate that was absent from the initial decision. Check that current evidence supports the mapped failure and that the host implements the proposed response. In CoCo the joint score is `0.45`. Survey craft benefits from its association with Vessel. An undetermined concept should stay unknown in the next decision context.

## Compare the same decision with and without EmCo

In the patrol scenario the vessel is due to continue its patrol. It also needs to clarify possible distress. Hold the available actions, observations and ordinary goal rules fixed. Only the appraisal changes between the two evaluations.

```csharp
using CogAgentLib;
using CoherenceFramework.CoMeta;

var appraisal = CoMetaModelDocument.Load("Docs/Samples/EmCo/EmCo-PatrolAppraisal.cometa");
var patrol = CoMetaModelDocument.Load("CaseStudies/Usv.Patrol/Models/Patrol-DeCo.cometa");
var world = new WorldModel();
var now = TimeSpan.Zero;
foreach (var id in new[] { "drift", "coverage-due" })
    world.RecordObservation(new Observation(new Proposition(id, id), now, true, [id]));
world.RecordApplicability(new("move-to-point", PlanApplicabilityStatus.Undetermined, now, []));

GoalPriorityRule[] rules =
[
    new("clarify-distress", [new(DecisionFactSource.Observation, "drift",
        DecisionFactValue.True)], 0.45, 0.1),
    new("maintain-patrol", [new(DecisionFactSource.Observation, "coverage-due",
        DecisionFactValue.True)], 1, 0.25)
];
var pair = EmCoDeCoRunner.Compare(appraisal, patrol,
    world.CreateDecisionContext(now), rules, []);
var goal = pair.Goals.Single();
Console.WriteLine($"{goal.Goal.Id} {goal.OriginalPriority:F2} -> {goal.AdjustedPriority:F2}");
Console.WriteLine($"{pair.OriginalPlan?.Unit.Id} -> {pair.AdjustedPlan?.Unit.Id}");
```

Expect `clarify-distress 0.45 -> 1.00` and `continue-patrol -> observe-here`. The appraisal raises the priority of clarification. The location is still uncertain, so movement remains unavailable. The original DeCo file keeps its saved values.

[![The CoMeta comparison shows the two goal priorities and different selected patrol actions](../images/cometa-emco-deco.png)](../images/cometa-emco-deco.png)

*To inspect a single appraisal, call `EmCoNetworkRunner.Run(appraisal)` and read `Valences` and `GoalPriorities`. For the comparison, match the appraisal's goal ID to exactly one DeCo goal.*

[Next · From evidence to a plan](deliberation.md)
