---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskContribution Enum

Describes how a task's expected effect contributes to the linked goal\.

```csharp
public enum TaskContribution
```

## Fields

<a name='CoAgentLib.TaskContribution.NoContribution'></a>

`NoContribution` 0

The modeled effect provides no support for the goal in this context\.

<a name='CoAgentLib.TaskContribution.IncreasedSupport'></a>

`IncreasedSupport` 1

The modeled effect doubles the authored support degree\.

<a name='CoAgentLib.TaskContribution.StrongSupport'></a>

`StrongSupport` 2

The modeled effect triples the authored support degree\.
