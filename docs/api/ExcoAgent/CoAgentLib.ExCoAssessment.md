---
Modified: 2026-12-14
---

[API reference](../index.md) / [ExcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ExCoAssessment Class

The assessment of a proposition\.

```csharp
public sealed record ExCoAssessment : System.IEquatable<CoAgentLib.ExCoAssessment>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExCoAssessment

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ExCoAssessment](CoAgentLib.ExCoAssessment.md 'CoAgentLib\.ExCoAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ExCoAssessment.ExCoAssessment(CoAgentLib.ExCoProposition,double)'></a>

### ExCoAssessment\(ExCoProposition, double\) Constructor

The assessment of a proposition\.

```csharp
public ExCoAssessment(CoAgentLib.ExCoProposition Proposition, double Activation);
```

**Parameters**

<a name='CoAgentLib.ExCoAssessment.ExCoAssessment(CoAgentLib.ExCoProposition,double).Proposition'></a>

`Proposition` [ExCoProposition](CoAgentLib.ExCoProposition.md 'CoAgentLib\.ExCoProposition')

The assessed proposition\.

<a name='CoAgentLib.ExCoAssessment.ExCoAssessment(CoAgentLib.ExCoProposition,double).Activation'></a>

`Activation` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The final activation\.

## Properties

<a name='CoAgentLib.ExCoAssessment.Activation'></a>

### ExCoAssessment\.Activation Property

The final activation\.

```csharp
public double Activation { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.ExCoAssessment.Proposition'></a>

### ExCoAssessment\.Proposition Property

The assessed proposition\.

```csharp
public CoAgentLib.ExCoProposition Proposition { get; init; }
```

**Property Value**

[ExCoProposition](CoAgentLib.ExCoProposition.md 'CoAgentLib\.ExCoProposition')
