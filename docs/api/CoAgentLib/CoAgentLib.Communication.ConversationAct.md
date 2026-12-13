---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# ConversationAct Enum

The purpose of a message in a conversation\.

```csharp
public enum ConversationAct
```

## Fields

<a name='CoAgentLib.Communication.ConversationAct.QueryIf'></a>

`QueryIf` 0

Ask whether a claim is true\.

<a name='CoAgentLib.Communication.ConversationAct.QueryRef'></a>

`QueryRef` 1

Ask for a value or object\.

<a name='CoAgentLib.Communication.ConversationAct.Request'></a>

`Request` 2

Ask the receiver to perform an action\.

<a name='CoAgentLib.Communication.ConversationAct.Agree'></a>

`Agree` 3

Accept a query or request before giving its result\.

<a name='CoAgentLib.Communication.ConversationAct.Inform'></a>

`Inform` 4

Report the answer or a completed action\.

<a name='CoAgentLib.Communication.ConversationAct.Refuse'></a>

`Refuse` 5

Decline the opening message\.

<a name='CoAgentLib.Communication.ConversationAct.Failure'></a>

`Failure` 6

Report that the attempt failed\.

<a name='CoAgentLib.Communication.ConversationAct.Cancel'></a>

`Cancel` 7

Withdraw a conversation as its initiator\.

<a name='CoAgentLib.Communication.ConversationAct.CallForProposal'></a>

`CallForProposal` 8

Invite the receiver to bid\.

<a name='CoAgentLib.Communication.ConversationAct.Propose'></a>

`Propose` 9

Submit a bid\.

<a name='CoAgentLib.Communication.ConversationAct.AcceptProposal'></a>

`AcceptProposal` 10

Accept a bid\.

<a name='CoAgentLib.Communication.ConversationAct.RejectProposal'></a>

`RejectProposal` 11

Reject a bid\.
