---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.HLA](index.md 'index') / [CoherenceFramework\.HlaAgent\.FipaAcl](index.md#CoherenceFramework.HlaAgent.FipaAcl 'CoherenceFramework\.HlaAgent\.FipaAcl')

# FipaConversation Class

Opt\-in conversation profile over the unchanged seven ACL parameters\.

```csharp
public static class FipaConversation
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → FipaConversation

## Fields

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaConversation.Language'></a>

### FipaConversation\.Language Field

The content language of this profile\.

```csharp
public const string Language = "application/json";
```

**Field Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaConversation.Ontology'></a>

### FipaConversation\.Ontology Field

The ontology value of this profile\.

```csharp
public const string Ontology = "CoAgent.Conversation";
```

**Field Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaConversation.Protocol'></a>

### FipaConversation\.Protocol Field

The protocol value that identifies this profile\.

```csharp
public const string Protocol = "coagent.conversation.v1";
```

**Field Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaConversation.CreateManager(CoAgentLib.Communication.CommunicationCapability_CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage_)'></a>

### FipaConversation\.CreateManager\(CommunicationCapability&lt;FipaAclMessage\>\) Method

Creates a conversation manager that sends through an ACL endpoint\.

```csharp
public static CoAgentLib.Communication.ConversationManager CreateManager(CoAgentLib.Communication.CommunicationCapability<CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage> endpoint);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaConversation.CreateManager(CoAgentLib.Communication.CommunicationCapability_CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage_).endpoint'></a>

`endpoint` [CoAgentLib\.Communication\.CommunicationCapability&lt;](../CoAgentLib/CoAgentLib.Communication.CommunicationCapability_TMessage_.md 'CoAgentLib\.Communication\.CommunicationCapability\`1')[FipaAclMessage](CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclMessage')[&gt;](../CoAgentLib/CoAgentLib.Communication.CommunicationCapability_TMessage_.md 'CoAgentLib\.Communication\.CommunicationCapability\`1')

The ACL endpoint of the agent\.

**Returns**

[ConversationManager](../CoAgentLib/CoAgentLib.Communication.ConversationManager.md 'CoAgentLib\.Communication\.ConversationManager')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaConversation.Encode(CoAgentLib.Communication.ConversationMessage)'></a>

### FipaConversation\.Encode\(ConversationMessage\) Method

Encodes a conversation message as an ACL message\.

```csharp
public static CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage Encode(CoAgentLib.Communication.ConversationMessage message);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaConversation.Encode(CoAgentLib.Communication.ConversationMessage).message'></a>

`message` [ConversationMessage](../CoAgentLib/CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')

The message to encode\.

**Returns**

[FipaAclMessage](CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclMessage')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaConversation.TryRead(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,CoAgentLib.Communication.ConversationMessage)'></a>

### FipaConversation\.TryRead\(FipaAclMessage, ConversationMessage\) Method

Decodes an ACL message that uses this profile\.

```csharp
public static bool TryRead(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage message, out CoAgentLib.Communication.ConversationMessage? decoded);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaConversation.TryRead(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,CoAgentLib.Communication.ConversationMessage).message'></a>

`message` [FipaAclMessage](CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclMessage')

The received ACL message\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaConversation.TryRead(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,CoAgentLib.Communication.ConversationMessage).decoded'></a>

`decoded` [ConversationMessage](../CoAgentLib/CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage')

The conversation message, or null if the message does not fit the profile\.

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
True if the message was decoded\.
