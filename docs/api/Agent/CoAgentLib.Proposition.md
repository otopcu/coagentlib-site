---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# Proposition Class

Represents a claim about the world that the agent can observe or assess\.

```csharp
public sealed record Proposition : System.IEquatable<CoAgentLib.Proposition>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → Proposition

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.Proposition.Proposition(string,string)'></a>

### Proposition\(string, string\) Constructor

Represents a claim about the world that the agent can observe or assess\.

```csharp
public Proposition(string Id, string Statement);
```

**Parameters**

<a name='CoAgentLib.Proposition.Proposition(string,string).Id'></a>

`Id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The stable identifier shared by observations and assessments of the claim\.

<a name='CoAgentLib.Proposition.Proposition(string,string).Statement'></a>

`Statement` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

A human\-readable description of the claim\.

## Properties

<a name='CoAgentLib.Proposition.Id'></a>

### Proposition\.Id Property

The stable identifier shared by observations and assessments of the claim\.

```csharp
public string Id { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Proposition.Statement'></a>

### Proposition\.Statement Property

A human\-readable description of the claim\.

```csharp
public string Statement { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
