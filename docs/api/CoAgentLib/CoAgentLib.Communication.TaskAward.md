---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# TaskAward Class

One selected bid\. Selection alone does not establish execution\.

```csharp
public sealed record TaskAward : System.IEquatable<CoAgentLib.Communication.TaskAward>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskAward

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[TaskAward](CoAgentLib.Communication.TaskAward.md 'CoAgentLib\.Communication\.TaskAward')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.Communication.TaskAward.TaskAward(string,string,int,System.Guid)'></a>

### TaskAward\(string, string, int, Guid\) Constructor

One selected bid\. Selection alone does not establish execution\.

```csharp
public TaskAward(string Peer, string TaskId, int Score, System.Guid ConversationId);
```

**Parameters**

<a name='CoAgentLib.Communication.TaskAward.TaskAward(string,string,int,System.Guid).Peer'></a>

`Peer` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The address of the selected participant\.

<a name='CoAgentLib.Communication.TaskAward.TaskAward(string,string,int,System.Guid).TaskId'></a>

`TaskId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The awarded task\.

<a name='CoAgentLib.Communication.TaskAward.TaskAward(string,string,int,System.Guid).Score'></a>

`Score` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The score that the participant bid\.

<a name='CoAgentLib.Communication.TaskAward.TaskAward(string,string,int,System.Guid).ConversationId'></a>

`ConversationId` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The conversation that carries the award\.

## Properties

<a name='CoAgentLib.Communication.TaskAward.ConversationId'></a>

### TaskAward\.ConversationId Property

The conversation that carries the award\.

```csharp
public System.Guid ConversationId { get; init; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

<a name='CoAgentLib.Communication.TaskAward.Peer'></a>

### TaskAward\.Peer Property

The address of the selected participant\.

```csharp
public string Peer { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Communication.TaskAward.Score'></a>

### TaskAward\.Score Property

The score that the participant bid\.

```csharp
public int Score { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.Communication.TaskAward.TaskId'></a>

### TaskAward\.TaskId Property

The awarded task\.

```csharp
public string TaskId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
