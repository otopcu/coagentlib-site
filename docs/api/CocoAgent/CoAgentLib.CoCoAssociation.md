---
Modified: 2026-12-14
---

[API reference](../index.md) / [CocoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# CoCoAssociation Class

A symmetric contribution to joint classification\. An exclusion forbids the pair\.

```csharp
public sealed record CoCoAssociation : System.IEquatable<CoAgentLib.CoCoAssociation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CoCoAssociation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[CoCoAssociation](CoAgentLib.CoCoAssociation.md 'CoAgentLib\.CoCoAssociation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.CoCoAssociation.CoCoAssociation(string,string,double,bool)'></a>

### CoCoAssociation\(string, string, double, bool\) Constructor

A symmetric contribution to joint classification\. An exclusion forbids the pair\.

```csharp
public CoCoAssociation(string First, string Second, double Weight, bool Exclusive=false);
```

**Parameters**

<a name='CoAgentLib.CoCoAssociation.CoCoAssociation(string,string,double,bool).First'></a>

`First` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the first concept\.

<a name='CoAgentLib.CoCoAssociation.CoCoAssociation(string,string,double,bool).Second'></a>

`Second` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the second concept\.

<a name='CoAgentLib.CoCoAssociation.CoCoAssociation(string,string,double,bool).Weight'></a>

`Weight` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The contribution from \-1 to 1 when both concepts are accepted\. Use 0 for an exclusion\.

<a name='CoAgentLib.CoCoAssociation.CoCoAssociation(string,string,double,bool).Exclusive'></a>

`Exclusive` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether the concepts cannot be accepted together\.

## Properties

<a name='CoAgentLib.CoCoAssociation.Exclusive'></a>

### CoCoAssociation\.Exclusive Property

Whether the concepts cannot be accepted together\.

```csharp
public bool Exclusive { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.CoCoAssociation.First'></a>

### CoCoAssociation\.First Property

The ID of the first concept\.

```csharp
public string First { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.CoCoAssociation.Second'></a>

### CoCoAssociation\.Second Property

The ID of the second concept\.

```csharp
public string Second { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.CoCoAssociation.Weight'></a>

### CoCoAssociation\.Weight Property

The contribution from \-1 to 1 when both concepts are accepted\. Use 0 for an exclusion\.

```csharp
public double Weight { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
