---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# Conversation Class

An immutable view of one endpoint's conversation\.

```csharp
public sealed record Conversation : System.IEquatable<CoAgentLib.Communication.Conversation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → Conversation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[Conversation](CoAgentLib.Communication.Conversation.md 'CoAgentLib\.Communication\.Conversation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.Communication.Conversation.Conversation(CoAgentLib.Communication.ConversationMessage,CoAgentLib.Communication.ConversationStatus,CoAgentLib.Communication.ConversationMessage)'></a>

### Conversation\(ConversationMessage, ConversationStatus, ConversationMessage\) Constructor

An immutable view of one endpoint's conversation\.

```csharp
public Conversation(CoAgentLib.Communication.ConversationMessage Opening, CoAgentLib.Communication.ConversationStatus Status, CoAgentLib.Communication.ConversationMessage? LastReply);
```

**Parameters**

<a name='CoAgentLib.Communication.Conversation.Conversation(CoAgentLib.Communication.ConversationMessage,CoAgentLib.Communication.ConversationStatus,CoAgentLib.Communication.ConversationMessage).Opening'></a>

`Opening` [ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')

The opening message\.

<a name='CoAgentLib.Communication.Conversation.Conversation(CoAgentLib.Communication.ConversationMessage,CoAgentLib.Communication.ConversationStatus,CoAgentLib.Communication.ConversationMessage).Status'></a>

`Status` [ConversationStatus](CoAgentLib.Communication.ConversationStatus.md 'CoAgentLib\.Communication\.ConversationStatus')

The current state\.

<a name='CoAgentLib.Communication.Conversation.Conversation(CoAgentLib.Communication.ConversationMessage,CoAgentLib.Communication.ConversationStatus,CoAgentLib.Communication.ConversationMessage).LastReply'></a>

`LastReply` [ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')

The latest follow\-up, or null if there is none\.

## Properties

<a name='CoAgentLib.Communication.Conversation.IsActive'></a>

### Conversation\.IsActive Property

True while further messages are expected\.

```csharp
public bool IsActive { get; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.Communication.Conversation.LastReply'></a>

### Conversation\.LastReply Property

The latest follow\-up, or null if there is none\.

```csharp
public CoAgentLib.Communication.ConversationMessage? LastReply { get; init; }
```

**Property Value**

[ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')

<a name='CoAgentLib.Communication.Conversation.Opening'></a>

### Conversation\.Opening Property

The opening message\.

```csharp
public CoAgentLib.Communication.ConversationMessage Opening { get; init; }
```

**Property Value**

[ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')

<a name='CoAgentLib.Communication.Conversation.Status'></a>

### Conversation\.Status Property

The current state\.

```csharp
public CoAgentLib.Communication.ConversationStatus Status { get; init; }
```

**Property Value**

[ConversationStatus](CoAgentLib.Communication.ConversationStatus.md 'CoAgentLib\.Communication\.ConversationStatus')
