---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# ICommunicatingAgent&lt;TMessage\> Interface

Optional capability composed by agents that use this message type\.

```csharp
public interface ICommunicatingAgent<TMessage>
    where TMessage : class, CoAgentLib.Communication.IAgentMessage
```

**Type parameters**

<a name='CoAgentLib.Communication.ICommunicatingAgent_TMessage_.TMessage'></a>

`TMessage`

## Properties

<a name='CoAgentLib.Communication.ICommunicatingAgent_TMessage_.Communication'></a>

### ICommunicatingAgent&lt;TMessage\>\.Communication Property

The messaging endpoint of the agent\.

```csharp
CoAgentLib.Communication.CommunicationCapability<TMessage> Communication { get; }
```

**Property Value**

[CoAgentLib\.Communication\.CommunicationCapability&lt;](CoAgentLib.Communication.CommunicationCapability_TMessage_.md 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>')[TMessage](CoAgentLib.Communication.ICommunicatingAgent_TMessage_.md#CoAgentLib.Communication.ICommunicatingAgent_TMessage_.TMessage 'CoAgentLib\.Communication\.ICommunicatingAgent&lt;TMessage\>\.TMessage')[&gt;](CoAgentLib.Communication.CommunicationCapability_TMessage_.md 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>')
