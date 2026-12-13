---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# ReplayResult Class

The plans selected when one verified episode is replayed\.

```csharp
public sealed record ReplayResult : System.IEquatable<CoherenceFramework.CoMeta.ReplayResult>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ReplayResult

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ReplayResult](CoherenceFramework.CoMeta.ReplayResult.md 'CoherenceFramework\.CoMeta\.ReplayResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.ReplayResult.ReplayResult(System.Guid,System.Guid,string,string,string)'></a>

### ReplayResult\(Guid, Guid, string, string, string\) Constructor

The plans selected when one verified episode is replayed\.

```csharp
public ReplayResult(System.Guid EpisodeId, System.Guid OriginalRevision, string Expected, string? Baseline, string? Candidate);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ReplayResult.ReplayResult(System.Guid,System.Guid,string,string,string).EpisodeId'></a>

`EpisodeId` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The episode ID\.

<a name='CoherenceFramework.CoMeta.ReplayResult.ReplayResult(System.Guid,System.Guid,string,string,string).OriginalRevision'></a>

`OriginalRevision` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The revision that made the original decision\.

<a name='CoherenceFramework.CoMeta.ReplayResult.ReplayResult(System.Guid,System.Guid,string,string,string).Expected'></a>

`Expected` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The verified plan\.

<a name='CoherenceFramework.CoMeta.ReplayResult.ReplayResult(System.Guid,System.Guid,string,string,string).Baseline'></a>

`Baseline` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The plan selected by the installed composition, or null if none\.

<a name='CoherenceFramework.CoMeta.ReplayResult.ReplayResult(System.Guid,System.Guid,string,string,string).Candidate'></a>

`Candidate` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The plan selected by the proposed composition, or null if none\.

## Properties

<a name='CoherenceFramework.CoMeta.ReplayResult.Baseline'></a>

### ReplayResult\.Baseline Property

The plan selected by the installed composition, or null if none\.

```csharp
public string? Baseline { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ReplayResult.Candidate'></a>

### ReplayResult\.Candidate Property

The plan selected by the proposed composition, or null if none\.

```csharp
public string? Candidate { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ReplayResult.EpisodeId'></a>

### ReplayResult\.EpisodeId Property

The episode ID\.

```csharp
public System.Guid EpisodeId { get; init; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

<a name='CoherenceFramework.CoMeta.ReplayResult.Expected'></a>

### ReplayResult\.Expected Property

The verified plan\.

```csharp
public string Expected { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ReplayResult.OriginalRevision'></a>

### ReplayResult\.OriginalRevision Property

The revision that made the original decision\.

```csharp
public System.Guid OriginalRevision { get; init; }
```

**Property Value**

[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')
