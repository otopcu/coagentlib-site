---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# DeliveryResult Enum

Outcome at the receiving endpoint\. Acceptance does not imply plan execution\.

```csharp
public enum DeliveryResult
```

## Fields

<a name='CoAgentLib.Communication.DeliveryResult.Ignored'></a>

`Ignored` 0

The message is addressed to another agent\.

<a name='CoAgentLib.Communication.DeliveryResult.InvalidMessage'></a>

`InvalidMessage` 1

The message failed validation\.

<a name='CoAgentLib.Communication.DeliveryResult.SenderMismatch'></a>

`SenderMismatch` 2

The claimed sender does not match the transport sender\.

<a name='CoAgentLib.Communication.DeliveryResult.InboxFull'></a>

`InboxFull` 3

The inbox has no free capacity\.

<a name='CoAgentLib.Communication.DeliveryResult.Closed'></a>

`Closed` 4

The endpoint is closed\.

<a name='CoAgentLib.Communication.DeliveryResult.Accepted'></a>

`Accepted` 5

The message was added to the inbox\.
