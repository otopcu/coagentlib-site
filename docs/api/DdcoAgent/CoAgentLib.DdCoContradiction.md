---
Modified: 2026-12-14
---

[API reference](../index.md) / [DdcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DdCoContradiction Class

Declares a symmetric contradiction between two propositions\.

```csharp
public sealed record DdCoContradiction : System.IEquatable<CoAgentLib.DdCoContradiction>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DdCoContradiction

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[DdCoContradiction](CoAgentLib.DdCoContradiction.md 'CoAgentLib\.DdCoContradiction')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.DdCoContradiction.DdCoContradiction(string,string)'></a>

### DdCoContradiction\(string, string\) Constructor

Declares a symmetric contradiction between two propositions\.

```csharp
public DdCoContradiction(string FirstId, string SecondId);
```

**Parameters**

<a name='CoAgentLib.DdCoContradiction.DdCoContradiction(string,string).FirstId'></a>

`FirstId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of one proposition\.

<a name='CoAgentLib.DdCoContradiction.DdCoContradiction(string,string).SecondId'></a>

`SecondId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the other proposition\.

## Properties

<a name='CoAgentLib.DdCoContradiction.FirstId'></a>

### DdCoContradiction\.FirstId Property

The ID of one proposition\.

```csharp
public string FirstId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.DdCoContradiction.SecondId'></a>

### DdCoContradiction\.SecondId Property

The ID of the other proposition\.

```csharp
public string SecondId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
