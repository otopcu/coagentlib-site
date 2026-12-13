---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PersistenceEstimate Struct

Observed transitions after a specified run of consecutive supporting windows\.

```csharp
public readonly record struct PersistenceEstimate : System.IEquatable<CoAgentLib.PersistenceEstimate>
```

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PersistenceEstimate.PersistenceEstimate(int,int)'></a>

### PersistenceEstimate\(int, int\) Constructor

Observed transitions after a specified run of consecutive supporting windows\.

```csharp
public PersistenceEstimate(int Continued, int Ended);
```

**Parameters**

<a name='CoAgentLib.PersistenceEstimate.PersistenceEstimate(int,int).Continued'></a>

`Continued` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The number of runs that continued\.

<a name='CoAgentLib.PersistenceEstimate.PersistenceEstimate(int,int).Ended'></a>

`Ended` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The number of runs that ended\.

## Properties

<a name='CoAgentLib.PersistenceEstimate.Continued'></a>

### PersistenceEstimate\.Continued Property

The number of runs that continued\.

```csharp
public int Continued { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.PersistenceEstimate.Ended'></a>

### PersistenceEstimate\.Ended Property

The number of runs that ended\.

```csharp
public int Ended { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.PersistenceEstimate.Probability'></a>

### PersistenceEstimate\.Probability Property

The estimated continuation probability under a uniform prior\.

```csharp
public double Probability { get; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
