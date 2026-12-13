---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# ExecutionStatus Enum

The status of a plan execution\.

```csharp
public enum ExecutionStatus
```

## Fields

<a name='CoherenceFramework.CoMeta.ExecutionStatus.Running'></a>

`Running` 0

The plan is still running\.

<a name='CoherenceFramework.CoMeta.ExecutionStatus.Completed'></a>

`Completed` 1

The plan finished normally\.

<a name='CoherenceFramework.CoMeta.ExecutionStatus.Failed'></a>

`Failed` 2

The plan reported a failure\.

<a name='CoherenceFramework.CoMeta.ExecutionStatus.Cancelled'></a>

`Cancelled` 3

The host cancelled the plan\.

<a name='CoherenceFramework.CoMeta.ExecutionStatus.TimedOut'></a>

`TimedOut` 4

The plan reached its time limit\.
