---
Modified: 2026-12-14
---

[API reference](../index.md) / [ExcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ExCoConflict Class

States that two propositions are incompatible\.

```csharp
public sealed record ExCoConflict : System.IEquatable<CoAgentLib.ExCoConflict>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExCoConflict

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ExCoConflict](CoAgentLib.ExCoConflict.md 'CoAgentLib\.ExCoConflict')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ExCoConflict.ExCoConflict(string,string)'></a>

### ExCoConflict\(string, string\) Constructor

States that two propositions are incompatible\.

```csharp
public ExCoConflict(string FirstId, string SecondId);
```

**Parameters**

<a name='CoAgentLib.ExCoConflict.ExCoConflict(string,string).FirstId'></a>

`FirstId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the first proposition\.

<a name='CoAgentLib.ExCoConflict.ExCoConflict(string,string).SecondId'></a>

`SecondId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the second proposition\.

## Properties

<a name='CoAgentLib.ExCoConflict.FirstId'></a>

### ExCoConflict\.FirstId Property

The ID of the first proposition\.

```csharp
public string FirstId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.ExCoConflict.SecondId'></a>

### ExCoConflict\.SecondId Property

The ID of the second proposition\.

```csharp
public string SecondId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
