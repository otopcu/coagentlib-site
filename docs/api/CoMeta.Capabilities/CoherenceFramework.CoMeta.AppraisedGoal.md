---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# AppraisedGoal Class

A DeCo goal priority before and after appraisal\.

```csharp
public sealed record AppraisedGoal : System.IEquatable<CoherenceFramework.CoMeta.AppraisedGoal>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → AppraisedGoal

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[AppraisedGoal](CoherenceFramework.CoMeta.AppraisedGoal.md 'CoherenceFramework\.CoMeta\.AppraisedGoal')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.AppraisedGoal.AppraisedGoal(CoherenceFramework.CoMeta.IUnit,CoherenceFramework.CoMeta.IUnit,double,System.Nullable_double_,double)'></a>

### AppraisedGoal\(IUnit, IUnit, double, Nullable&lt;double\>, double\) Constructor

A DeCo goal priority before and after appraisal\.

```csharp
public AppraisedGoal(CoherenceFramework.CoMeta.IUnit Goal, CoherenceFramework.CoMeta.IUnit Appraisal, double Valence, System.Nullable<double> OriginalPriority, double AdjustedPriority);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.AppraisedGoal.AppraisedGoal(CoherenceFramework.CoMeta.IUnit,CoherenceFramework.CoMeta.IUnit,double,System.Nullable_double_,double).Goal'></a>

`Goal` [IUnit](../CoMeta.Models/CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

The DeCo goal\.

<a name='CoherenceFramework.CoMeta.AppraisedGoal.AppraisedGoal(CoherenceFramework.CoMeta.IUnit,CoherenceFramework.CoMeta.IUnit,double,System.Nullable_double_,double).Appraisal'></a>

`Appraisal` [IUnit](../CoMeta.Models/CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

The EmCo appraisal unit\.

<a name='CoherenceFramework.CoMeta.AppraisedGoal.AppraisedGoal(CoherenceFramework.CoMeta.IUnit,CoherenceFramework.CoMeta.IUnit,double,System.Nullable_double_,double).Valence'></a>

`Valence` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The computed valence of the appraisal\.

<a name='CoherenceFramework.CoMeta.AppraisedGoal.AppraisedGoal(CoherenceFramework.CoMeta.IUnit,CoherenceFramework.CoMeta.IUnit,double,System.Nullable_double_,double).OriginalPriority'></a>

`OriginalPriority` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The priority before appraisal, or null if none was set\.

<a name='CoherenceFramework.CoMeta.AppraisedGoal.AppraisedGoal(CoherenceFramework.CoMeta.IUnit,CoherenceFramework.CoMeta.IUnit,double,System.Nullable_double_,double).AdjustedPriority'></a>

`AdjustedPriority` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The priority after appraisal\.

## Properties

<a name='CoherenceFramework.CoMeta.AppraisedGoal.AdjustedPriority'></a>

### AppraisedGoal\.AdjustedPriority Property

The priority after appraisal\.

```csharp
public double AdjustedPriority { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoherenceFramework.CoMeta.AppraisedGoal.Appraisal'></a>

### AppraisedGoal\.Appraisal Property

The EmCo appraisal unit\.

```csharp
public CoherenceFramework.CoMeta.IUnit Appraisal { get; init; }
```

**Property Value**

[IUnit](../CoMeta.Models/CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

<a name='CoherenceFramework.CoMeta.AppraisedGoal.Goal'></a>

### AppraisedGoal\.Goal Property

The DeCo goal\.

```csharp
public CoherenceFramework.CoMeta.IUnit Goal { get; init; }
```

**Property Value**

[IUnit](../CoMeta.Models/CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

<a name='CoherenceFramework.CoMeta.AppraisedGoal.OriginalPriority'></a>

### AppraisedGoal\.OriginalPriority Property

The priority before appraisal, or null if none was set\.

```csharp
public System.Nullable<double> OriginalPriority { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.AppraisedGoal.Valence'></a>

### AppraisedGoal\.Valence Property

The computed valence of the appraisal\.

```csharp
public double Valence { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
