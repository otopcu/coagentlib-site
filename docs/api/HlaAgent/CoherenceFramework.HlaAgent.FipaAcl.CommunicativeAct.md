---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.HLA](index.md 'index') / [CoherenceFramework\.HlaAgent\.FipaAcl](index.md#CoherenceFramework.HlaAgent.FipaAcl 'CoherenceFramework\.HlaAgent\.FipaAcl')

# CommunicativeAct Enum

Communicative acts and their numeric values in the FIPA ACL FOM\.

```csharp
public enum CommunicativeAct : System.Int16
```

## Fields

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.AcceptProposal'></a>

`AcceptProposal` 0

Accept a proposal\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Agree'></a>

`Agree` 1

Agree to perform a requested action\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Cancel'></a>

`Cancel` 2

Withdraw an earlier request\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.CallForProposal'></a>

`CallForProposal` 3

Invite proposals for an action\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Confirm'></a>

`Confirm` 4

Confirm a proposition that the receiver is unsure about\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Disconfirm'></a>

`Disconfirm` 5

State that a proposition the receiver may believe is false\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Failure'></a>

`Failure` 6

Report that an attempted action failed\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Inform'></a>

`Inform` 7

State that a proposition is true\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.InformIf'></a>

`InformIf` 8

State whether a proposition is true or false\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.NotUnderstood'></a>

`NotUnderstood` 9

Report that a message was not understood\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Propagate'></a>

`Propagate` 10

Ask the receiver to act on an embedded message and forward it\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Propose'></a>

`Propose` 11

Submit a proposal to perform an action\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Proxy'></a>

`Proxy` 12

Ask the receiver to forward an embedded message to selected agents\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.QueryIf'></a>

`QueryIf` 13

Ask whether a proposition is true\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.QueryRef'></a>

`QueryRef` 14

Ask for the object that matches a description\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Refuse'></a>

`Refuse` 15

Decline to perform an action\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.RejectProposal'></a>

`RejectProposal` 16

Reject a proposal\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Request'></a>

`Request` 17

Ask the receiver to perform an action\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.RequestWhen'></a>

`RequestWhen` 18

Ask for an action once a condition becomes true\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.RequestWhenever'></a>

`RequestWhenever` 19

Ask for an action each time a condition becomes true\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.Subscribe'></a>

`Subscribe` 20

Ask for a value and for later changes to it\.
