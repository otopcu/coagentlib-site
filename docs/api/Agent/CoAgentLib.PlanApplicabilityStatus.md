---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PlanApplicabilityStatus Enum

Describes the state of a task's required preconditions\.

```csharp
public enum PlanApplicabilityStatus
```

## Fields

<a name='CoAgentLib.PlanApplicabilityStatus.Undetermined'></a>

`Undetermined` 0

The available evidence does not settle the preconditions\.

<a name='CoAgentLib.PlanApplicabilityStatus.Applicable'></a>

`Applicable` 1

All required preconditions hold\.

<a name='CoAgentLib.PlanApplicabilityStatus.Inapplicable'></a>

`Inapplicable` 2

At least one required precondition fails\.
