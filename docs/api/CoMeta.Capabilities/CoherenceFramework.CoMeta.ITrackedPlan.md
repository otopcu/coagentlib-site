---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# ITrackedPlan Interface

Optional contract for plans that remain active between simulation steps\.

```csharp
public interface ITrackedPlan : CoAgentLib.IPlan
```

Implements [IPlan](../Agent/CoAgentLib.IPlan.md 'CoAgentLib\.IPlan')

## Properties

<a name='CoherenceFramework.CoMeta.ITrackedPlan.TimeLimit'></a>

### ITrackedPlan\.TimeLimit Property

The maximum running time, or null for no limit\.

```csharp
System.Nullable<System.TimeSpan> TimeLimit { get; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

## Methods

<a name='CoherenceFramework.CoMeta.ITrackedPlan.Poll(System.TimeSpan)'></a>

### ITrackedPlan\.Poll\(TimeSpan\) Method

Reports whether the plan is running, completed or failed\.

```csharp
CoherenceFramework.CoMeta.ExecutionStatus Poll(System.TimeSpan time);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ITrackedPlan.Poll(System.TimeSpan).time'></a>

`time` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The current simulation time\.

**Returns**

[ExecutionStatus](CoherenceFramework.CoMeta.ExecutionStatus.md 'CoherenceFramework\.CoMeta\.ExecutionStatus')

<a name='CoherenceFramework.CoMeta.ITrackedPlan.Stop(CoherenceFramework.CoMeta.ExecutionStatus)'></a>

### ITrackedPlan\.Stop\(ExecutionStatus\) Method

Stops the plan after a cancellation or timeout\.

```csharp
void Stop(CoherenceFramework.CoMeta.ExecutionStatus reason);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ITrackedPlan.Stop(CoherenceFramework.CoMeta.ExecutionStatus).reason'></a>

`reason` [ExecutionStatus](CoherenceFramework.CoMeta.ExecutionStatus.md 'CoherenceFramework\.CoMeta\.ExecutionStatus')

Cancelled or TimedOut\.
