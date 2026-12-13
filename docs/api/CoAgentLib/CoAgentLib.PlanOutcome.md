---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PlanOutcome Enum

Observed result of an executed plan, independent of its execution status\.

```csharp
public enum PlanOutcome
```

## Fields

<a name='CoAgentLib.PlanOutcome.Achieved'></a>

`Achieved` 0

The expected result was observed\.

<a name='CoAgentLib.PlanOutcome.Failed'></a>

`Failed` 1

The observed result did not meet the expectation\.

<a name='CoAgentLib.PlanOutcome.Unknown'></a>

`Unknown` 2

No usable evidence is available\.
