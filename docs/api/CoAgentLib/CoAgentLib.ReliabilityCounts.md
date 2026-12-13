---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ReliabilityCounts Struct

Evidence counts for the correctness of a binary prediction, with a uniform prior\.

```csharp
public readonly record struct ReliabilityCounts : System.IEquatable<CoAgentLib.ReliabilityCounts>
```

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ReliabilityCounts](CoAgentLib.ReliabilityCounts.md 'CoAgentLib\.ReliabilityCounts')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ReliabilityCounts.ReliabilityCounts(int,int)'></a>

### ReliabilityCounts\(int, int\) Constructor

Evidence counts for the correctness of a binary prediction, with a uniform prior\.

```csharp
public ReliabilityCounts(int Correct, int Wrong);
```

**Parameters**

<a name='CoAgentLib.ReliabilityCounts.ReliabilityCounts(int,int).Correct'></a>

`Correct` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The number of correct predictions\.

<a name='CoAgentLib.ReliabilityCounts.ReliabilityCounts(int,int).Wrong'></a>

`Wrong` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The number of wrong predictions\.

## Properties

<a name='CoAgentLib.ReliabilityCounts.Correct'></a>

### ReliabilityCounts\.Correct Property

The number of correct predictions\.

```csharp
public int Correct { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.ReliabilityCounts.Count'></a>

### ReliabilityCounts\.Count Property

The total number of verified predictions\.

```csharp
public int Count { get; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.ReliabilityCounts.PosteriorMean'></a>

### ReliabilityCounts\.PosteriorMean Property

The posterior mean probability of a correct prediction\.

```csharp
public double PosteriorMean { get; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.ReliabilityCounts.Wrong'></a>

### ReliabilityCounts\.Wrong Property

The number of wrong predictions\.

```csharp
public int Wrong { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')
