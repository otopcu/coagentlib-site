---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# CoherenceDrivenCommunication Class

One decision's sequential query budget\. Use on the same loop as the conversation manager\.

```csharp
public sealed class CoherenceDrivenCommunication
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CoherenceDrivenCommunication

## Constructors

<a name='CoAgentLib.Communication.CoherenceDrivenCommunication.CoherenceDrivenCommunication(CoAgentLib.Communication.ConversationManager,System.Collections.Generic.IEnumerable_CoAgentLib.Communication.QuerySource_,int)'></a>

### CoherenceDrivenCommunication\(ConversationManager, IEnumerable&lt;QuerySource\>, int\) Constructor

Creates a query session for one decision\.

```csharp
public CoherenceDrivenCommunication(CoAgentLib.Communication.ConversationManager manager, System.Collections.Generic.IEnumerable<CoAgentLib.Communication.QuerySource> sources, int budget);
```

**Parameters**

<a name='CoAgentLib.Communication.CoherenceDrivenCommunication.CoherenceDrivenCommunication(CoAgentLib.Communication.ConversationManager,System.Collections.Generic.IEnumerable_CoAgentLib.Communication.QuerySource_,int).manager'></a>

`manager` [ConversationManager](CoAgentLib.Communication.ConversationManager.md 'CoAgentLib\.Communication\.ConversationManager')

The conversation manager that sends the queries\.

<a name='CoAgentLib.Communication.CoherenceDrivenCommunication.CoherenceDrivenCommunication(CoAgentLib.Communication.ConversationManager,System.Collections.Generic.IEnumerable_CoAgentLib.Communication.QuerySource_,int).sources'></a>

`sources` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[QuerySource](CoAgentLib.Communication.QuerySource.md 'CoAgentLib\.Communication\.QuerySource')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The peers that can answer, with distinct peer and claim pairs\.

<a name='CoAgentLib.Communication.CoherenceDrivenCommunication.CoherenceDrivenCommunication(CoAgentLib.Communication.ConversationManager,System.Collections.Generic.IEnumerable_CoAgentLib.Communication.QuerySource_,int).budget'></a>

`budget` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The total query budget\.

## Properties

<a name='CoAgentLib.Communication.CoherenceDrivenCommunication.LastPolicy'></a>

### CoherenceDrivenCommunication\.LastPolicy Property

The policy computed by the latest call to AskNextAsync\.

```csharp
public CoAgentLib.InquiryPolicy? LastPolicy { get; }
```

**Property Value**

[InquiryPolicy](CoAgentLib.InquiryPolicy.md 'CoAgentLib\.InquiryPolicy')

<a name='CoAgentLib.Communication.CoherenceDrivenCommunication.RemainingBudget'></a>

### CoherenceDrivenCommunication\.RemainingBudget Property

The budget left for further queries\.

```csharp
public int RemainingBudget { get; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

## Methods

<a name='CoAgentLib.Communication.CoherenceDrivenCommunication.AskNextAsync(CoAgentLib.DecisionContext,System.Func_CoAgentLib.DecisionContext,string_,System.TimeSpan,System.Threading.CancellationToken)'></a>

### CoherenceDrivenCommunication\.AskNextAsync\(DecisionContext, Func&lt;DecisionContext,string\>, TimeSpan, CancellationToken\) Method

Send at most one QueryIf\. Null means act on the current record\.
Supply a pure plan preview and a fresh context after interpreting each terminal response\.
Each peer/claim pair can be attempted once\. Refusal and timeout still consume the cost\.

```csharp
public System.Threading.Tasks.Task<CoAgentLib.Communication.ConversationMessage?> AskNextAsync(CoAgentLib.DecisionContext context, System.Func<CoAgentLib.DecisionContext,string?> select, System.TimeSpan replyBy, System.Threading.CancellationToken ct=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoAgentLib.Communication.CoherenceDrivenCommunication.AskNextAsync(CoAgentLib.DecisionContext,System.Func_CoAgentLib.DecisionContext,string_,System.TimeSpan,System.Threading.CancellationToken).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.Communication.CoherenceDrivenCommunication.AskNextAsync(CoAgentLib.DecisionContext,System.Func_CoAgentLib.DecisionContext,string_,System.TimeSpan,System.Threading.CancellationToken).select'></a>

`select` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

<a name='CoAgentLib.Communication.CoherenceDrivenCommunication.AskNextAsync(CoAgentLib.DecisionContext,System.Func_CoAgentLib.DecisionContext,string_,System.TimeSpan,System.Threading.CancellationToken).replyBy'></a>

`replyBy` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.Communication.CoherenceDrivenCommunication.AskNextAsync(CoAgentLib.DecisionContext,System.Func_CoAgentLib.DecisionContext,string_,System.TimeSpan,System.Threading.CancellationToken).ct'></a>

`ct` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

**Returns**

[System\.Threading\.Tasks\.Task&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')[ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task-1 'System\.Threading\.Tasks\.Task\`1')
