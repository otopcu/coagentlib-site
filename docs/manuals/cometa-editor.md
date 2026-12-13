---
Modified: 2026-12-13
description: Model a water-sampling decision in CoMeta, inspect the action and compare two thresholds.
---

# Model a decision in CoMeta

A survey vessel has one goal, **Measure water quality**. Its plan can **Collect water sample**. The network represents why that action matters. The agent application supplies the behavior that runs when the action is accepted.

## Open the model

CoMeta Editor runs locally in a browser. If you already have the .NET 11 solution, start the editor from its root with the following command.

```powershell
dotnet run --project src/CoMeta/Editor/CoMeta.Editor.csproj
```

Open the local address printed by the host. Choose **WaterSampling** from **Samples** to inspect the finished network. To follow the example without the editor, [compare the recorded decisions](../examples/water-sampling.md).

## Build the network

To recreate the model, select **New DeCo**. Add each unit, set its name in **Properties** and select **Apply changes**.

| Unit | Name | Role |
| --- | --- | --- |
| Special | Sampling priority | Supplies the priority signal. Set **Activation** to `1`. |
| Goal | Measure water quality | Represents what the mission is trying to achieve. |
| Action | Collect water sample | Identifies the executable plan in this example. |

Use **Connect units** to draw two links.

1. Draw a **GoalExcitation** link from **Sampling priority** to **Measure water quality**.
2. Draw an **Excitatory** link from **Collect water sample** to **Measure water quality**. Set **Degree** to `1` and apply the change.

The sample application expects exactly one action named `Collect water sample`. Keep that name when saving the model.

## Compare two thresholds

1. Set **DeCo acceptance threshold** to `0.1`. Move focus out of the field and click **Run DeCo**. The action should be accepted with activation near `0.287`.
2. Select **Save .cometa** and keep the first model.
3. Change only the threshold to `0.9`, leave the field and click **Run DeCo** again. The activation stays the same, but the action is rejected. Save the second version under a different name.

The editor evaluates the network. To see how the application acts on the decision, continue to [Programming with CoAgentLib](coagentlib.md).
