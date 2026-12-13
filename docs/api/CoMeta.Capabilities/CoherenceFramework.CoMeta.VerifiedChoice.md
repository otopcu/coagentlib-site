---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# VerifiedChoice Class

An independent reference for the correct plan choice\.

```csharp
public sealed record VerifiedChoice : System.IEquatable<CoherenceFramework.CoMeta.VerifiedChoice>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → VerifiedChoice

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[VerifiedChoice](CoherenceFramework.CoMeta.VerifiedChoice.md 'CoherenceFramework\.CoMeta\.VerifiedChoice')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.VerifiedChoice.VerifiedChoice(string,string)'></a>

### VerifiedChoice\(string, string\) Constructor

An independent reference for the correct plan choice\.

```csharp
public VerifiedChoice(string ExpectedPlan, string EvidenceId);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.VerifiedChoice.VerifiedChoice(string,string).ExpectedPlan'></a>

`ExpectedPlan` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The plan that should have been selected\.

<a name='CoherenceFramework.CoMeta.VerifiedChoice.VerifiedChoice(string,string).EvidenceId'></a>

`EvidenceId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The unique ID of the supporting evidence\.

## Properties

<a name='CoherenceFramework.CoMeta.VerifiedChoice.EvidenceId'></a>

### VerifiedChoice\.EvidenceId Property

The unique ID of the supporting evidence\.

```csharp
public string EvidenceId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.VerifiedChoice.ExpectedPlan'></a>

### VerifiedChoice\.ExpectedPlan Property

The plan that should have been selected\.

```csharp
public string ExpectedPlan { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
