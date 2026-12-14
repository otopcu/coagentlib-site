---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DeCoDecision Class

Reports the settled activation of a goal or action and whether it is accepted\.

```csharp
public sealed record DeCoDecision : System.IEquatable<CoAgentLib.DeCoDecision>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DeCoDecision

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[DeCoDecision](CoAgentLib.DeCoDecision.md 'CoAgentLib\.DeCoDecision')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.DeCoDecision.DeCoDecision(CoherenceFramework.CoMeta.IUnit,double,bool)'></a>

### DeCoDecision\(IUnit, double, bool\) Constructor

Reports the settled activation of a goal or action and whether it is accepted\.

```csharp
public DeCoDecision(CoherenceFramework.CoMeta.IUnit Unit, double Activation, bool Accepted);
```

**Parameters**

<a name='CoAgentLib.DeCoDecision.DeCoDecision(CoherenceFramework.CoMeta.IUnit,double,bool).Unit'></a>

`Unit` [IUnit](../CoMeta.Models/CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

The model unit\.

<a name='CoAgentLib.DeCoDecision.DeCoDecision(CoherenceFramework.CoMeta.IUnit,double,bool).Activation'></a>

`Activation` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The settled activation\.

<a name='CoAgentLib.DeCoDecision.DeCoDecision(CoherenceFramework.CoMeta.IUnit,double,bool).Accepted'></a>

`Accepted` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether the activation reaches the network's acceptance threshold\.

## Properties

<a name='CoAgentLib.DeCoDecision.Accepted'></a>

### DeCoDecision\.Accepted Property

Whether the activation reaches the network's acceptance threshold\.

```csharp
public bool Accepted { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.DeCoDecision.Activation'></a>

### DeCoDecision\.Activation Property

The settled activation\.

```csharp
public double Activation { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.DeCoDecision.Unit'></a>

### DeCoDecision\.Unit Property

The model unit\.

```csharp
public CoherenceFramework.CoMeta.IUnit Unit { get; init; }
```

**Property Value**

[IUnit](../CoMeta.Models/CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')
