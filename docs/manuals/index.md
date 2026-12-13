---
Modified: 2026-12-14
description: Choose a CoAgentLib guide by task.
---

# Manuals

[Install CoAgentLib](../installation.md) to run the local examples. Use the [API reference](../api/index.md) to look up a class or method.

Start with the [water-sampling example](../examples/water-sampling.md) to compare two decisions in your browser. It uses recorded results and needs no installation.

## Programmer’s Manual

Start with a single working agent. Each chapter includes complete C# programs, the output to check and a change you can try. The console examples use a CoherenceFramework development checkout with the .NET 11 SDK.

| Chapter | Question |
| --- | --- |
| [1 · Your first agent](coagentlib.md) | Did the vessel actually collect a sample? |
| [2 · The agent cycle](programming/runtime.md) | When can another plan start and what happens when evidence expires? |
| [3 · Seven coherence types](programming/reasoning.md) | What does each capability contribute to the decision? |
| [4 · From evidence to a plan](programming/deliberation.md) | How do missing facts, task effects and deadlines change the choice? |
| [5 · Runtime reconfiguration](programming/revision.md) | Can the agent accept a new mission while it is running? |
| [6 · Feedback and learning](programming/feedback.md) | How can the agent check a prediction and learn from later evidence? |
| [7 · Application integration](programming/integration.md) | How do I import an order, persist a model and show a result? |

## CoMeta Editor

[Follow the illustrated guide](cometa-editor.md) to build a model, edit the diagram, save a document and compare plans. Start with [water sampling](cometa-editor.md#author-a-usv-water-sampling-model), trace a [camera ambiguity](cometa-editor.md#compare-the-usv-patrol-with-edited-peco-thresholds) or [revise the models during a mission](cometa-editor.md#change-a-running-usv-mission).

[Try CoMeta Editor online (test version)](https://cometa-editor.onrender.com/){target="_blank" rel="noopener noreferrer"} with a built-in sample. For private models, [run the editor locally](cometa-editor.md#run-from-powershell). [Support](../support.md) · [Disclaimer](../disclaimer.md)
