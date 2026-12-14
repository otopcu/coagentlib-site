---
Modified: 2026-12-14
---

[API reference](../index.md) / [PecoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PeCoCandidateAssessment Class

Reports a candidate's cue differences and its activation if it passed the cue bounds\.

```csharp
public sealed record PeCoCandidateAssessment : System.IEquatable<CoAgentLib.PeCoCandidateAssessment>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PeCoCandidateAssessment

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PeCoCandidateAssessment](CoAgentLib.PeCoCandidateAssessment.md 'CoAgentLib\.PeCoCandidateAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PeCoCandidateAssessment.PeCoCandidateAssessment(int,double,double,System.Nullable_double_)'></a>

### PeCoCandidateAssessment\(int, double, double, Nullable&lt;double\>\) Constructor

Reports a candidate's cue differences and its activation if it passed the cue bounds\.

```csharp
public PeCoCandidateAssessment(int CandidateIndex, double PositionDifference, double VelocityDifference, System.Nullable<double> Activation);
```

**Parameters**

<a name='CoAgentLib.PeCoCandidateAssessment.PeCoCandidateAssessment(int,double,double,System.Nullable_double_).CandidateIndex'></a>

`CandidateIndex` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The zero\-based index of the candidate in the input\.

<a name='CoAgentLib.PeCoCandidateAssessment.PeCoCandidateAssessment(int,double,double,System.Nullable_double_).PositionDifference'></a>

`PositionDifference` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The distance between the reference and candidate positions\.

<a name='CoAgentLib.PeCoCandidateAssessment.PeCoCandidateAssessment(int,double,double,System.Nullable_double_).VelocityDifference'></a>

`VelocityDifference` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The magnitude of the difference between the velocity vectors\.

<a name='CoAgentLib.PeCoCandidateAssessment.PeCoCandidateAssessment(int,double,double,System.Nullable_double_).Activation'></a>

`Activation` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The candidate activation, or null if the candidate is outside the cue bounds\.

## Properties

<a name='CoAgentLib.PeCoCandidateAssessment.Activation'></a>

### PeCoCandidateAssessment\.Activation Property

The candidate activation, or null if the candidate is outside the cue bounds\.

```csharp
public System.Nullable<double> Activation { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoAgentLib.PeCoCandidateAssessment.CandidateIndex'></a>

### PeCoCandidateAssessment\.CandidateIndex Property

The zero\-based index of the candidate in the input\.

```csharp
public int CandidateIndex { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.PeCoCandidateAssessment.PositionDifference'></a>

### PeCoCandidateAssessment\.PositionDifference Property

The distance between the reference and candidate positions\.

```csharp
public double PositionDifference { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.PeCoCandidateAssessment.VelocityDifference'></a>

### PeCoCandidateAssessment\.VelocityDifference Property

The magnitude of the difference between the velocity vectors\.

```csharp
public double VelocityDifference { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
