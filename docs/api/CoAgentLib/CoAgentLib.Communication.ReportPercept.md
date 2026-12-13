---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# ReportPercept Class

Provenance for an accepted report, including the sender from the transport envelope\.

```csharp
public sealed record ReportPercept : CoAgentLib.Percept, System.IEquatable<CoAgentLib.Communication.ReportPercept>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [Percept](../Agent/CoAgentLib.Percept.md 'CoAgentLib\.Percept') → ReportPercept

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ReportPercept](CoAgentLib.Communication.ReportPercept.md 'CoAgentLib\.Communication\.ReportPercept')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.Communication.ReportPercept.ReportPercept(string,CoAgentLib.Communication.EvidenceReport,System.TimeSpan)'></a>

### ReportPercept\(string, EvidenceReport, TimeSpan\) Constructor

Provenance for an accepted report, including the sender from the transport envelope\.

```csharp
public ReportPercept(string Sender, CoAgentLib.Communication.EvidenceReport Report, System.TimeSpan ReceivedAt);
```

**Parameters**

<a name='CoAgentLib.Communication.ReportPercept.ReportPercept(string,CoAgentLib.Communication.EvidenceReport,System.TimeSpan).Sender'></a>

`Sender` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The address of the reporting agent\.

<a name='CoAgentLib.Communication.ReportPercept.ReportPercept(string,CoAgentLib.Communication.EvidenceReport,System.TimeSpan).Report'></a>

`Report` [EvidenceReport](CoAgentLib.Communication.EvidenceReport.md 'CoAgentLib\.Communication\.EvidenceReport')

The accepted report\.

<a name='CoAgentLib.Communication.ReportPercept.ReportPercept(string,CoAgentLib.Communication.EvidenceReport,System.TimeSpan).ReceivedAt'></a>

`ReceivedAt` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The time at which the report was received\.

## Properties

<a name='CoAgentLib.Communication.ReportPercept.ObservationId'></a>

### ReportPercept\.ObservationId Property

The observation ID for this sender and claim\.

```csharp
public string ObservationId { get; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Communication.ReportPercept.ReceivedAt'></a>

### ReportPercept\.ReceivedAt Property

The time at which the report was received\.

```csharp
public System.TimeSpan ReceivedAt { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.Communication.ReportPercept.Report'></a>

### ReportPercept\.Report Property

The accepted report\.

```csharp
public CoAgentLib.Communication.EvidenceReport Report { get; init; }
```

**Property Value**

[EvidenceReport](CoAgentLib.Communication.EvidenceReport.md 'CoAgentLib\.Communication\.EvidenceReport')

<a name='CoAgentLib.Communication.ReportPercept.Sender'></a>

### ReportPercept\.Sender Property

The address of the reporting agent\.

```csharp
public string Sender { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
