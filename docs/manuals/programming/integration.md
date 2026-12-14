---
Modified: 2026-12-14
---

# 7. Application integration

[Set up ManualLab](../coagentlib.md#set-up-the-console-project). Start by testing file import and execution locally. Once the effects are visible, expose the same state to a view model or exchange observations with another agent.

## Import a C-BML Light task

The importer reads a small XML subset. For the bundled order in `Samples/UsvAgent/MeasureWater.xml`, the activity code and task ID form the goal name `MeasureWater1`.

```xml
<Order xmlns="urn:example:cbml">
  <Execution>
    <Tasks>
      <Task>
        <TaskID>1</TaskID>
        <ActivityCode>MeasureWater</ActivityCode>
      </Task>
    </Tasks>
  </Execution>
</Order>
```

The importer creates a goal, a special unit with zero activation and a goal-excitation link per task. Supply a priority and an executable action in the application. The following program adds both, writes an XMI network, reopens it and compares the sampling action's decision. Use the default order for the round trip. The program expects a single task.

```csharp
using CoAgentLib;
using CoherenceFramework.CbmlAgent;
using CoherenceFramework.CoMeta;

var path = args.Length == 0 ? "Samples/UsvAgent/MeasureWater.xml" : args[0];
try
{
    var model = new CbmlCapability().Import(path);
    var goals = model.Units.Where(u => u.Kind == UnitKind.Goal).ToArray();
    if (goals.Length != 1) throw new InvalidDataException("Expected one task.");
    model.Units.Single(u => u.Kind == UnitKind.Special).Activation = 1;
    var action = new Unit { Id = "collect", Name = "Collect", Kind = UnitKind.Action };
    model.Units.Add(action);
    model.Links.Add(new Link
    {
        Id = "support", Kind = LinkKind.Excitatory, Degree = 1,
        Source = action, Target = goals[0]
    });
    model.AcceptanceThreshold = 0.1;
    var solver = new DeCoCapability();
    var before = solver.Deliberate(model).Single(d => d.Unit.Id == "collect");
    const string output = "artifacts/ManualLab/sampling.xmi";
    DeCoModelManager.Save(model, output);
    var copy = DeCoModelManager.Load(output);
    var after = solver.Deliberate(copy).Single(d => d.Unit.Id == "collect");
    if (before.Accepted != after.Accepted ||
        Math.Abs(before.Activation - after.Activation) > 1e-8)
        throw new InvalidDataException("Decision changed after reload.");
    Console.WriteLine($"{goals[0].Name} {after.Accepted} {after.Activation:F4}");
}
catch (Exception error) when (error is InvalidDataException or IOException
    or UnauthorizedAccessException)
{
    Console.Error.WriteLine(error.Message);
    Environment.ExitCode = 2;
}
```

Expect `MeasureWater1 True 0.2874`. The generated `sampling.xmi` is replaced on each successful save. Match units by stable ID after reloading. The new objects have different references.

### Validate references and report errors

Each task needs nonempty `TaskID` and `ActivityCode` elements in the document namespace. IDs and generated goal names must be unique. To describe a relationship, insert the following element inside a second task. The target can be an ID or an unambiguous generated goal name in the same order.

```xml
<WhyLight>
  <SupportedTask>
    <SupportedTaskAction>1</SupportedTaskAction>
    <ActionFunctionalAssociationCategoryCode>ALT</ActionFunctionalAssociationCategoryCode>
  </SupportedTask>
</WhyLight>
```

`ALT` creates an inhibitory link. Other nonempty categories create excitatory links. The importer resolves references after creating the goals, so a reference may point forward. A reference that matches two different tasks by ID and name is ambiguous.

**Try an error.** Save a copy of the single-task order with the association inside its task and replace the reference with `missing`. Run the same program with `-- path/to/copy.xml` appended to the [run command](../coagentlib.md#set-up-the-console-project). Check the diagnostic for the unknown reference and exit code `2`. Malformed XML, prohibited DTDs and invalid task references are input errors. Keep the diagnostic and inner exception when reporting them.

| Data you need | API |
| --- | --- |
| Editor model and layout together | Save a `.cometa` document in CoMeta. Read the network with `CoMetaModelDocument.Load`. |
| Network only | Use `DeCoModelManager.Load` for a legacy `.decom` file or native `.xmi`. `Save` requires an `.xmi` destination and replaces it after successful serialization. |
| Failed load or serialization | Report `InvalidDataException` with the path and cause. Handle missing files, permissions and invalid extensions separately. Do not substitute an empty mission. |

## Convert a position and compute a course

Use latitude followed by longitude in degrees. Preserve the UTM zone and hemisphere with the easting and northing. This example uses two positions in the northern hemisphere.

```csharp
using System;
using CoAgentLib;

internal static class Program
{
    private static void Main()
    {
        double latitude = 39.92077;
        double longitude = 32.85411;

        var utm = new GeoUTMConverter();
        utm.ToUTM(latitude, longitude);
        Console.WriteLine($"UTM zone {utm.Zone}: {utm.X:F2} m E, {utm.Y:F2} m N");

        utm.ToLatLon(utm.X, utm.Y, (int)utm.Zone, utm.Hemi);
        Console.WriteLine($"Position: {utm.Latitude:F5}, {utm.Longitude:F5}");

        double destinationLatitude = 39.93340;
        double destinationLongitude = 32.85970;
        double bearing = GeoLib.ComputeTrueBearing(latitude, longitude, destinationLatitude, destinationLongitude);
        double distance = CDistanceCalculator.VincentyDistance(latitude, longitude, destinationLatitude, destinationLongitude);
        Console.WriteLine($"Initial true bearing {bearing:F1}°");
        Console.WriteLine(double.IsNaN(distance) ? "Vincenty distance did not converge." : $"Distance {distance:F1} m");
    }
}
```

Expect zone 36, a position close to the input, initial bearing `18.7°` and distance `1481.5 m`. Compute a bearing from the original positions. Coordinates expressed in different UTM zones cannot be subtracted directly. For near-antipodal inputs Vincenty's iteration may fail to converge. Propagate an unavailable distance explicitly instead of treating it as zero.

## Bind a plan to a command

A WPF button queries `CanExecute` to decide whether it should be enabled. When calling `Execute` from code, check `CanExecute` yourself. The action runs even if the predicate would return false. Call `NotifyCanExecuteChanged()` after changing the state that the predicate reads.

This small console test exercises the command and notification API without opening a window. The simulated operation reports its effect through the delegate. In a real monitor pass a function that runs the mission and checks the environment.

```csharp
using CoAgentLib.Helpers;

using var vm = new MonitorViewModel(() => true);
vm.PropertyChanged += (_, change) => Console.WriteLine($"{change.PropertyName} = {vm.Status}");
if (vm.RunPlan.CanExecute(null)) vm.RunPlan.Execute(null);

sealed class MonitorViewModel : ViewModelBase
{
    private bool busy;
    public string Status { get; private set; } = "Ready";
    public CRelayCommand RunPlan { get; }

    public MonitorViewModel(Func<bool> collected)
    {
        RunPlan = new CRelayCommand(_ => Run(collected), _ => !busy);
    }

    private void Run(Func<bool> collected)
    {
        if (busy) return;
        busy = true;
        RunPlan.NotifyCanExecuteChanged();
        try
        {
            Show("Running");
            Show(collected() ? "Completed" : "Skipped");
        }
        finally
        {
            busy = false;
            RunPlan.NotifyCanExecuteChanged();
        }
    }

    private void Show(string value)
    {
        Status = value;
        OnPropertyChanged(nameof(Status));
    }
}
```

Expect `Running` followed by `Completed`. Change the delegate to `() => false` for `Skipped`. In a WPF view, bind the button's `Command` to `RunPlan` and a text block's `Text` to `Status`. Raise property and command notifications on the UI thread.

The complete Windows sample adds asynchronous execution, failure details and the action activation. Its corresponding bindings are `RunPlanCommand`, `PlanStatus` and `PlanDetail`. Select **Run plan** to start the simulated mission.

```powershell
dotnet run --project Samples/UsvPlanMonitor/UsvPlanMonitor.Sample.csproj -c Release
```

![The WPF plan monitor reports Completed, a collected sample and DeCo activation 0.287](../images/usv-plan-monitor.png)

*The monitor displays the environmental effect and rounds activation to three places. The editor shows four places for the same decision.*

## Connect a federated agent

For an HLA application add `src/HlaAgent/HlaAgent.csproj` and its Fora dependencies. The host owns the client, connection, federation membership and disposal. The local water-sampling example can run without an RTI connection.

1. Derive from `CoherenceFramework.HlaAgent.HlaAgent`, pass the application-owned `IForaClient` to its constructor and override `Run(Envi)`. Use `Rti` for federation services.
2. Supply `FipaAclInteraction.LoadFom()` as a module when creating the federation. After joining, await `BindFipaAclAsync()`. Bind again after rejoining.
3. On the sender, await `PublishAsync()` before `SendAsync(message)`. On the receiver, await `SubscribeAsync()`. In the ambassador, call `Decode()` on the parameter map of a matching interaction.
4. Validate the report and record its source, time and evidence IDs. Run the local decision cycle. Keep a received request separate from permission to execute a plan.
5. Resign, disconnect and dispose the owned client on shutdown. The two-agent example is in `Samples/FipaAcl/FipaAcl.slnx` in the Fora checkout.

## Troubleshooting checklist

| Symptom | First check |
| --- | --- |
| Cannot resolve `CoAgentLib` | Check project references, target framework and namespace spelling. |
| Cannot load the solver | Verify the `CoLib.dll` reference in the DeCo project and its presence in the application output. |
| Model file missing | Run from the source root. Verify the case of each path segment on case-sensitive systems. |
| No selection | Compare [available actions, effective priorities and thresholds](deliberation.md#debug-a-surprising-choice). |
| New model appears to have no effect | Check the installed revision, active plan and pending request in [the replacement cycle](revision.md). |
| UI stays disabled | Clear the busy flag on both normal and exceptional exits and notify the command. |

[Return to the Programmer’s Manual](../coagentlib.md) · [Open the CoMeta Editor guide](../cometa-editor.md)
