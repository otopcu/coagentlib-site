---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# BinaryCheck Class

A measurement of one currently unresolved proposition, with a positive acquisition cost\.

```csharp
public sealed record BinaryCheck : System.IEquatable<CoAgentLib.BinaryCheck>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → BinaryCheck

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[BinaryCheck](CoAgentLib.BinaryCheck.md 'CoAgentLib\.BinaryCheck')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.BinaryCheck.BinaryCheck(string,CoAgentLib.Proposition,int)'></a>

### BinaryCheck\(string, Proposition, int\) Constructor

A measurement of one currently unresolved proposition, with a positive acquisition cost\.

```csharp
public BinaryCheck(string Id, CoAgentLib.Proposition Claim, int Cost);
```

**Parameters**

<a name='CoAgentLib.BinaryCheck.BinaryCheck(string,CoAgentLib.Proposition,int).Id'></a>

`Id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The unique check ID\.

<a name='CoAgentLib.BinaryCheck.BinaryCheck(string,CoAgentLib.Proposition,int).Claim'></a>

`Claim` [Proposition](../Agent/CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

The proposition that the check resolves\.

<a name='CoAgentLib.BinaryCheck.BinaryCheck(string,CoAgentLib.Proposition,int).Cost'></a>

`Cost` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The positive cost of the check\.

## Properties

<a name='CoAgentLib.BinaryCheck.Claim'></a>

### BinaryCheck\.Claim Property

The proposition that the check resolves\.

```csharp
public CoAgentLib.Proposition Claim { get; init; }
```

**Property Value**

[Proposition](../Agent/CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

<a name='CoAgentLib.BinaryCheck.Cost'></a>

### BinaryCheck\.Cost Property

The positive cost of the check\.

```csharp
public int Cost { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.BinaryCheck.Id'></a>

### BinaryCheck\.Id Property

The unique check ID\.

```csharp
public string Id { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
