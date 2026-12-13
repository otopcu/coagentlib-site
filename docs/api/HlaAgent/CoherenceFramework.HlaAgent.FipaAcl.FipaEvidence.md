---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.HLA](index.md 'index') / [CoherenceFramework\.HlaAgent\.FipaAcl](index.md#CoherenceFramework.HlaAgent.FipaAcl 'CoherenceFramework\.HlaAgent\.FipaAcl')

# FipaEvidence Class

Versioned CoAgent evidence profile carried in the existing seven\-field ACL interaction\.

```csharp
public static class FipaEvidence
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → FipaEvidence

## Fields

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaEvidence.Language'></a>

### FipaEvidence\.Language Field

The content language of this profile\.

```csharp
public const string Language = "application/json";
```

**Field Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaEvidence.Ontology'></a>

### FipaEvidence\.Ontology Field

The ontology value of this profile\.

```csharp
public const string Ontology = "CoAgent.Proposition";
```

**Field Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaEvidence.Protocol'></a>

### FipaEvidence\.Protocol Field

The protocol value that identifies this profile\.

```csharp
public const string Protocol = "coagent.evidence.v1";
```

**Field Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaEvidence.Inform(string,string,CoAgentLib.Communication.EvidenceReport)'></a>

### FipaEvidence\.Inform\(string, string, EvidenceReport\) Method

Creates an Inform message that carries an evidence report\.

```csharp
public static CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage Inform(string sender, string receiver, CoAgentLib.Communication.EvidenceReport report);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaEvidence.Inform(string,string,CoAgentLib.Communication.EvidenceReport).sender'></a>

`sender` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ACL address of the sender\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaEvidence.Inform(string,string,CoAgentLib.Communication.EvidenceReport).receiver'></a>

`receiver` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ACL address of the receiver\.

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaEvidence.Inform(string,string,CoAgentLib.Communication.EvidenceReport).report'></a>

`report` [EvidenceReport](../CoAgentLib/CoAgentLib.Communication.EvidenceReport.md 'CoAgentLib\.Communication\.EvidenceReport')

The report to send\.

**Returns**

[FipaAclMessage](CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclMessage')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaEvidence.TryRead(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,CoAgentLib.Communication.EvidenceReport)'></a>

### FipaEvidence\.TryRead\(FipaAclMessage, EvidenceReport\) Method

Read only well\-formed Inform messages in this profile\.
Sender and receiver remain on the ACL envelope\.

```csharp
public static bool TryRead(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage message, out CoAgentLib.Communication.EvidenceReport? report);
```

**Parameters**

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaEvidence.TryRead(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,CoAgentLib.Communication.EvidenceReport).message'></a>

`message` [FipaAclMessage](CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclMessage')

<a name='CoherenceFramework.HlaAgent.FipaAcl.FipaEvidence.TryRead(CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage,CoAgentLib.Communication.EvidenceReport).report'></a>

`report` [EvidenceReport](../CoAgentLib/CoAgentLib.Communication.EvidenceReport.md 'CoAgentLib\.Communication\.EvidenceReport')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')
