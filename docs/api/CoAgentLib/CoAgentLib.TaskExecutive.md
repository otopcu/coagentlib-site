---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskExecutive Class

Starts selected plans and reports completion to the agent's decision cycle\.

```csharp
public sealed class TaskExecutive
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskExecutive

## Properties

<a name='CoAgentLib.TaskExecutive.ActivePlanId'></a>

### TaskExecutive\.ActivePlanId Property

Gets the identifier of the plan awaiting completion\.

```csharp
public string? ActivePlanId { get; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoAgentLib.TaskExecutive.Advance(System.TimeSpan,System.Func_string,System.TimeSpan,bool_)'></a>

### TaskExecutive\.Advance\(TimeSpan, Func&lt;string,TimeSpan,bool\>\) Method

Returns the identifier of a plan once its completion check succeeds\.

```csharp
public string? Advance(System.TimeSpan simulationTime, System.Func<string,System.TimeSpan,bool> isComplete);
```

**Parameters**

<a name='CoAgentLib.TaskExecutive.Advance(System.TimeSpan,System.Func_string,System.TimeSpan,bool_).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The current time on the host's simulation clock\.

<a name='CoAgentLib.TaskExecutive.Advance(System.TimeSpan,System.Func_string,System.TimeSpan,bool_).isComplete'></a>

`isComplete` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-3 'System\.Func\`3')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-3 'System\.Func\`3')[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-3 'System\.Func\`3')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-3 'System\.Func\`3')

The agent's policy for determining whether the plan has completed\.

**Returns**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')<br>
The completed plan's identifier or null while there is no completion to report\.

<a name='CoAgentLib.TaskExecutive.Reset()'></a>

### TaskExecutive\.Reset\(\) Method

Clears plan tracking when the agent begins a new session\.

```csharp
public void Reset();
```

<a name='CoAgentLib.TaskExecutive.Start(string,CoAgentLib.IPlan,System.TimeSpan,System.Action_string,CoAgentLib.IPlan,System.TimeSpan_)'></a>

### TaskExecutive\.Start\(string, IPlan, TimeSpan, Action&lt;string,IPlan,TimeSpan\>\) Method

Starts an enabled plan and tracks it until the completion check succeeds\.

```csharp
public void Start(string planId, CoAgentLib.IPlan plan, System.TimeSpan simulationTime, System.Action<string,CoAgentLib.IPlan,System.TimeSpan> start);
```

**Parameters**

<a name='CoAgentLib.TaskExecutive.Start(string,CoAgentLib.IPlan,System.TimeSpan,System.Action_string,CoAgentLib.IPlan,System.TimeSpan_).planId'></a>

`planId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key of the plan that was selected for execution\.

<a name='CoAgentLib.TaskExecutive.Start(string,CoAgentLib.IPlan,System.TimeSpan,System.Action_string,CoAgentLib.IPlan,System.TimeSpan_).plan'></a>

`plan` [IPlan](../Agent/CoAgentLib.IPlan.md 'CoAgentLib\.IPlan')

The enabled plan to start\.

<a name='CoAgentLib.TaskExecutive.Start(string,CoAgentLib.IPlan,System.TimeSpan,System.Action_string,CoAgentLib.IPlan,System.TimeSpan_).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The current time on the host's simulation clock\.

<a name='CoAgentLib.TaskExecutive.Start(string,CoAgentLib.IPlan,System.TimeSpan,System.Action_string,CoAgentLib.IPlan,System.TimeSpan_).start'></a>

`start` [System\.Action&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-3 'System\.Action\`3')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.action-3 'System\.Action\`3')[IPlan](../Agent/CoAgentLib.IPlan.md 'CoAgentLib\.IPlan')[,](https://learn.microsoft.com/en-us/dotnet/api/system.action-3 'System\.Action\`3')[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-3 'System\.Action\`3')

The agent's policy for starting the selected plan\.

**Exceptions**

[System\.InvalidOperationException](https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception 'System\.InvalidOperationException')<br>
A plan is already active or the selected plan is disabled\.
