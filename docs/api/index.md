---
Modified: 2026-12-14
description: Look up the public types and members of the CoAgentLib libraries.
---

# API reference

Look up public types, members and parameters. For guided explanations, start with the [manuals](../manuals/index.md).

## Common tasks

- [Implement a plan](Agent/CoAgentLib.IPlan.md) and check its execution result.
- [Evaluate a decision network](DecoAgent/CoAgentLib.DeCoCapability.md) or [combine reasoning models](CoMeta.Capabilities/CoherenceFramework.CoMeta.ComposedAgent.md).
- [Convert a position to UTM](CoAgentLib/CoAgentLib.GeoUTMConverter.md) and [calculate a distance](CoAgentLib/CoAgentLib.CDistanceCalculator.md).
- [Calculate a route bearing](CoAgentLib/CoAgentLib.RouteCalculator.md) or [use true north for every leg](CoAgentLib/CoAgentLib.GeoLib.md).
- [Inspect the loaded runtime version](CoAgentLib/CoAgentLib.CoAgentVersion.md).

## Core

| Library | Contents |
| :--- | :--- |
| [CoAgentLib.Runtime](CoAgentLib/index.md) | Agent cycle, plan execution, communication, learning and coordinate conversion |
| [CoAgentLib.Agent](Agent/index.md) | Base agent, plan contracts and World Model |
| [CoAgentLib.Cognition](CoMeta.Capabilities/index.md) | Composed agents, episode memory, replay and revision of models |
| [CoAgentLib.CoMeta.Models](CoMeta.Models/index.md) | CoMeta network models and serialization |
| [CoAgentLib.Solver](CoAgentLib.Solver/index.md) | Constraint solver for the coherence evaluators |

## Coherence types

| Library | Contents |
| :--- | :--- |
| [AnCo](AncoAgent/index.md) | Analogical coherence |
| [CoCo](CocoAgent/index.md) | Conceptual coherence |
| [DdCo](DdcoAgent/index.md) | Deductive coherence |
| [DeCo](DecoAgent/index.md) | Deliberative coherence |
| [EmCo](EmcoAgent/index.md) | Emotional coherence |
| [ExCo](ExcoAgent/index.md) | Explanatory coherence |
| [PeCo](PecoAgent/index.md) | Perceptual coherence |

## Optional adapters

| Library | Contents |
| :--- | :--- |
| [CoAgentLib.HLA](HlaAgent/index.md) | HLA adapter and FIPA ACL conversations |
| [CoAgentLib.CBML](CbmlAgent/index.md) | Import of C-BML Light orders |

The pages are generated from the comments in the source code. Members without a description do not have a comment yet.
