---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskTiming Class

One task and its primary goal\. Deadline uses the decision context's simulation clock\.

```csharp
public sealed record TaskTiming : System.IEquatable<CoAgentLib.TaskTiming>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskTiming

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[TaskTiming](CoAgentLib.TaskTiming.md 'CoAgentLib\.TaskTiming')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.TaskTiming.TaskTiming(string,string,System.TimeSpan,System.TimeSpan)'></a>

### TaskTiming\(string, string, TimeSpan, TimeSpan\) Constructor

One task and its primary goal\. Deadline uses the decision context's simulation clock\.

```csharp
public TaskTiming(string TaskId, string GoalId, System.TimeSpan Deadline, System.TimeSpan EstimatedDuration);
```

**Parameters**

<a name='CoAgentLib.TaskTiming.TaskTiming(string,string,System.TimeSpan,System.TimeSpan).TaskId'></a>

`TaskId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier of the task\.

<a name='CoAgentLib.TaskTiming.TaskTiming(string,string,System.TimeSpan,System.TimeSpan).GoalId'></a>

`GoalId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier of the task's primary goal\.

<a name='CoAgentLib.TaskTiming.TaskTiming(string,string,System.TimeSpan,System.TimeSpan).Deadline'></a>

`Deadline` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The simulation time by which the task must finish\.

<a name='CoAgentLib.TaskTiming.TaskTiming(string,string,System.TimeSpan,System.TimeSpan).EstimatedDuration'></a>

`EstimatedDuration` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The expected execution time\.

## Properties

<a name='CoAgentLib.TaskTiming.Deadline'></a>

### TaskTiming\.Deadline Property

The simulation time by which the task must finish\.

```csharp
public System.TimeSpan Deadline { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.TaskTiming.EstimatedDuration'></a>

### TaskTiming\.EstimatedDuration Property

The expected execution time\.

```csharp
public System.TimeSpan EstimatedDuration { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.TaskTiming.GoalId'></a>

### TaskTiming\.GoalId Property

The identifier of the task's primary goal\.

```csharp
public string GoalId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.TaskTiming.TaskId'></a>

### TaskTiming\.TaskId Property

The identifier of the task\.

```csharp
public string TaskId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
