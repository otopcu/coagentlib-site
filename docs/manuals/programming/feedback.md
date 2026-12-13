---
Modified: 2026-12-13
---

# 6. Feedback and learning

[Set up ManualLab](../coagentlib.md#set-up-the-console-project). A plan can start successfully while its expected effect fails to appear. Treat execution, evidence of the effect and later verification of a prediction as separate events.

## Check the effect of a plan

For a simulated pump, expect a level of 10 within a tolerance of 0.5 at the end of a three-second observation window. The first reading predates the effect. The next two are in the window. The final reading arrives too late.

```csharp
using CogAgentLib;

TimeSpan S(int t) => TimeSpan.FromSeconds(t);
var expected = new PlanExpectation("fill", S(1), S(3), 10, 0.5);
Level[] samples = [new("old", S(1), 10), new("a", S(2), 10),
                   new("b", S(4), 8), new("late", S(5), 10)];
Console.WriteLine(expected.Assess(S(3), samples, p => p.Value) is null);
var result = expected.Assess(S(5), samples, p => p.Value)!;
Console.WriteLine($"{result.Outcome} {result.EvidenceId} {result.MeasuredValue}");
Console.WriteLine(expected.Assess(S(4), samples.Take(1), p => p.Value)!.Outcome);

sealed record Level(string Id, TimeSpan ObservedAt, double Value)
    : Percept(Id, ObservedAt);
```

Expect `True`, `Failed b 8` and `Unknown`. Before the deadline the assessment is pending. At or after the deadline the latest finite measurement in `(StartedAt, Deadline]` decides the outcome. A reading of 9.5 would count as `Achieved`. With no usable measurement, seek evidence before inferring failure.

## Decide whether to ask another question

Suppose either a weather report or a station check costs one unit, and only station identity affects the decision. Pass a side-effect-free selector. The inquiry planner will invoke it repeatedly on hypothetical snapshots.

```csharp
using CogAgentLib;

var context = new WorldModel().CreateDecisionContext(TimeSpan.Zero);
BinaryCheck[] checks =
[
    new("weather", new("clear", "The sky is clear."), 1),
    new("verify-site", new("site", "The station is confirmed."), 1)
];
string Select(DecisionContext c) =>
    c.Observations.TryGetValue("site", out var fact) && fact.Holds ? "sample" : "wait";

foreach (int budget in new[] { 0, 1 })
{
    var choice = DecisionInquiry.Plan(context, checks, budget, Select);
    Console.WriteLine($"{budget} {choice.Check?.Id ?? "stop"} " +
        $"{choice.ExpectedAgreement:F2}");
}
Console.WriteLine(context.Observations.Count);
```

Expect `stop` with agreement `0.50` and `verify-site` with `1.00`. The original snapshot still has zero observations. Agreement compares the plan with the choice under complete answers, weighting the possible binary completions equally. It measures decision stability under that assumption.

- Supply up to six unresolved binary checks with distinct IDs, distinct claims and positive costs. Use `IfTrue` and `IfFalse` to inspect the next branch. Obtain actual evidence before acting.
- `ConsiderObservations` on a [reconfigurable reasoning agent](revision.md#revise-two-reasoning-models) evaluates the model-based choice. `ActivePerception.Choose` is useful when your objective is to resolve as many distinct pending questions per unit cost as possible.
- On receiving a correction, replace or withdraw its observation, refresh dependent claims and preconditions, and request a fresh decision. Define separately how the host handles an operation already in progress.

## Learn from independent references

Record the prediction, features, model version and operation **before** the independent result arrives. This small example deliberately concentrates errors in turbid conditions.

```csharp
using CogAgentLib;

var log = new ExperienceMemory();
for (int i = 0; i < 4; i++)
    log.Record($"visit-{i}", true, [i < 2 ? "turbid" : "clear"], "r3", "sample");
Console.WriteLine($"Verified = {log.Reliability.Count}");
foreach (int i in new[] { 3, 0, 2, 1 })
    log.Verify($"visit-{i}", reference: i >= 2);
var counts = log.Reliability;
Console.WriteLine($"{counts.Correct} correct, {counts.Wrong} wrong, {counts.PosteriorMean:F2}");
foreach (var pattern in log.FindErrorPatterns(2, 0.75, 0.5))
    Console.WriteLine($"{string.Join(" + ", pattern.Premises)} / errors {pattern.Inside.Wrong}");

var windows = new ExperienceWindows();
windows.Record(true, ["turbid"], "r3", "sample");
int window = windows.Seal();
windows.Record(false, ["clear"], "r4", "inspect");
var previous = windows.Receive(window, new Dictionary<int, bool> { [0] = false });
Console.WriteLine(previous.Snapshot().Single().ModelVersion);
```

The initial count is zero. Two correct and two wrong predictions give `(2 + 1) / (4 + 2) = 0.50` with the uniform prior. The candidate condition `turbid` contains both errors. Each candidate is a single feature or a pair. The minimum support applies both inside and outside it. Treat this tiny example as a way to inspect the API. Test any proposed change on separate observations.

`ExperienceMemory` accepts a unique ID once and one verification per ID, in any order. `ExperienceWindows` seals a batch before a version change and consumes replies in sealed order. Use zero-based visit indices within each window. An empty reply closes an unaudited window. Here the late label belongs to `r3` even though the agent has moved to `r4`.

## Validate an updated persistence estimate

If support for a claim persists, the agent may be able to defer an additional check. Estimate continuation separately for each context and age, then monitor verified outcomes. In this example all eight new episodes end after the first window.

```csharp
using CogAgentLib;

var history = new PersistenceMemory();
for (int i = 0; i < 8; i++)
    history.Record($"old-{i}", "station", [true, true]);
var initial = history.Estimate("station", age: 1);
var monitor = new PersistenceMonitor(MonitoringPolicy.Guarded, initial);
for (int i = 0; i < 8; i++)
{
    var forecast = monitor.Predict();
    if (forecast.RequireConfirmation) Console.WriteLine("confirm");
    var result = monitor.Observe(forecast, persisted: false, final: i == 7);
    if (result != null)
        Console.WriteLine($"{result.Event} {result.Installed.Probability:F3}");
}
```

The initial estimate is `0.900`. The first four outcomes trigger `Alarm`. The next four require confirmation and independently validate the candidate. `Approve` installs `0.167`. A history that ends while still supported has no observed transition at its final age.

Call `Predict` before each outcome and pass the same forecast to `Observe`. The monitor returns a result only at the end of a four-episode block. Use `final` only at a full boundary. `Guarded` asks the caller to confirm during review. The caller must arrange that measurement.

### Decide what may change

For two checking policies, `BudgetedAudit.Compare` takes predicted values, each policy's check choices, a permutation of visit indices, an audit budget and a callback for independent labels. Inspect `Requested` and `Switch`. Its bounds describe the sampled comparison. They do not establish a population confidence interval.

Keep verified records outside the agent if they must survive restart. These memory objects are session-local. A monitor approval updates an estimate. Changing an authored model is a separate application decision. Evaluate a candidate on held-out cases, review the change and use the [validated replacement API](revision.md#what-replacement-guarantees) if it meets your criteria.

[Next · Application integration](integration.md)
