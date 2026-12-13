---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# CollaborativeDecisionMaking Class

One coordinator, one batch, at most one task per participant and one participant per task\.
Use on the conversation manager's serial agent loop\.

```csharp
public sealed class CollaborativeDecisionMaking
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CollaborativeDecisionMaking

## Constructors

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.CollaborativeDecisionMaking(CoAgentLib.Communication.ConversationManager,System.Collections.Generic.IEnumerable_string_,System.TimeSpan)'></a>

### CollaborativeDecisionMaking\(ConversationManager, IEnumerable&lt;string\>, TimeSpan\) Constructor

Creates an allocation round for a batch of tasks\.

```csharp
public CollaborativeDecisionMaking(CoAgentLib.Communication.ConversationManager manager, System.Collections.Generic.IEnumerable<string> taskIds, System.TimeSpan deadline);
```

**Parameters**

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.CollaborativeDecisionMaking(CoAgentLib.Communication.ConversationManager,System.Collections.Generic.IEnumerable_string_,System.TimeSpan).manager'></a>

`manager` [ConversationManager](CoAgentLib.Communication.ConversationManager.md 'CoAgentLib\.Communication\.ConversationManager')

The conversation manager of the coordinator\.

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.CollaborativeDecisionMaking(CoAgentLib.Communication.ConversationManager,System.Collections.Generic.IEnumerable_string_,System.TimeSpan).taskIds'></a>

`taskIds` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The distinct task IDs to allocate\.

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.CollaborativeDecisionMaking(CoAgentLib.Communication.ConversationManager,System.Collections.Generic.IEnumerable_string_,System.TimeSpan).deadline'></a>

`deadline` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The simulation time by which the exchange must finish\.

## Fields

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.MaxTasks'></a>

### CollaborativeDecisionMaking\.MaxTasks Field

The maximum number of tasks in one batch\.

```csharp
public const int MaxTasks = 8;
```

**Field Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

## Properties

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.Awards'></a>

### CollaborativeDecisionMaking\.Awards Property

The selected bids\. Empty until bidding is closed\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.Communication.TaskAward> Awards { get; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[TaskAward](CoAgentLib.Communication.TaskAward.md 'CoAgentLib\.Communication\.TaskAward')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

## Methods

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.AllocateAsync(System.Threading.CancellationToken)'></a>

### CollaborativeDecisionMaking\.AllocateAsync\(CancellationToken\) Method

Close bidding now\. Freeze the allocation before the first send\.
A retry after a transport exception resumes outstanding notifications only\.

```csharp
public System.Threading.Tasks.Task<System.Collections.Immutable.ImmutableArray<CoAgentLib.Communication.TaskAward>> AllocateAsync(System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.AllocateAsync(System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

**Returns**

[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[TaskAward](CoAgentLib.Communication.TaskAward.md 'CoAgentLib\.Communication\.TaskAward')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.InviteAsync(string,System.Threading.CancellationToken)'></a>

### CollaborativeDecisionMaking\.InviteAsync\(string, CancellationToken\) Method

Invites a peer to bid on the tasks\. Each peer can be invited once\.

```csharp
public System.Threading.Tasks.Task<System.Guid> InviteAsync(string peer, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.InviteAsync(string,System.Threading.CancellationToken).peer'></a>

`peer` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The address of the peer\.

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.InviteAsync(string,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancels the send\.

**Returns**

[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')<br>
The conversation ID of the invitation\.

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.IsConfirmed(CoAgentLib.Communication.TaskAward)'></a>

### CollaborativeDecisionMaking\.IsConfirmed\(TaskAward\) Method

Count only acknowledged completions for the assigned task and conversation\.

```csharp
public bool IsConfirmed(CoAgentLib.Communication.TaskAward award);
```

**Parameters**

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.IsConfirmed(CoAgentLib.Communication.TaskAward).award'></a>

`award` [TaskAward](CoAgentLib.Communication.TaskAward.md 'CoAgentLib\.Communication\.TaskAward')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.PeerLeft(string)'></a>

### CollaborativeDecisionMaking\.PeerLeft\(string\) Method

The host reports confirmed departures before closing bids\.
After an award, silence cannot establish that the task did not start\.

```csharp
public void PeerLeft(string peer);
```

**Parameters**

<a name='CoAgentLib.Communication.CollaborativeDecisionMaking.PeerLeft(string).peer'></a>

`peer` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
