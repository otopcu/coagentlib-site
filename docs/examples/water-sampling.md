---
Modified: 2026-12-14
title: Water sampling
description: Compare two recorded CoAgentLib decisions by changing only the DeCo acceptance threshold.
---

# Should the vessel collect a sample?

[Install the local SDK and editor](../installation.md) to work with your own models.

A simulated uncrewed surface vessel has a goal of measuring water quality. Its model connects the action **Collect water sample** to that goal. Deliberative coherence (DeCo) gives the action an activation value. The application enables the sampling plan when the action is accepted.

## Change the threshold

Select **0.1** and **0.9** below. The blue bar shows the action activation. The vertical mark shows the selected threshold. These are two recorded .NET runs with the same network and inputs.


--8<-- "includes/decision.html"


## Read the results

| Threshold | Activation | Decision | Simulated sample | Exit code |
| --- | --- | --- | --- | --- |
| 0.1 | 0.287 | Accepted | Collected | 0 |
| 0.9 | 0.287 | Rejected | None | 1 |

The action is accepted when its activation is at least the threshold. In the second run, the action still supports the goal. It falls short of the higher threshold, so the plan never starts. The action's displayed activation is rounded to three decimal places.

The exit codes belong to this example application. Code `1` indicates a valid decision that left the plan disabled. Code `2` signals a problem with the arguments or model. Neither is a return value from `IPlan.Execute()`.

## Follow the decision

1. Open the [CoMeta Editor test version](https://cometa-editor.onrender.com/){target="_blank" rel="noopener noreferrer"}. Choose **Samples → WaterSampling** and select **Run DeCo**. Follow the [illustrated steps](../manuals/cometa-editor.md#compare-two-thresholds) to change the threshold and run the model again.
2. [Trace the decision in .NET](../manuals/coagentlib.md) to see where the plan is enabled.
3. Look for the sample record in the simulated environment. Acceptance alone cannot tell you whether an effect occurred.

The comparison illustrates a single model change. It cannot establish which threshold would be appropriate for a real mission.
