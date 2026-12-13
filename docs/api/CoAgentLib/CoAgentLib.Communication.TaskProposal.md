---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# TaskProposal Class

A participant's offer for one invitation\. Keep the returned object until settlement\.

```csharp
public sealed class TaskProposal
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskProposal

## Properties

<a name='CoAgentLib.Communication.TaskProposal.ConversationId'></a>

### TaskProposal\.ConversationId Property

The conversation ID of the invitation\.

```csharp
public System.Guid ConversationId { get; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

## Methods

<a name='CoAgentLib.Communication.TaskProposal.ReportAsync(bool,System.Threading.CancellationToken)'></a>

### TaskProposal\.ReportAsync\(bool, CancellationToken\) Method

Report the actual task outcome after taking the award\.

```csharp
public System.Threading.Tasks.Task<CoAgentLib.Communication.ConversationMessage> ReportAsync(bool completed, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoAgentLib.Communication.TaskProposal.ReportAsync(bool,System.Threading.CancellationToken).completed'></a>

`completed` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.Communication.TaskProposal.ReportAsync(bool,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

**Returns**

[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')

<a name='CoAgentLib.Communication.TaskProposal.RespondAsync(CoAgentLib.Communication.ConversationManager,System.Guid,System.Func_string,System.Nullable_int__,System.Threading.CancellationToken)'></a>

### TaskProposal\.RespondAsync\(ConversationManager, Guid, Func&lt;string,Nullable&lt;int\>\>, CancellationToken\) Method

Return a positive, comparable score or null for each locally incompatible task\.
An empty offer sends Refuse and returns null\.

```csharp
public static System.Threading.Tasks.Task<CoAgentLib.Communication.TaskProposal?> RespondAsync(CoAgentLib.Communication.ConversationManager manager, System.Guid id, System.Func<string,System.Nullable<int>> evaluate, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoAgentLib.Communication.TaskProposal.RespondAsync(CoAgentLib.Communication.ConversationManager,System.Guid,System.Func_string,System.Nullable_int__,System.Threading.CancellationToken).manager'></a>

`manager` [ConversationManager](CoAgentLib.Communication.ConversationManager.md 'CoAgentLib\.Communication\.ConversationManager')

<a name='CoAgentLib.Communication.TaskProposal.RespondAsync(CoAgentLib.Communication.ConversationManager,System.Guid,System.Func_string,System.Nullable_int__,System.Threading.CancellationToken).id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

<a name='CoAgentLib.Communication.TaskProposal.RespondAsync(CoAgentLib.Communication.ConversationManager,System.Guid,System.Func_string,System.Nullable_int__,System.Threading.CancellationToken).evaluate'></a>

`evaluate` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

<a name='CoAgentLib.Communication.TaskProposal.RespondAsync(CoAgentLib.Communication.ConversationManager,System.Guid,System.Func_string,System.Nullable_int__,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

**Returns**

[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[TaskProposal](CoAgentLib.Communication.TaskProposal.md 'CoAgentLib\.Communication\.TaskProposal')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')

<a name='CoAgentLib.Communication.TaskProposal.TryTake(string)'></a>

### TaskProposal\.TryTake\(string\) Method

Release the awarded task to the local executive at most once\.
Recheck local feasibility before execution and report failure if it has changed\.

```csharp
public bool TryTake(out string? taskId);
```

**Parameters**

<a name='CoAgentLib.Communication.TaskProposal.TryTake(string).taskId'></a>

`taskId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')
