---
Modified: 2026-12-14
---

[API reference](../index.md) / [EmcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# EmCoLink Class

A directed influence between two elements\.

```csharp
public sealed record EmCoLink : System.IEquatable<CoAgentLib.EmCoLink>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → EmCoLink

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[EmCoLink](CoAgentLib.EmCoLink.md 'CoAgentLib\.EmCoLink')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.EmCoLink.EmCoLink(string,string,double)'></a>

### EmCoLink\(string, string, double\) Constructor

A directed influence between two elements\.

```csharp
public EmCoLink(string Source, string Target, double Weight);
```

**Parameters**

<a name='CoAgentLib.EmCoLink.EmCoLink(string,string,double).Source'></a>

`Source` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the influencing element\.

<a name='CoAgentLib.EmCoLink.EmCoLink(string,string,double).Target'></a>

`Target` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the influenced element\.

<a name='CoAgentLib.EmCoLink.EmCoLink(string,string,double).Weight'></a>

`Weight` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The signed influence, from \-1 to 1\.

## Properties

<a name='CoAgentLib.EmCoLink.Source'></a>

### EmCoLink\.Source Property

The ID of the influencing element\.

```csharp
public string Source { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.EmCoLink.Target'></a>

### EmCoLink\.Target Property

The ID of the influenced element\.

```csharp
public string Target { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.EmCoLink.Weight'></a>

### EmCoLink\.Weight Property

The signed influence, from \-1 to 1\.

```csharp
public double Weight { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
