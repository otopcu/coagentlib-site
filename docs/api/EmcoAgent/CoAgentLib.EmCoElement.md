---
Modified: 2026-12-14
---

[API reference](../index.md) / [EmcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# EmCoElement Class

Acceptance in \[0, 1\] controls how much of an element's valence reaches its neighbours\.

```csharp
public sealed record EmCoElement : System.IEquatable<CoAgentLib.EmCoElement>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → EmCoElement

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[EmCoElement](CoAgentLib.EmCoElement.md 'CoAgentLib\.EmCoElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.EmCoElement.EmCoElement(string,double,double)'></a>

### EmCoElement\(string, double, double\) Constructor

Acceptance in \[0, 1\] controls how much of an element's valence reaches its neighbours\.

```csharp
public EmCoElement(string Id, double Valence, double Acceptance);
```

**Parameters**

<a name='CoAgentLib.EmCoElement.EmCoElement(string,double,double).Id'></a>

`Id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The unique element ID\.

<a name='CoAgentLib.EmCoElement.EmCoElement(string,double,double).Valence'></a>

`Valence` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The initial valence, from \-1 to 1\.

<a name='CoAgentLib.EmCoElement.EmCoElement(string,double,double).Acceptance'></a>

`Acceptance` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The acceptance of the element, from 0 to 1\.

## Properties

<a name='CoAgentLib.EmCoElement.Acceptance'></a>

### EmCoElement\.Acceptance Property

The acceptance of the element, from 0 to 1\.

```csharp
public double Acceptance { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.EmCoElement.Id'></a>

### EmCoElement\.Id Property

The unique element ID\.

```csharp
public string Id { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.EmCoElement.Valence'></a>

### EmCoElement\.Valence Property

The initial valence, from \-1 to 1\.

```csharp
public double Valence { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
