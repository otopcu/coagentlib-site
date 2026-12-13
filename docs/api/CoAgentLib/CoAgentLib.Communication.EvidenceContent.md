---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# EvidenceContent Class

The same evidence body can be an unsolicited report or the content of a correlated Inform\.

```csharp
public static class EvidenceContent
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → EvidenceContent

## Methods

<a name='CoAgentLib.Communication.EvidenceContent.Encode(CoAgentLib.Communication.EvidenceReport)'></a>

### EvidenceContent\.Encode\(EvidenceReport\) Method

Encodes a valid report as JSON\.

```csharp
public static string Encode(CoAgentLib.Communication.EvidenceReport report);
```

**Parameters**

<a name='CoAgentLib.Communication.EvidenceContent.Encode(CoAgentLib.Communication.EvidenceReport).report'></a>

`report` [EvidenceReport](CoAgentLib.Communication.EvidenceReport.md 'CoAgentLib\.Communication\.EvidenceReport')

The report to encode\.

**Returns**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Communication.EvidenceContent.TryRead(string,CoAgentLib.Communication.EvidenceReport)'></a>

### EvidenceContent\.TryRead\(string, EvidenceReport\) Method

Decodes a report from JSON\.

```csharp
public static bool TryRead(string content, out CoAgentLib.Communication.EvidenceReport? report);
```

**Parameters**

<a name='CoAgentLib.Communication.EvidenceContent.TryRead(string,CoAgentLib.Communication.EvidenceReport).content'></a>

`content` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The JSON content\.

<a name='CoAgentLib.Communication.EvidenceContent.TryRead(string,CoAgentLib.Communication.EvidenceReport).report'></a>

`report` [EvidenceReport](CoAgentLib.Communication.EvidenceReport.md 'CoAgentLib\.Communication\.EvidenceReport')

The report, or null if the content is invalid\.

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
True if the content holds a valid report\.

<a name='CoAgentLib.Communication.EvidenceContent.TryReadAnswer(CoAgentLib.Communication.ConversationManager,System.Guid,CoAgentLib.Communication.EvidenceReport)'></a>

### EvidenceContent\.TryReadAnswer\(ConversationManager, Guid, EvidenceReport\) Method

Read a matched answer at the initiator\. The receiver still applies its evidence policy\.

```csharp
public static bool TryReadAnswer(CoAgentLib.Communication.ConversationManager manager, System.Guid id, out CoAgentLib.Communication.EvidenceReport? report);
```

**Parameters**

<a name='CoAgentLib.Communication.EvidenceContent.TryReadAnswer(CoAgentLib.Communication.ConversationManager,System.Guid,CoAgentLib.Communication.EvidenceReport).manager'></a>

`manager` [ConversationManager](CoAgentLib.Communication.ConversationManager.md 'CoAgentLib\.Communication\.ConversationManager')

<a name='CoAgentLib.Communication.EvidenceContent.TryReadAnswer(CoAgentLib.Communication.ConversationManager,System.Guid,CoAgentLib.Communication.EvidenceReport).id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

<a name='CoAgentLib.Communication.EvidenceContent.TryReadAnswer(CoAgentLib.Communication.ConversationManager,System.Guid,CoAgentLib.Communication.EvidenceReport).report'></a>

`report` [EvidenceReport](CoAgentLib.Communication.EvidenceReport.md 'CoAgentLib\.Communication\.EvidenceReport')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')
