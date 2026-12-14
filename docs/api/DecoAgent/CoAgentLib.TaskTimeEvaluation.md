---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskTimeEvaluation Class

Slack is signed\. A negative value means the forecast already misses the deadline\.

```csharp
public sealed record TaskTimeEvaluation : System.IEquatable<CoAgentLib.TaskTimeEvaluation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskTimeEvaluation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[TaskTimeEvaluation](CoAgentLib.TaskTimeEvaluation.md 'CoAgentLib\.TaskTimeEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.TaskTimeEvaluation.TaskTimeEvaluation(CoAgentLib.TaskTiming,System.TimeSpan,System.TimeSpan,System.TimeSpan,bool,double,double)'></a>

### TaskTimeEvaluation\(TaskTiming, TimeSpan, TimeSpan, TimeSpan, bool, double, double\) Constructor

Slack is signed\. A negative value means the forecast already misses the deadline\.

```csharp
public TaskTimeEvaluation(CoAgentLib.TaskTiming Input, System.TimeSpan Remaining, System.TimeSpan EstimatedFinish, System.TimeSpan Slack, bool Urgent, double BasePriority, double EffectivePriority);
```

**Parameters**

<a name='CoAgentLib.TaskTimeEvaluation.TaskTimeEvaluation(CoAgentLib.TaskTiming,System.TimeSpan,System.TimeSpan,System.TimeSpan,bool,double,double).Input'></a>

`Input` [TaskTiming](CoAgentLib.TaskTiming.md 'CoAgentLib\.TaskTiming')

The evaluated task timing\.

<a name='CoAgentLib.TaskTimeEvaluation.TaskTimeEvaluation(CoAgentLib.TaskTiming,System.TimeSpan,System.TimeSpan,System.TimeSpan,bool,double,double).Remaining'></a>

`Remaining` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The time left until the deadline\.

<a name='CoAgentLib.TaskTimeEvaluation.TaskTimeEvaluation(CoAgentLib.TaskTiming,System.TimeSpan,System.TimeSpan,System.TimeSpan,bool,double,double).EstimatedFinish'></a>

`EstimatedFinish` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The finish time if the task starts now\.

<a name='CoAgentLib.TaskTimeEvaluation.TaskTimeEvaluation(CoAgentLib.TaskTiming,System.TimeSpan,System.TimeSpan,System.TimeSpan,bool,double,double).Slack'></a>

`Slack` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The deadline minus the estimated finish time\.

<a name='CoAgentLib.TaskTimeEvaluation.TaskTimeEvaluation(CoAgentLib.TaskTiming,System.TimeSpan,System.TimeSpan,System.TimeSpan,bool,double,double).Urgent'></a>

`Urgent` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether the deadline is attainable now but would be missed after running any other eligible task first\.

<a name='CoAgentLib.TaskTimeEvaluation.TaskTimeEvaluation(CoAgentLib.TaskTiming,System.TimeSpan,System.TimeSpan,System.TimeSpan,bool,double,double).BasePriority'></a>

`BasePriority` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The goal priority before the timing adjustment\.

<a name='CoAgentLib.TaskTimeEvaluation.TaskTimeEvaluation(CoAgentLib.TaskTiming,System.TimeSpan,System.TimeSpan,System.TimeSpan,bool,double,double).EffectivePriority'></a>

`EffectivePriority` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The goal priority after the timing adjustment\.

## Properties

<a name='CoAgentLib.TaskTimeEvaluation.BasePriority'></a>

### TaskTimeEvaluation\.BasePriority Property

The goal priority before the timing adjustment\.

```csharp
public double BasePriority { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.TaskTimeEvaluation.EffectivePriority'></a>

### TaskTimeEvaluation\.EffectivePriority Property

The goal priority after the timing adjustment\.

```csharp
public double EffectivePriority { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.TaskTimeEvaluation.EstimatedFinish'></a>

### TaskTimeEvaluation\.EstimatedFinish Property

The finish time if the task starts now\.

```csharp
public System.TimeSpan EstimatedFinish { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.TaskTimeEvaluation.Input'></a>

### TaskTimeEvaluation\.Input Property

The evaluated task timing\.

```csharp
public CoAgentLib.TaskTiming Input { get; init; }
```

**Property Value**

[TaskTiming](CoAgentLib.TaskTiming.md 'CoAgentLib\.TaskTiming')

<a name='CoAgentLib.TaskTimeEvaluation.Remaining'></a>

### TaskTimeEvaluation\.Remaining Property

The time left until the deadline\.

```csharp
public System.TimeSpan Remaining { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.TaskTimeEvaluation.Slack'></a>

### TaskTimeEvaluation\.Slack Property

The deadline minus the estimated finish time\.

```csharp
public System.TimeSpan Slack { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.TaskTimeEvaluation.Urgent'></a>

### TaskTimeEvaluation\.Urgent Property

Whether the deadline is attainable now but would be missed after running any other eligible task first\.

```csharp
public bool Urgent { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')
