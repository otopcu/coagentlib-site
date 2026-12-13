---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# ConversationManager Class

Tracks two\-party exchanges for one address on the agent's simulation clock\.

```csharp
public sealed class ConversationManager
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ConversationManager

## Remarks
Use from one agent loop\. Await each operation before the next, even when many
conversations are outstanding\. Only the transport callback writes to the inbox\.

## Constructors

<a name='CoAgentLib.Communication.ConversationManager.ConversationManager(CoAgentLib.Communication.CommunicationCapability_CoAgentLib.Communication.ConversationMessage_)'></a>

### ConversationManager\(CommunicationCapability&lt;ConversationMessage\>\) Constructor

Creates a manager that sends through an endpoint\.

```csharp
public ConversationManager(CoAgentLib.Communication.CommunicationCapability<CoAgentLib.Communication.ConversationMessage> endpoint);
```

**Parameters**

<a name='CoAgentLib.Communication.ConversationManager.ConversationManager(CoAgentLib.Communication.CommunicationCapability_CoAgentLib.Communication.ConversationMessage_).endpoint'></a>

`endpoint` [CoAgentLib\.Communication\.CommunicationCapability&lt;](CoAgentLib.Communication.CommunicationCapability_TMessage_.md 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>')[ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')[&gt;](CoAgentLib.Communication.CommunicationCapability_TMessage_.md 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>')

The endpoint of the agent\.

<a name='CoAgentLib.Communication.ConversationManager.ConversationManager(string,System.Func_CoAgentLib.Communication.ConversationMessage,System.Threading.CancellationToken,System.Threading.Tasks.Task_)'></a>

### ConversationManager\(string, Func&lt;ConversationMessage,CancellationToken,Task\>\) Constructor

Creates a manager with a custom send function\.

```csharp
public ConversationManager(string address, System.Func<CoAgentLib.Communication.ConversationMessage,System.Threading.CancellationToken,System.Threading.Tasks.Task> send);
```

**Parameters**

<a name='CoAgentLib.Communication.ConversationManager.ConversationManager(string,System.Func_CoAgentLib.Communication.ConversationMessage,System.Threading.CancellationToken,System.Threading.Tasks.Task_).address'></a>

`address` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The address of the agent\.

<a name='CoAgentLib.Communication.ConversationManager.ConversationManager(string,System.Func_CoAgentLib.Communication.ConversationMessage,System.Threading.CancellationToken,System.Threading.Tasks.Task_).send'></a>

`send` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-3 'System\.Func\`3')[ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-3 'System\.Func\`3')[System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-3 'System\.Func\`3')[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-3 'System\.Func\`3')

Sends a message over the transport\.

## Properties

<a name='CoAgentLib.Communication.ConversationManager.Address'></a>

### ConversationManager\.Address Property

The address of the agent\.

```csharp
public string Address { get; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Communication.ConversationManager.Now'></a>

### ConversationManager\.Now Property

The current time on the conversation clock\.

```csharp
public System.TimeSpan Now { get; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.Communication.ConversationManager.this[System.Guid]'></a>

### ConversationManager\.this\[Guid\] Property

Gets a conversation by ID\. Throws if the ID is unknown\.

```csharp
public CoAgentLib.Communication.Conversation this[System.Guid id] { get; }
```

**Parameters**

<a name='CoAgentLib.Communication.ConversationManager.this[System.Guid].id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The conversation ID\.

**Property Value**

[Conversation](CoAgentLib.Communication.Conversation.md 'CoAgentLib\.Communication\.Conversation')

## Methods

<a name='CoAgentLib.Communication.ConversationManager.AdvanceTo(System.TimeSpan)'></a>

### ConversationManager\.AdvanceTo\(TimeSpan\) Method

Call before processing the inbox on every tick\. The deadline is exclusive\.

```csharp
public void AdvanceTo(System.TimeSpan now);
```

**Parameters**

<a name='CoAgentLib.Communication.ConversationManager.AdvanceTo(System.TimeSpan).now'></a>

`now` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.Communication.ConversationManager.CancelAsync(System.Guid,string,System.Threading.CancellationToken)'></a>

### ConversationManager\.CancelAsync\(Guid, string, CancellationToken\) Method

Withdraws a conversation that this agent opened\.

```csharp
public System.Threading.Tasks.Task<CoAgentLib.Communication.ConversationMessage> CancelAsync(System.Guid id, string reason, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoAgentLib.Communication.ConversationManager.CancelAsync(System.Guid,string,System.Threading.CancellationToken).id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The conversation ID\.

<a name='CoAgentLib.Communication.ConversationManager.CancelAsync(System.Guid,string,System.Threading.CancellationToken).reason'></a>

`reason` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The reason for the cancellation\.

<a name='CoAgentLib.Communication.ConversationManager.CancelAsync(System.Guid,string,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancels the send\.

**Returns**

[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')<br>
The sent message\.

<a name='CoAgentLib.Communication.ConversationManager.Forget(System.Guid)'></a>

### ConversationManager\.Forget\(Guid\) Method

Release a snapshot after its deadline, when replay can no longer reopen it\.

```csharp
public bool Forget(System.Guid id);
```

**Parameters**

<a name='CoAgentLib.Communication.ConversationManager.Forget(System.Guid).id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.Communication.ConversationManager.Receive(CoAgentLib.Communication.ConversationMessage)'></a>

### ConversationManager\.Receive\(ConversationMessage\) Method

Process one decoded message at Now\. Rejected messages never change a conversation\.

```csharp
public CoAgentLib.Communication.ConversationResult Receive(CoAgentLib.Communication.ConversationMessage message);
```

**Parameters**

<a name='CoAgentLib.Communication.ConversationManager.Receive(CoAgentLib.Communication.ConversationMessage).message'></a>

`message` [ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')

**Returns**

[ConversationResult](CoAgentLib.Communication.ConversationResult.md 'CoAgentLib\.Communication\.ConversationResult')

<a name='CoAgentLib.Communication.ConversationManager.ReplyAsync(System.Guid,CoAgentLib.Communication.ConversationAct,string,System.Threading.CancellationToken)'></a>

### ConversationManager\.ReplyAsync\(Guid, ConversationAct, string, CancellationToken\) Method

Sends the next message of an active conversation\. Use CancelAsync to cancel\.

```csharp
public System.Threading.Tasks.Task<CoAgentLib.Communication.ConversationMessage> ReplyAsync(System.Guid id, CoAgentLib.Communication.ConversationAct act, string content, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoAgentLib.Communication.ConversationManager.ReplyAsync(System.Guid,CoAgentLib.Communication.ConversationAct,string,System.Threading.CancellationToken).id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The conversation ID\.

<a name='CoAgentLib.Communication.ConversationManager.ReplyAsync(System.Guid,CoAgentLib.Communication.ConversationAct,string,System.Threading.CancellationToken).act'></a>

`act` [ConversationAct](CoAgentLib.Communication.ConversationAct.md 'CoAgentLib\.Communication\.ConversationAct')

The act allowed for this side in the current state\.

<a name='CoAgentLib.Communication.ConversationManager.ReplyAsync(System.Guid,CoAgentLib.Communication.ConversationAct,string,System.Threading.CancellationToken).content'></a>

`content` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The message content\.

<a name='CoAgentLib.Communication.ConversationManager.ReplyAsync(System.Guid,CoAgentLib.Communication.ConversationAct,string,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancels the send\.

**Returns**

[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')<br>
The sent message\.

<a name='CoAgentLib.Communication.ConversationManager.StartAsync(string,CoAgentLib.Communication.ConversationAct,string,System.TimeSpan,System.Threading.CancellationToken)'></a>

### ConversationManager\.StartAsync\(string, ConversationAct, string, TimeSpan, CancellationToken\) Method

Opens a conversation with a query, request or call for proposals\.

```csharp
public System.Threading.Tasks.Task<CoAgentLib.Communication.ConversationMessage> StartAsync(string receiver, CoAgentLib.Communication.ConversationAct act, string content, System.TimeSpan replyBy, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoAgentLib.Communication.ConversationManager.StartAsync(string,CoAgentLib.Communication.ConversationAct,string,System.TimeSpan,System.Threading.CancellationToken).receiver'></a>

`receiver` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The address of the peer\.

<a name='CoAgentLib.Communication.ConversationManager.StartAsync(string,CoAgentLib.Communication.ConversationAct,string,System.TimeSpan,System.Threading.CancellationToken).act'></a>

`act` [ConversationAct](CoAgentLib.Communication.ConversationAct.md 'CoAgentLib\.Communication\.ConversationAct')

The opening act\.

<a name='CoAgentLib.Communication.ConversationManager.StartAsync(string,CoAgentLib.Communication.ConversationAct,string,System.TimeSpan,System.Threading.CancellationToken).content'></a>

`content` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The message content\.

<a name='CoAgentLib.Communication.ConversationManager.StartAsync(string,CoAgentLib.Communication.ConversationAct,string,System.TimeSpan,System.Threading.CancellationToken).replyBy'></a>

`replyBy` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The exclusive deadline for the exchange\.

<a name='CoAgentLib.Communication.ConversationManager.StartAsync(string,CoAgentLib.Communication.ConversationAct,string,System.TimeSpan,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancels the send\.

**Returns**

[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')<br>
The opening message\.

<a name='CoAgentLib.Communication.ConversationManager.TryGet(System.Guid,CoAgentLib.Communication.Conversation)'></a>

### ConversationManager\.TryGet\(Guid, Conversation\) Method

Looks up a conversation by ID\.

```csharp
public bool TryGet(System.Guid id, out CoAgentLib.Communication.Conversation? conversation);
```

**Parameters**

<a name='CoAgentLib.Communication.ConversationManager.TryGet(System.Guid,CoAgentLib.Communication.Conversation).id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The conversation ID\.

<a name='CoAgentLib.Communication.ConversationManager.TryGet(System.Guid,CoAgentLib.Communication.Conversation).conversation'></a>

`conversation` [Conversation](CoAgentLib.Communication.Conversation.md 'CoAgentLib\.Communication\.Conversation')

The conversation, or null if the ID is unknown\.

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
True if the conversation exists\.
