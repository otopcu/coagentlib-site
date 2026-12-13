---
Modified: 2026-12-13
---

# 2. The agent cycle

[Set up ManualLab](../coagentlib.md#set-up-the-console-project) before running either listing. In the first chapter the caller ran a plan directly. In a time-stepped simulation, the host supplies the clock and the agent decides when to start its next plan.

## Start a plan once

A vessel needs two seconds to sample. It receives a request to take a second sample while its bottle is still filling. Use `Step` to advance the executive. Keep the start time in the agent so repeated ticks never restart the sampler.

```csharp
using CogAgentLib;

var vessel = new Vessel();
vessel.Run(new Station());

sealed class Station : Envi { }

sealed class Vessel : CoAgent
{
    private TimeSpan finish;

    public override void Run(Envi world)
    {
        ResetDecisionCycle();
        World = world;
        Plans["fill"] = new FillBottle();
        for (int second = 0; second <= 4; second++)
        {
            if (second == 0 || second == 1) RequestDecision();
            Step(TimeSpan.FromSeconds(second));
            Console.WriteLine($"{second}  {ActivePlanId ?? "idle"}");
        }
    }

    protected override string? SelectPlan(TimeSpan now) =>
        Plans["fill"].IsEnabled ? "fill" : null;

    protected override void StartPlan(string id, IPlan plan, TimeSpan now)
    {
        finish = now + TimeSpan.FromSeconds(2);
        base.StartPlan(id, plan, now);
    }

    protected override bool IsPlanComplete(string id, TimeSpan now) => now >= finish;

    protected override void OnPlanCompleted(string id, TimeSpan now) =>
        Console.WriteLine($"completed at {now.TotalSeconds}");
}

sealed class FillBottle : IPlan
{
    public string Name { get; set; } = "Fill bottle";
    public bool IsEnabled { get; set; } = true;
    public bool Execute()
    {
        Console.WriteLine("started");
        return true;
    }
}
```

Expect two starts, at seconds **0** and **2**, and two completions, at **2** and **4**. At second 1 the request remains pending. At second 2 the first plan finishes before the second starts. At second 4 the agent becomes idle.

### What each step does

1. Reject a backward clock. Expire observations and call `UpdateWorldModel(now)`.
2. Check the running plan with `IsPlanComplete`. When complete, clear its identifier and call `OnPlanCompleted`. The default reports completion on the next step.
3. When idle with a pending request, call `SelectPlan`. Return the **dictionary key** or `null`. Returning `null` consumes the request. Call `RequestDecision()` again when evidence changes. Repeated requests coalesce.
4. Start one enabled plan. An unregistered key or disabled selection raises `InvalidOperationException`. The default `StartPlan` calls `Execute()` once and ignores its Boolean. Override it if you need to record the return value.

`ResetDecisionCycle()` clears the clock, active plan tracking, pending request and world model. It keeps the plan registry. Arrange cancellation of any real asynchronous work in the host before resetting a session.

## Make evidence expire

A percept has a unique reading ID. An observation is an interpreted claim keyed by proposition ID. A belief is a judgment that can depend on one or more observations. Capture a `DecisionContext` to keep a consistent view of observations, beliefs and applicability for one decision.

```csharp
using CogAgentLib;

var memory = new WorldModel();
var t = TimeSpan.Zero;
var fix = new Proposition("fix", "Station coordinates agree.");
var ready = new Proposition("ready", "Sampling can start.");
memory.RecordObservation(new Observation(fix, t, true, ["gps-7"])
    { ExpiresAt = TimeSpan.FromSeconds(3) });
memory.SupportBelief("navigation", ready, true, t, "fix");
var first = memory.CreateDecisionContext(t);

memory.SupportBelief("review", ready, false, t, "fix");
Console.WriteLine(memory.CreateDecisionContext(t).Beliefs.ContainsKey("ready"));
memory.WithdrawSupport("review", "ready");
Console.WriteLine(memory.CreateDecisionContext(t).Beliefs["ready"].Holds);

var later = TimeSpan.FromSeconds(3);
memory.ExpireObservations(later);
Console.WriteLine(memory.CreateDecisionContext(later).Beliefs.ContainsKey("ready"));
Console.WriteLine(first.Beliefs["ready"].Holds);
```

The output is `False, True, False, True`. The two sources initially disagree. Withdrawing a dissenting source restores the supported judgment. At expiry the remaining support disappears. The earlier snapshot still records the decision's original grounds.

| Input | API and handling |
| --- | --- |
| Sensor reading | Derive a record from `Percept`. `Observe` returns `false` for a duplicate ID. Interpret new readings in your agent and request a decision explicitly. |
| Updated claim | `RecordObservation` rejects older readings. Replacing a reading's time, value or evidence invalidates its dependent supports. Use `WithdrawObservation` for a correction without a replacement. |
| Derived judgment | Use `SupportBelief` with a source and current observation IDs. `SetBelief` replaces tracked support with an explicit belief. Its owner must revise or withdraw it. |
| Solver output | `RecordAssessment` stores an assessment by model and proposition. Choose a policy for promoting an assessment into a belief. |
| Plan precondition | `RecordApplicability` records the task, status, time and grounds. Reassess required checks on the decision clock. |

**Recovery exercise.** Replace the fix with a contrary observation at second 1. Check that `ready` disappears. Recompute the judgment, refresh task applicability, take a new snapshot and request a decision. Expiry alone never starts a replacement plan.

[Next · Seven coherence types](reasoning.md)
