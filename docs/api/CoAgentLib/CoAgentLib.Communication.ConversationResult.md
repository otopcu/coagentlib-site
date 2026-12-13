---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# ConversationResult Enum

The outcome of processing a received message\.

```csharp
public enum ConversationResult
```

## Fields

<a name='CoAgentLib.Communication.ConversationResult.Accepted'></a>

`Accepted` 0

The message updated the conversation\.

<a name='CoAgentLib.Communication.ConversationResult.Invalid'></a>

`Invalid` 1

The message failed validation\.

<a name='CoAgentLib.Communication.ConversationResult.Unknown'></a>

`Unknown` 2

The follow\-up refers to an unknown conversation\.

<a name='CoAgentLib.Communication.ConversationResult.Mismatch'></a>

`Mismatch` 3

The address or references do not match\.

<a name='CoAgentLib.Communication.ConversationResult.Duplicate'></a>

`Duplicate` 4

The message was already processed\.

<a name='CoAgentLib.Communication.ConversationResult.OutOfSequence'></a>

`OutOfSequence` 5

The act is not allowed in the current state\.

<a name='CoAgentLib.Communication.ConversationResult.Closed'></a>

`Closed` 6

The conversation has already ended\.

<a name='CoAgentLib.Communication.ConversationResult.Late'></a>

`Late` 7

The deadline has passed\.
