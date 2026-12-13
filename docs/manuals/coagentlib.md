---
Modified: 2026-12-13
---

# CoAgentLib Programmer’s Manual

Build an agent that decides whether to collect a water sample. Then follow the same decision through a changing world, a new mission model and a check on the outcome. The examples use an unmanned surface vessel (USV) in simulation.

## Set up the console project

Use a **CoherenceFramework source checkout** with the models, project references and bundled solver. The public documentation repository contains the manual and screenshots. The commands below require the development tree, including `src`, `Docs/Samples` and `CaseStudies`. You can [follow the same decision in CoMeta](cometa-editor.md#author-a-usv-water-sampling-model) from the screenshots without building anything.

Run the PowerShell commands from the source root. Use a stable .NET 11 SDK compatible with `global.json`. Start in a fresh `artifacts/ManualLab` directory. The first reference covers the first two chapters. The rest let you run every console listing in the book, including the patrol comparison.

```powershell
dotnet --version
dotnet new console --framework net11.0 -o artifacts/ManualLab --no-restore
$lab = 'artifacts/ManualLab/ManualLab.csproj'
dotnet add $lab reference src/CoAgent/CoAgent.csproj
dotnet add $lab reference src/CoMeta/Capabilities/CoMeta.Capabilities.csproj
dotnet add $lab reference src/PecoAgent/PecoAgent.csproj
dotnet add $lab reference src/CbmlAgent/CbmlAgent.csproj
dotnet add $lab reference CaseStudies/Usv.Patrol/Usv.Patrol.CaseStudy.csproj
dotnet restore $lab
```

If you only need the first two chapters, stop adding references after `CoAgent.csproj` and run the restore command. Use `CogAgentLib` for the agent API and `CoherenceFramework.CoMeta` for model types. The entry assembly is `CoAgentLib.dll`. Each **C# listing** in this manual is a complete, separate `Program.cs`. Replace the file in `artifacts/ManualLab` each time. Keep the console template's implicit usings enabled. Run from the source root so relative model paths resolve correctly.

```powershell
dotnet run --project artifacts/ManualLab/ManualLab.csproj -c Release
```

## Inspect the decision

Open **WaterSampling** in CoMeta. The goal is to measure water quality. The action supports it with degree `1`. The special unit supplies the goal priority. Run DeCo once at threshold `0.1` and again at `0.9`. The action activation stays near `0.2874`.

[![WaterSampling in CoMeta with Collect water sample accepted at 0.1](images/cometa-water-sampling.png)](images/cometa-water-sampling.png)

*Read the action node and its score. The goal has its own result. Only the action is bound to the sampler.*

## Execute an enabled plan

This program reads the same document, validates its binding and tries both thresholds in memory. Each trial uses an empty bottle. The application chooses how to interpret the plan's Boolean result.

```csharp
using CogAgentLib;
using CoherenceFramework.CoMeta;
using System.Globalization;

CultureInfo.CurrentCulture = CultureInfo.InvariantCulture;
var file = args.Length == 0 ? "Docs/Samples/DeCo/WaterSampling.cometa" : args[0];
var network = CoMetaModelDocument.Load(file);
if (network.Kind != NetworkKind.DeCo)
    throw new InvalidDataException($"Expected DeCo, got {network.Kind}.");

var actions = network.Units.Where(u => u.Kind == UnitKind.Action
    && u.Name == "Collect water sample").ToArray();
if (actions.Length != 1)
    throw new InvalidDataException($"Expected one sampling action, found {actions.Length}.");

var solver = new DeCoCapability();
foreach (var threshold in new[] { 0.1, 0.9 })
{
    network.AcceptanceThreshold = threshold;
    var decision = solver.Deliberate(network)
        .Single(d => ReferenceEquals(d.Unit, actions[0]));
    var plan = new SamplePlan { IsEnabled = decision.Accepted };
    bool? result = plan.IsEnabled ? plan.Execute() : null;
    Console.WriteLine($"{threshold:F1}  {decision.Activation:F4}  " +
        $"{decision.Accepted}  {result?.ToString() ?? "skipped"}  {plan.Samples}");
}

sealed class SamplePlan : IPlan
{
    public string Name { get; set; } = "Collect water sample";
    public bool IsEnabled { get; set; }
    public int Samples { get; private set; }

    public bool Execute()
    {
        if (Samples > 0) return false;
        Samples++;
        return true;
    }
}
```

## Check the outcome

Read the columns in order from left to right. They show the threshold, action activation, acceptance, return value and sample count.

```text
0.1  0.2874  True  True  1
0.9  0.2874  False  skipped  0
```

DeCo accepts a unit when its finite activation is **greater than or equal to** the threshold. Several units can pass. Filter the returned units before dispatch. This example resolves an exact action name once, then matches the returned unit by object identity. [Live model replacement](programming/revision.md) uses stable identifiers.

| Situation | What the caller knows | What to do |
| --- | --- | --- |
| Disabled | No call was made | Record a skip. Here `null` represents it. |
| Enabled, `true` | This plan filled the bottle | Read `Samples` to check the effect. |
| Enabled, `false` | This bottle was already full | Interpret the plan's documented result before retrying. |
| Missing or duplicate action | The application cannot bind the model | Report the model error before running a plan. |

`ExecuteActivePlans()` runs each enabled registered plan and discards the return value. Use it when the environment records the effects. If you need the Boolean, invoke the plan once under your own guard as above. A second call could repeat the effect.

To test **your saved threshold** without the two overrides, run the complete USV sample and substitute your own file path. It binds the same action, registers an `IPlan` and records the effect in the simulated environment.

```powershell
dotnet run --project Samples/UsvAgent/UsvAgent.Sample.csproj -c Release -- --model Docs/Samples/DeCo/WaterSampling.cometa
$LASTEXITCODE
```

The bundled file yields `Simulated water sample collected: True.` and exit code `0`. A valid high-threshold rejection gives `False` and code `1`. An input error gives code `2`. These are the sample application's conventions.

## Where to go next

| Chapter | What you will build or check |
| --- | --- |
| [2 · The agent cycle](programming/runtime.md) | Start one plan, wait for completion and withdraw stale evidence. |
| [3 · Seven coherence types](programming/reasoning.md) | Inspect what each capability produces and what another capability can consume. |
| [4 · From evidence to a plan](programming/deliberation.md) | Trace perception, preconditions, priorities, effects and deadlines. |
| [5 · Runtime reconfiguration](programming/revision.md) | Change the mission and its reasoning models while preserving valid bindings. |
| [6 · Feedback and learning](programming/feedback.md) | Check an outcome, request missing evidence and update estimates from verified experience. |
| [7 · Application integration](programming/integration.md) | Import a task, persist a model and connect coordinates, a UI or federation. |
| [CoMeta Editor guide](cometa-editor.md) | Draw and run the models, compare decisions and inspect failure cases. |
