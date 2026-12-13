---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# EvidenceReport Class

A time\-limited assertion on the shared simulation clock\. A correction has a new
report ID and a higher revision at the same observation time\.

```csharp
public sealed record EvidenceReport : System.IEquatable<CoAgentLib.Communication.EvidenceReport>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → EvidenceReport

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[EvidenceReport](CoAgentLib.Communication.EvidenceReport.md 'CoAgentLib\.Communication\.EvidenceReport')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.Communication.EvidenceReport.EvidenceReport(string,string,bool,System.TimeSpan,System.TimeSpan,long)'></a>

### EvidenceReport\(string, string, bool, TimeSpan, TimeSpan, long\) Constructor

A time\-limited assertion on the shared simulation clock\. A correction has a new
report ID and a higher revision at the same observation time\.

```csharp
public EvidenceReport(string Id, string ClaimId, bool Holds, System.TimeSpan ObservedAt, System.TimeSpan ExpiresAt, long Revision=0L);
```

**Parameters**

<a name='CoAgentLib.Communication.EvidenceReport.EvidenceReport(string,string,bool,System.TimeSpan,System.TimeSpan,long).Id'></a>

`Id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The unique report ID\.

<a name='CoAgentLib.Communication.EvidenceReport.EvidenceReport(string,string,bool,System.TimeSpan,System.TimeSpan,long).ClaimId'></a>

`ClaimId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the reported claim\.

<a name='CoAgentLib.Communication.EvidenceReport.EvidenceReport(string,string,bool,System.TimeSpan,System.TimeSpan,long).Holds'></a>

`Holds` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether the claim was observed to be true\.

<a name='CoAgentLib.Communication.EvidenceReport.EvidenceReport(string,string,bool,System.TimeSpan,System.TimeSpan,long).ObservedAt'></a>

`ObservedAt` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The time of the observation\.

<a name='CoAgentLib.Communication.EvidenceReport.EvidenceReport(string,string,bool,System.TimeSpan,System.TimeSpan,long).ExpiresAt'></a>

`ExpiresAt` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The time at which the report stops being valid\.

<a name='CoAgentLib.Communication.EvidenceReport.EvidenceReport(string,string,bool,System.TimeSpan,System.TimeSpan,long).Revision'></a>

`Revision` [System\.Int64](https://learn.microsoft.com/en-us/dotnet/api/system.int64 'System\.Int64')

The revision number at the same observation time\.

## Properties

<a name='CoAgentLib.Communication.EvidenceReport.ClaimId'></a>

### EvidenceReport\.ClaimId Property

The ID of the reported claim\.

```csharp
public string ClaimId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Communication.EvidenceReport.ExpiresAt'></a>

### EvidenceReport\.ExpiresAt Property

The time at which the report stops being valid\.

```csharp
public System.TimeSpan ExpiresAt { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.Communication.EvidenceReport.Holds'></a>

### EvidenceReport\.Holds Property

Whether the claim was observed to be true\.

```csharp
public bool Holds { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.Communication.EvidenceReport.Id'></a>

### EvidenceReport\.Id Property

The unique report ID\.

```csharp
public string Id { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Communication.EvidenceReport.IsValid'></a>

### EvidenceReport\.IsValid Property

True if the IDs, times and revision are valid\.

```csharp
public bool IsValid { get; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.Communication.EvidenceReport.ObservedAt'></a>

### EvidenceReport\.ObservedAt Property

The time of the observation\.

```csharp
public System.TimeSpan ObservedAt { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.Communication.EvidenceReport.Revision'></a>

### EvidenceReport\.Revision Property

The revision number at the same observation time\.

```csharp
public long Revision { get; init; }
```

**Property Value**

[System\.Int64](https://learn.microsoft.com/en-us/dotnet/api/system.int64 'System\.Int64')
