---
Modified: 2026-12-14
---

[API reference](../index.md) / [AncoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# AnCoRelation Class

A directed relation\. Source case endpoints are roles, target endpoints are entity IDs\.

```csharp
public sealed record AnCoRelation : System.IEquatable<CoAgentLib.AnCoRelation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → AnCoRelation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[AnCoRelation](CoAgentLib.AnCoRelation.md 'CoAgentLib\.AnCoRelation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.AnCoRelation.AnCoRelation(string,string,string)'></a>

### AnCoRelation\(string, string, string\) Constructor

A directed relation\. Source case endpoints are roles, target endpoints are entity IDs\.

```csharp
public AnCoRelation(string Subject, string Predicate, string Object);
```

**Parameters**

<a name='CoAgentLib.AnCoRelation.AnCoRelation(string,string,string).Subject'></a>

`Subject` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The role or entity ID at the start of the relation\.

<a name='CoAgentLib.AnCoRelation.AnCoRelation(string,string,string).Predicate'></a>

`Predicate` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The relation name\.

<a name='CoAgentLib.AnCoRelation.AnCoRelation(string,string,string).Object'></a>

`Object` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The role or entity ID at the end of the relation\.

## Properties

<a name='CoAgentLib.AnCoRelation.Object'></a>

### AnCoRelation\.Object Property

The role or entity ID at the end of the relation\.

```csharp
public string Object { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.AnCoRelation.Predicate'></a>

### AnCoRelation\.Predicate Property

The relation name\.

```csharp
public string Predicate { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.AnCoRelation.Subject'></a>

### AnCoRelation\.Subject Property

The role or entity ID at the start of the relation\.

```csharp
public string Subject { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
