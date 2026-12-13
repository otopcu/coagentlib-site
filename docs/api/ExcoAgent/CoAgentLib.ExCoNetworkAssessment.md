---
Modified: 2026-12-14
---

[API reference](../index.md) / [ExcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ExCoNetworkAssessment Class

The assessment of a unit in a CoMeta network\.

```csharp
public sealed record ExCoNetworkAssessment : System.IEquatable<CoAgentLib.ExCoNetworkAssessment>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExCoNetworkAssessment

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ExCoNetworkAssessment](CoAgentLib.ExCoNetworkAssessment.md 'CoAgentLib\.ExCoNetworkAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ExCoNetworkAssessment.ExCoNetworkAssessment(CoherenceFramework.CoMeta.IUnit,double)'></a>

### ExCoNetworkAssessment\(IUnit, double\) Constructor

The assessment of a unit in a CoMeta network\.

```csharp
public ExCoNetworkAssessment(CoherenceFramework.CoMeta.IUnit Unit, double Activation);
```

**Parameters**

<a name='CoAgentLib.ExCoNetworkAssessment.ExCoNetworkAssessment(CoherenceFramework.CoMeta.IUnit,double).Unit'></a>

`Unit` [IUnit](../CoMeta.Models/CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

The assessed unit\.

<a name='CoAgentLib.ExCoNetworkAssessment.ExCoNetworkAssessment(CoherenceFramework.CoMeta.IUnit,double).Activation'></a>

`Activation` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The final activation\.

## Properties

<a name='CoAgentLib.ExCoNetworkAssessment.Activation'></a>

### ExCoNetworkAssessment\.Activation Property

The final activation\.

```csharp
public double Activation { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.ExCoNetworkAssessment.Unit'></a>

### ExCoNetworkAssessment\.Unit Property

The assessed unit\.

```csharp
public CoherenceFramework.CoMeta.IUnit Unit { get; init; }
```

**Property Value**

[IUnit](../CoMeta.Models/CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')
