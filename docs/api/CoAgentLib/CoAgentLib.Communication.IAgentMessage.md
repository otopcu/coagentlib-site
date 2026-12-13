---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# IAgentMessage Interface

Implement on immutable messages\. Addresses are case\-sensitive within a session\.

```csharp
public interface IAgentMessage
```

Derived<br>
↳ [ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')

## Properties

<a name='CoAgentLib.Communication.IAgentMessage.Receiver'></a>

### IAgentMessage\.Receiver Property

The address of the receiving agent\.

```csharp
string Receiver { get; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Communication.IAgentMessage.Sender'></a>

### IAgentMessage\.Sender Property

The address of the sending agent\.

```csharp
string Sender { get; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoAgentLib.Communication.IAgentMessage.Validate()'></a>

### IAgentMessage\.Validate\(\) Method

Reject invalid protocol fields before sending or accepting a message\.

```csharp
void Validate();
```
