---
Modified: 2026-12-14
---

[API reference](../index.md) / [DdcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DdCoAssessment Class

Reports the coherence assessment of a proposition in the current run\.

```csharp
public sealed record DdCoAssessment : System.IEquatable<CoAgentLib.DdCoAssessment>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DdCoAssessment

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[DdCoAssessment](CoAgentLib.DdCoAssessment.md 'CoAgentLib\.DdCoAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.DdCoAssessment.DdCoAssessment(CoAgentLib.Proposition,double,bool)'></a>

### DdCoAssessment\(Proposition, double, bool\) Constructor

Reports the coherence assessment of a proposition in the current run\.

```csharp
public DdCoAssessment(CoAgentLib.Proposition Proposition, double Activation, bool Accepted);
```

**Parameters**

<a name='CoAgentLib.DdCoAssessment.DdCoAssessment(CoAgentLib.Proposition,double,bool).Proposition'></a>

`Proposition` [Proposition](../Agent/CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

The original proposition from the model\.

<a name='CoAgentLib.DdCoAssessment.DdCoAssessment(CoAgentLib.Proposition,double,bool).Activation'></a>

`Activation` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The final activation, from minus one to one\.

<a name='CoAgentLib.DdCoAssessment.DdCoAssessment(CoAgentLib.Proposition,double,bool).Accepted'></a>

`Accepted` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether activation exceeds the model's acceptance threshold\.

## Properties

<a name='CoAgentLib.DdCoAssessment.Accepted'></a>

### DdCoAssessment\.Accepted Property

Whether activation exceeds the model's acceptance threshold\.

```csharp
public bool Accepted { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.DdCoAssessment.Activation'></a>

### DdCoAssessment\.Activation Property

The final activation, from minus one to one\.

```csharp
public double Activation { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.DdCoAssessment.Proposition'></a>

### DdCoAssessment\.Proposition Property

The original proposition from the model\.

```csharp
public CoAgentLib.Proposition Proposition { get; init; }
```

**Property Value**

[Proposition](../Agent/CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')
