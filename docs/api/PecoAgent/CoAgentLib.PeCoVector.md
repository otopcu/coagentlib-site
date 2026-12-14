---
Modified: 2026-12-14
---

[API reference](../index.md) / [PecoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PeCoVector Struct

A two\-dimensional position or velocity in the caller's coordinate frame\.

```csharp
public readonly record struct PeCoVector : System.IEquatable<CoAgentLib.PeCoVector>
```

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PeCoVector](CoAgentLib.PeCoVector.md 'CoAgentLib\.PeCoVector')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PeCoVector.PeCoVector(double,double)'></a>

### PeCoVector\(double, double\) Constructor

A two\-dimensional position or velocity in the caller's coordinate frame\.

```csharp
public PeCoVector(double X, double Y);
```

**Parameters**

<a name='CoAgentLib.PeCoVector.PeCoVector(double,double).X'></a>

`X` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The first coordinate\.

<a name='CoAgentLib.PeCoVector.PeCoVector(double,double).Y'></a>

`Y` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The second coordinate\.

## Properties

<a name='CoAgentLib.PeCoVector.X'></a>

### PeCoVector\.X Property

The first coordinate\.

```csharp
public double X { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.PeCoVector.Y'></a>

### PeCoVector\.Y Property

The second coordinate\.

```csharp
public double Y { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
