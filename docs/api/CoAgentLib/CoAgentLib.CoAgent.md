---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# CoAgent Class

Base for cognitive agents that compose the capabilities their behavior requires\.

```csharp
public abstract class CoAgent : CoAgentLib.Agent
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [ViewModelBase](../Agent/CoAgentLib.Helpers.ViewModelBase.md 'CoAgentLib\.Helpers\.ViewModelBase') → [Agent](../Agent/CoAgentLib.Agent.md 'CoAgentLib\.Agent') → CoAgent

Derived<br>
↳ [CogAgent](CoAgentLib.CogAgent.md 'CoAgentLib\.CogAgent')<br>
↳ [ReconfigurableDeCoAgent](CoAgentLib.ReconfigurableDeCoAgent.md 'CoAgentLib\.ReconfigurableDeCoAgent')

## Properties

<a name='CoAgentLib.CoAgent.ActivePlanId'></a>

### CoAgent\.ActivePlanId Property

Gets the identifier of the plan that is awaiting completion\.

```csharp
public string? ActivePlanId { get; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.CoAgent.IsStepping'></a>

### CoAgent\.IsStepping Property

True while a step is in progress\.

```csharp
protected bool IsStepping { protected get; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.CoAgent.LastStep'></a>

### CoAgent\.LastStep Property

The simulation time of the latest step, or null before the first step\.

```csharp
protected System.Nullable<System.TimeSpan> LastStep { protected get; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

## Methods

<a name='CoAgentLib.CoAgent.InterpretReport(CoAgentLib.Communication.IAgentMessage,CoAgentLib.Communication.EvidenceReport,CoAgentLib.Proposition)'></a>

### CoAgent\.InterpretReport\(IAgentMessage, EvidenceReport, Proposition\) Method

Apply a decoded, authorized report to a locally defined claim during UpdateWorldModel\.

```csharp
protected CoAgentLib.Communication.ReportResult InterpretReport(CoAgentLib.Communication.IAgentMessage message, CoAgentLib.Communication.EvidenceReport report, CoAgentLib.Proposition claim);
```

**Parameters**

<a name='CoAgentLib.CoAgent.InterpretReport(CoAgentLib.Communication.IAgentMessage,CoAgentLib.Communication.EvidenceReport,CoAgentLib.Proposition).message'></a>

`message` [IAgentMessage](CoAgentLib.Communication.IAgentMessage.md 'CoAgentLib\.Communication\.IAgentMessage')

<a name='CoAgentLib.CoAgent.InterpretReport(CoAgentLib.Communication.IAgentMessage,CoAgentLib.Communication.EvidenceReport,CoAgentLib.Proposition).report'></a>

`report` [EvidenceReport](CoAgentLib.Communication.EvidenceReport.md 'CoAgentLib\.Communication\.EvidenceReport')

<a name='CoAgentLib.CoAgent.InterpretReport(CoAgentLib.Communication.IAgentMessage,CoAgentLib.Communication.EvidenceReport,CoAgentLib.Proposition).claim'></a>

`claim` [Proposition](../Agent/CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

**Returns**

[ReportResult](CoAgentLib.Communication.ReportResult.md 'CoAgentLib\.Communication\.ReportResult')

## Remarks
Use the message supplied by the mailbox\. The payload cannot override its source\.

<a name='CoAgentLib.CoAgent.IsPlanComplete(string,System.TimeSpan)'></a>

### CoAgent\.IsPlanComplete\(string, TimeSpan\) Method

Checks whether a started plan has finished\. By default plans are synchronous\.

```csharp
protected virtual bool IsPlanComplete(string planId, System.TimeSpan simulationTime);
```

**Parameters**

<a name='CoAgentLib.CoAgent.IsPlanComplete(string,System.TimeSpan).planId'></a>

`planId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.CoAgent.IsPlanComplete(string,System.TimeSpan).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.CoAgent.Observe(CoAgentLib.Percept)'></a>

### CoAgent\.Observe\(Percept\) Method

Records a percept in the agent's World Model\.

```csharp
public bool Observe(CoAgentLib.Percept percept);
```

**Parameters**

<a name='CoAgentLib.CoAgent.Observe(CoAgentLib.Percept).percept'></a>

`percept` [Percept](../Agent/CoAgentLib.Percept.md 'CoAgentLib\.Percept')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.CoAgent.OnPlanCompleted(string,System.TimeSpan)'></a>

### CoAgent\.OnPlanCompleted\(string, TimeSpan\) Method

Handles a completed plan and records any evidence it produced\.

```csharp
protected virtual void OnPlanCompleted(string planId, System.TimeSpan simulationTime);
```

**Parameters**

<a name='CoAgentLib.CoAgent.OnPlanCompleted(string,System.TimeSpan).planId'></a>

`planId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.CoAgent.OnPlanCompleted(string,System.TimeSpan).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.CoAgent.RequestDecision()'></a>

### CoAgent\.RequestDecision\(\) Method

Requests a decision once the agent is ready to select another plan\.

```csharp
protected void RequestDecision();
```

<a name='CoAgentLib.CoAgent.ResetDecisionCycle()'></a>

### CoAgent\.ResetDecisionCycle\(\) Method

Resets the clock, plan tracking, and World Model for a new session\.

```csharp
protected virtual void ResetDecisionCycle();
```

## Remarks
Call after finishing the previous session or replacing its environment\.

<a name='CoAgentLib.CoAgent.SelectPlan(System.TimeSpan)'></a>

### CoAgent\.SelectPlan\(TimeSpan\) Method

Returns the key of an enabled plan to start, or null if the agent should wait\.

```csharp
protected virtual string? SelectPlan(System.TimeSpan simulationTime);
```

**Parameters**

<a name='CoAgentLib.CoAgent.SelectPlan(System.TimeSpan).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

**Returns**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.CoAgent.StartPlan(string,CoAgentLib.IPlan,System.TimeSpan)'></a>

### CoAgent\.StartPlan\(string, IPlan, TimeSpan\) Method

Starts the selected plan once\.

```csharp
protected virtual void StartPlan(string planId, CoAgentLib.IPlan plan, System.TimeSpan simulationTime);
```

**Parameters**

<a name='CoAgentLib.CoAgent.StartPlan(string,CoAgentLib.IPlan,System.TimeSpan).planId'></a>

`planId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.CoAgent.StartPlan(string,CoAgentLib.IPlan,System.TimeSpan).plan'></a>

`plan` [IPlan](../Agent/CoAgentLib.IPlan.md 'CoAgentLib\.IPlan')

<a name='CoAgentLib.CoAgent.StartPlan(string,CoAgentLib.IPlan,System.TimeSpan).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

## Remarks
The default discards the outcome of [Execute\(\)](../Agent/CoAgentLib.IPlan.md#CoAgentLib.IPlan.Execute() 'CoAgentLib\.IPlan\.Execute')\. Override this method to handle the outcome
according to the plan's contract\. The executive uses [IsPlanComplete\(string, TimeSpan\)](CoAgentLib.CoAgent.md#CoAgentLib.CoAgent.IsPlanComplete(string,System.TimeSpan) 'CoAgentLib\.CoAgent\.IsPlanComplete\(string, System\.TimeSpan\)') to track completion\.

<a name='CoAgentLib.CoAgent.Step(System.TimeSpan)'></a>

### CoAgent\.Step\(TimeSpan\) Method

Updates the agent and advances its active plan on the simulation clock\.

```csharp
public void Step(System.TimeSpan simulationTime);
```

**Parameters**

<a name='CoAgentLib.CoAgent.Step(System.TimeSpan).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

**Exceptions**

[System\.InvalidOperationException](https://learn.microsoft.com/en-us/dotnet/api/system.invalidoperationexception 'System\.InvalidOperationException')<br>
The selected plan is unregistered or disabled\.

## Remarks
Submit percepts before stepping\. An active plan continues until it completes\.

<a name='CoAgentLib.CoAgent.Step(System.TimeSpan,bool)'></a>

### CoAgent\.Step\(TimeSpan, bool\) Method

Optionally queue a decision after checking the shared simulation clock\.

```csharp
protected void Step(System.TimeSpan simulationTime, bool requestDecision);
```

**Parameters**

<a name='CoAgentLib.CoAgent.Step(System.TimeSpan,bool).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.CoAgent.Step(System.TimeSpan,bool).requestDecision'></a>

`requestDecision` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.CoAgent.UpdateWorldModel(System.TimeSpan)'></a>

### CoAgent\.UpdateWorldModel\(TimeSpan\) Method

Interprets recent percepts and requests deliberation when the decision context changes\.

```csharp
protected virtual void UpdateWorldModel(System.TimeSpan simulationTime);
```

**Parameters**

<a name='CoAgentLib.CoAgent.UpdateWorldModel(System.TimeSpan).simulationTime'></a>

`simulationTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')
