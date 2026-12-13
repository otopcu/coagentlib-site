---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# ConversationStatus Enum

The state of a conversation\.

```csharp
public enum ConversationStatus
```

## Fields

<a name='CoAgentLib.Communication.ConversationStatus.Pending'></a>

`Pending` 0

Waiting for the first reply\.

<a name='CoAgentLib.Communication.ConversationStatus.Agreed'></a>

`Agreed` 1

The request or proposal was accepted\.

<a name='CoAgentLib.Communication.ConversationStatus.Completed'></a>

`Completed` 2

The result was reported\.

<a name='CoAgentLib.Communication.ConversationStatus.Refused'></a>

`Refused` 3

The receiver declined\.

<a name='CoAgentLib.Communication.ConversationStatus.Failed'></a>

`Failed` 4

The attempt failed\.

<a name='CoAgentLib.Communication.ConversationStatus.Cancelled'></a>

`Cancelled` 5

The initiator withdrew\.

<a name='CoAgentLib.Communication.ConversationStatus.TimedOut'></a>

`TimedOut` 6

The deadline passed before the conversation ended\.

<a name='CoAgentLib.Communication.ConversationStatus.Proposed'></a>

`Proposed` 7

A bid is waiting for a decision\.

<a name='CoAgentLib.Communication.ConversationStatus.Rejected'></a>

`Rejected` 8

The bid was rejected\.
