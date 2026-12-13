---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# MonitoringPolicy Enum

How a monitor updates its installed estimate\.

```csharp
public enum MonitoringPolicy
```

## Fields

<a name='CoAgentLib.MonitoringPolicy.Fixed'></a>

`Fixed` 0

Keep the initial estimate\.

<a name='CoAgentLib.MonitoringPolicy.Recent'></a>

`Recent` 1

Refit the estimate after each block except the final one\.

<a name='CoAgentLib.MonitoringPolicy.Validate'></a>

`Validate` 2

Fit a candidate after an alarm and approve or reject it on later blocks\.

<a name='CoAgentLib.MonitoringPolicy.Guarded'></a>

`Guarded` 3

Validate candidates and require confirmation of forecasts during a review\.
