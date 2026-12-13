---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# ConversationMessage Class

All follow\-ups reference the opening message, including the result after an agreement\.

```csharp
public sealed record ConversationMessage : CoAgentLib.Communication.IAgentMessage, System.IEquatable<CoAgentLib.Communication.ConversationMessage>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ConversationMessage

Implements [IAgentMessage](CoAgentLib.Communication.IAgentMessage.md 'CoAgentLib\.Communication\.IAgentMessage'), [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.Communication.ConversationMessage.ConversationMessage(string,string,System.Guid,System.Guid,System.Nullable_System.Guid_,System.TimeSpan,CoAgentLib.Communication.ConversationAct,string)'></a>

### ConversationMessage\(string, string, Guid, Guid, Nullable&lt;Guid\>, TimeSpan, ConversationAct, string\) Constructor

All follow\-ups reference the opening message, including the result after an agreement\.

```csharp
public ConversationMessage(string Sender, string Receiver, System.Guid ConversationId, System.Guid MessageId, System.Nullable<System.Guid> InReplyTo, System.TimeSpan ReplyBy, CoAgentLib.Communication.ConversationAct Act, string Content);
```

**Parameters**

<a name='CoAgentLib.Communication.ConversationMessage.ConversationMessage(string,string,System.Guid,System.Guid,System.Nullable_System.Guid_,System.TimeSpan,CoAgentLib.Communication.ConversationAct,string).Sender'></a>

`Sender` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The address of the sender\.

<a name='CoAgentLib.Communication.ConversationMessage.ConversationMessage(string,string,System.Guid,System.Guid,System.Nullable_System.Guid_,System.TimeSpan,CoAgentLib.Communication.ConversationAct,string).Receiver'></a>

`Receiver` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The address of the receiver\.

<a name='CoAgentLib.Communication.ConversationMessage.ConversationMessage(string,string,System.Guid,System.Guid,System.Nullable_System.Guid_,System.TimeSpan,CoAgentLib.Communication.ConversationAct,string).ConversationId'></a>

`ConversationId` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The conversation ID\.

<a name='CoAgentLib.Communication.ConversationMessage.ConversationMessage(string,string,System.Guid,System.Guid,System.Nullable_System.Guid_,System.TimeSpan,CoAgentLib.Communication.ConversationAct,string).MessageId'></a>

`MessageId` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The unique message ID\.

<a name='CoAgentLib.Communication.ConversationMessage.ConversationMessage(string,string,System.Guid,System.Guid,System.Nullable_System.Guid_,System.TimeSpan,CoAgentLib.Communication.ConversationAct,string).InReplyTo'></a>

`InReplyTo` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The ID of the opening message, or null if this message opens the conversation\.

<a name='CoAgentLib.Communication.ConversationMessage.ConversationMessage(string,string,System.Guid,System.Guid,System.Nullable_System.Guid_,System.TimeSpan,CoAgentLib.Communication.ConversationAct,string).ReplyBy'></a>

`ReplyBy` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The exclusive deadline on the simulation clock\.

<a name='CoAgentLib.Communication.ConversationMessage.ConversationMessage(string,string,System.Guid,System.Guid,System.Nullable_System.Guid_,System.TimeSpan,CoAgentLib.Communication.ConversationAct,string).Act'></a>

`Act` [ConversationAct](CoAgentLib.Communication.ConversationAct.md 'CoAgentLib\.Communication\.ConversationAct')

The purpose of the message\.

<a name='CoAgentLib.Communication.ConversationMessage.ConversationMessage(string,string,System.Guid,System.Guid,System.Nullable_System.Guid_,System.TimeSpan,CoAgentLib.Communication.ConversationAct,string).Content'></a>

`Content` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The message content\.

## Properties

<a name='CoAgentLib.Communication.ConversationMessage.Act'></a>

### ConversationMessage\.Act Property

The purpose of the message\.

```csharp
public CoAgentLib.Communication.ConversationAct Act { get; init; }
```

**Property Value**

[ConversationAct](CoAgentLib.Communication.ConversationAct.md 'CoAgentLib\.Communication\.ConversationAct')

<a name='CoAgentLib.Communication.ConversationMessage.Content'></a>

### ConversationMessage\.Content Property

The message content\.

```csharp
public string Content { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Communication.ConversationMessage.ConversationId'></a>

### ConversationMessage\.ConversationId Property

The conversation ID\.

```csharp
public System.Guid ConversationId { get; init; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

<a name='CoAgentLib.Communication.ConversationMessage.InReplyTo'></a>

### ConversationMessage\.InReplyTo Property

The ID of the opening message, or null if this message opens the conversation\.

```csharp
public System.Nullable<System.Guid> InReplyTo { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoAgentLib.Communication.ConversationMessage.IsOpening'></a>

### ConversationMessage\.IsOpening Property

True if the act opens a conversation\.

```csharp
public bool IsOpening { get; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.Communication.ConversationMessage.MessageId'></a>

### ConversationMessage\.MessageId Property

The unique message ID\.

```csharp
public System.Guid MessageId { get; init; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

<a name='CoAgentLib.Communication.ConversationMessage.Receiver'></a>

### ConversationMessage\.Receiver Property

The address of the receiver\.

```csharp
public string Receiver { get; init; }
```

Implements [Receiver](CoAgentLib.Communication.IAgentMessage.md#CoAgentLib.Communication.IAgentMessage.Receiver 'CoAgentLib\.Communication\.IAgentMessage\.Receiver')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Communication.ConversationMessage.ReplyBy'></a>

### ConversationMessage\.ReplyBy Property

The exclusive deadline on the simulation clock\.

```csharp
public System.TimeSpan ReplyBy { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.Communication.ConversationMessage.Sender'></a>

### ConversationMessage\.Sender Property

The address of the sender\.

```csharp
public string Sender { get; init; }
```

Implements [Sender](CoAgentLib.Communication.IAgentMessage.md#CoAgentLib.Communication.IAgentMessage.Sender 'CoAgentLib\.Communication\.IAgentMessage\.Sender')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoAgentLib.Communication.ConversationMessage.Validate()'></a>

### ConversationMessage\.Validate\(\) Method

Checks the addresses, references, deadline and content\. Throws an ArgumentException if a field is invalid\.

```csharp
public void Validate();
```

Implements [Validate\(\)](CoAgentLib.Communication.IAgentMessage.md#CoAgentLib.Communication.IAgentMessage.Validate() 'CoAgentLib\.Communication\.IAgentMessage\.Validate\(\)')
