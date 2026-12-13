---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.HLA](index.md 'index') / [CoherenceFramework\.HlaAgent\.FipaAcl](index.md#CoherenceFramework.HlaAgent.FipaAcl 'CoherenceFramework\.HlaAgent\.FipaAcl')

# FipaAclMessage Class

Message carried by the FIPA ACL interaction\.

```csharp
public sealed record FipaAclMessage : CoAgentLib.Communication.IAgentMessage, System.IEquatable<CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → FipaAclMessage

Implements [IAgentMessage](../CoAgentLib/CoAgentLib.Communication.IAgentMessage.md 'CoAgentLib\.Communication\.IAgentMessage'), [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[FipaAclMessage](CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclMessage')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.FipaAclMessage(string,string,string,string,string,string,CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct)'></a>

### FipaAclMessage\(string, string, string, string, string, string, CommunicativeAct\) Constructor

Message carried by the FIPA ACL interaction\.

```csharp
public FipaAclMessage(string Content, string Ontology, string Language, string Protocol, string Receiver, string Sender, CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct Header);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.FipaAclMessage(string,string,string,string,string,string,CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct).Content'></a>

`Content` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The message content\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.FipaAclMessage(string,string,string,string,string,string,CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct).Ontology'></a>

`Ontology` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ontology that defines the content terms\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.FipaAclMessage(string,string,string,string,string,string,CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct).Language'></a>

`Language` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The content language\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.FipaAclMessage(string,string,string,string,string,string,CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct).Protocol'></a>

`Protocol` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The interaction protocol\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.FipaAclMessage(string,string,string,string,string,string,CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct).Receiver'></a>

`Receiver` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ACL address of the receiver\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.FipaAclMessage(string,string,string,string,string,string,CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct).Sender'></a>

`Sender` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ACL address of the sender\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.FipaAclMessage(string,string,string,string,string,string,CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct).Header'></a>

`Header` [CommunicativeAct](CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.CommunicativeAct')

The communicative act\.

## Properties

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.Content'></a>

### FipaAclMessage\.Content Property

The message content\.

```csharp
public string Content { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.Header'></a>

### FipaAclMessage\.Header Property

The communicative act\.

```csharp
public CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct Header { get; init; }
```

**Property Value**

[CommunicativeAct](CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.CommunicativeAct')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.Language'></a>

### FipaAclMessage\.Language Property

The content language\.

```csharp
public string Language { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.Ontology'></a>

### FipaAclMessage\.Ontology Property

The ontology that defines the content terms\.

```csharp
public string Ontology { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.Protocol'></a>

### FipaAclMessage\.Protocol Property

The interaction protocol\.

```csharp
public string Protocol { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.Receiver'></a>

### FipaAclMessage\.Receiver Property

The ACL address of the receiver\.

```csharp
public string Receiver { get; init; }
```

Implements [Receiver](../CoAgentLib/CoAgentLib.Communication.IAgentMessage.md#CoAgentLib.Communication.IAgentMessage.Receiver 'CoAgentLib\.Communication\.IAgentMessage\.Receiver')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.Sender'></a>

### FipaAclMessage\.Sender Property

The ACL address of the sender\.

```csharp
public string Sender { get; init; }
```

Implements [Sender](../CoAgentLib/CoAgentLib.Communication.IAgentMessage.md#CoAgentLib.Communication.IAgentMessage.Sender 'CoAgentLib\.Communication\.IAgentMessage\.Sender')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.Validate()'></a>

### FipaAclMessage\.Validate\(\) Method

Checks the addresses, required fields and communicative act\. Throws an ArgumentException if a field is invalid\.

```csharp
public void Validate();
```

Implements [Validate\(\)](../CoAgentLib/CoAgentLib.Communication.IAgentMessage.md#CoAgentLib.Communication.IAgentMessage.Validate() 'CoAgentLib\.Communication\.IAgentMessage\.Validate')
