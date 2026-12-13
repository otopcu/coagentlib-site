---
Modified: 2026-12-14
---

[API reference](../index.md) / [ExcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ExCoProposition Class

A proposition in an explanatory model\.

```csharp
public sealed record ExCoProposition : System.IEquatable<CoAgentLib.ExCoProposition>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExCoProposition

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ExCoProposition](CoAgentLib.ExCoProposition.md 'CoAgentLib\.ExCoProposition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ExCoProposition.ExCoProposition(string,CoAgentLib.ExCoPropositionKind)'></a>

### ExCoProposition\(string, ExCoPropositionKind\) Constructor

A proposition in an explanatory model\.

```csharp
public ExCoProposition(string Id, CoAgentLib.ExCoPropositionKind Kind);
```

**Parameters**

<a name='CoAgentLib.ExCoProposition.ExCoProposition(string,CoAgentLib.ExCoPropositionKind).Id'></a>

`Id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The unique proposition ID\.

<a name='CoAgentLib.ExCoProposition.ExCoProposition(string,CoAgentLib.ExCoPropositionKind).Kind'></a>

`Kind` [ExCoPropositionKind](CoAgentLib.ExCoPropositionKind.md 'CoAgentLib\.ExCoPropositionKind')

Whether the proposition is a hypothesis or an observation\.

## Properties

<a name='CoAgentLib.ExCoProposition.Id'></a>

### ExCoProposition\.Id Property

The unique proposition ID\.

```csharp
public string Id { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.ExCoProposition.Kind'></a>

### ExCoProposition\.Kind Property

Whether the proposition is a hypothesis or an observation\.

```csharp
public CoAgentLib.ExCoPropositionKind Kind { get; init; }
```

**Property Value**

[ExCoPropositionKind](CoAgentLib.ExCoPropositionKind.md 'CoAgentLib\.ExCoPropositionKind')
