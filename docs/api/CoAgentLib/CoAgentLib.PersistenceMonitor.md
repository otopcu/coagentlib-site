---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PersistenceMonitor Class

Monitor one context's first\-window forecast in disjoint batches of four episodes\.
Fitting and evaluating a replacement always use separate batches\.

```csharp
public sealed class PersistenceMonitor
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PersistenceMonitor

## Constructors

<a name='CoAgentLib.PersistenceMonitor.PersistenceMonitor(CoAgentLib.MonitoringPolicy,CoAgentLib.PersistenceEstimate)'></a>

### PersistenceMonitor\(MonitoringPolicy, PersistenceEstimate\) Constructor

Creates a monitor with the default alarm threshold\.

```csharp
public PersistenceMonitor(CoAgentLib.MonitoringPolicy policy, CoAgentLib.PersistenceEstimate initial);
```

**Parameters**

<a name='CoAgentLib.PersistenceMonitor.PersistenceMonitor(CoAgentLib.MonitoringPolicy,CoAgentLib.PersistenceEstimate).policy'></a>

`policy` [MonitoringPolicy](CoAgentLib.MonitoringPolicy.md 'CoAgentLib\.MonitoringPolicy')

The update policy\.

<a name='CoAgentLib.PersistenceMonitor.PersistenceMonitor(CoAgentLib.MonitoringPolicy,CoAgentLib.PersistenceEstimate).initial'></a>

`initial` [PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')

The estimate to install first\.

<a name='CoAgentLib.PersistenceMonitor.PersistenceMonitor(CoAgentLib.MonitoringPolicy,CoAgentLib.PersistenceEstimate,CoAgentLib.PersistenceAlarm)'></a>

### PersistenceMonitor\(MonitoringPolicy, PersistenceEstimate, PersistenceAlarm\) Constructor

Creates a monitor with a custom alarm rule\.

```csharp
public PersistenceMonitor(CoAgentLib.MonitoringPolicy policy, CoAgentLib.PersistenceEstimate initial, CoAgentLib.PersistenceAlarm alarm);
```

**Parameters**

<a name='CoAgentLib.PersistenceMonitor.PersistenceMonitor(CoAgentLib.MonitoringPolicy,CoAgentLib.PersistenceEstimate,CoAgentLib.PersistenceAlarm).policy'></a>

`policy` [MonitoringPolicy](CoAgentLib.MonitoringPolicy.md 'CoAgentLib\.MonitoringPolicy')

The update policy\.

<a name='CoAgentLib.PersistenceMonitor.PersistenceMonitor(CoAgentLib.MonitoringPolicy,CoAgentLib.PersistenceEstimate,CoAgentLib.PersistenceAlarm).initial'></a>

`initial` [PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')

The estimate to install first\.

<a name='CoAgentLib.PersistenceMonitor.PersistenceMonitor(CoAgentLib.MonitoringPolicy,CoAgentLib.PersistenceEstimate,CoAgentLib.PersistenceAlarm).alarm'></a>

`alarm` [PersistenceAlarm](CoAgentLib.PersistenceAlarm.md 'CoAgentLib\.PersistenceAlarm')

The alarm rule\.

## Fields

<a name='CoAgentLib.PersistenceMonitor.AlarmThreshold'></a>

### PersistenceMonitor\.AlarmThreshold Field

The default single\-block alarm threshold\.

```csharp
public const double AlarmThreshold = 0.3;
```

**Field Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.PersistenceMonitor.BlockSize'></a>

### PersistenceMonitor\.BlockSize Field

The number of episodes in a block\.

```csharp
public const int BlockSize = 4;
```

**Field Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.PersistenceMonitor.MinimumImprovement'></a>

### PersistenceMonitor\.MinimumImprovement Field

The loss reduction required to approve a candidate\.

```csharp
public const double MinimumImprovement = 0.05;
```

**Field Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

## Methods

<a name='CoAgentLib.PersistenceMonitor.Observe(CoAgentLib.PersistenceForecast,bool,bool)'></a>

### PersistenceMonitor\.Observe\(PersistenceForecast, bool, bool\) Method

Returns the score and resulting state only when the block is complete\.

```csharp
public CoAgentLib.MonitoringResult? Observe(CoAgentLib.PersistenceForecast forecast, bool persisted, bool final=false);
```

**Parameters**

<a name='CoAgentLib.PersistenceMonitor.Observe(CoAgentLib.PersistenceForecast,bool,bool).forecast'></a>

`forecast` [PersistenceForecast](CoAgentLib.PersistenceForecast.md 'CoAgentLib\.PersistenceForecast')

<a name='CoAgentLib.PersistenceMonitor.Observe(CoAgentLib.PersistenceForecast,bool,bool).persisted'></a>

`persisted` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.PersistenceMonitor.Observe(CoAgentLib.PersistenceForecast,bool,bool).final'></a>

`final` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

**Returns**

[MonitoringResult](CoAgentLib.MonitoringResult.md 'CoAgentLib\.MonitoringResult')

<a name='CoAgentLib.PersistenceMonitor.Predict()'></a>

### PersistenceMonitor\.Predict\(\) Method

Issues the next forecast\. Pass it to Observe before predicting again\.

```csharp
public CoAgentLib.PersistenceForecast Predict();
```

**Returns**

[PersistenceForecast](CoAgentLib.PersistenceForecast.md 'CoAgentLib\.PersistenceForecast')
