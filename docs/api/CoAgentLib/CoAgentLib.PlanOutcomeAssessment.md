---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PlanOutcomeAssessment Class

A completed check and the measurement used to decide it, if available\.

```csharp
public sealed record PlanOutcomeAssessment : System.IEquatable<CoAgentLib.PlanOutcomeAssessment>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PlanOutcomeAssessment

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PlanOutcomeAssessment](CoAgentLib.PlanOutcomeAssessment.md 'CoAgentLib\.PlanOutcomeAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PlanOutcomeAssessment.PlanOutcomeAssessment(CoAgentLib.PlanExpectation,CoAgentLib.PlanOutcome,string,System.Nullable_double_)'></a>

### PlanOutcomeAssessment\(PlanExpectation, PlanOutcome, string, Nullable&lt;double\>\) Constructor

A completed check and the measurement used to decide it, if available\.

```csharp
public PlanOutcomeAssessment(CoAgentLib.PlanExpectation Expectation, CoAgentLib.PlanOutcome Outcome, string? EvidenceId, System.Nullable<double> MeasuredValue);
```

**Parameters**

<a name='CoAgentLib.PlanOutcomeAssessment.PlanOutcomeAssessment(CoAgentLib.PlanExpectation,CoAgentLib.PlanOutcome,string,System.Nullable_double_).Expectation'></a>

`Expectation` [PlanExpectation](CoAgentLib.PlanExpectation.md 'CoAgentLib\.PlanExpectation')

The expectation that was checked\.

<a name='CoAgentLib.PlanOutcomeAssessment.PlanOutcomeAssessment(CoAgentLib.PlanExpectation,CoAgentLib.PlanOutcome,string,System.Nullable_double_).Outcome'></a>

`Outcome` [PlanOutcome](CoAgentLib.PlanOutcome.md 'CoAgentLib\.PlanOutcome')

The assessed outcome\.

<a name='CoAgentLib.PlanOutcomeAssessment.PlanOutcomeAssessment(CoAgentLib.PlanExpectation,CoAgentLib.PlanOutcome,string,System.Nullable_double_).EvidenceId'></a>

`EvidenceId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the percept used, or null if none was available\.

<a name='CoAgentLib.PlanOutcomeAssessment.PlanOutcomeAssessment(CoAgentLib.PlanExpectation,CoAgentLib.PlanOutcome,string,System.Nullable_double_).MeasuredValue'></a>

`MeasuredValue` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The measured value, or null if none was available\.

## Properties

<a name='CoAgentLib.PlanOutcomeAssessment.EvidenceId'></a>

### PlanOutcomeAssessment\.EvidenceId Property

The ID of the percept used, or null if none was available\.

```csharp
public string? EvidenceId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.PlanOutcomeAssessment.Expectation'></a>

### PlanOutcomeAssessment\.Expectation Property

The expectation that was checked\.

```csharp
public CoAgentLib.PlanExpectation Expectation { get; init; }
```

**Property Value**

[PlanExpectation](CoAgentLib.PlanExpectation.md 'CoAgentLib\.PlanExpectation')

<a name='CoAgentLib.PlanOutcomeAssessment.MeasuredValue'></a>

### PlanOutcomeAssessment\.MeasuredValue Property

The measured value, or null if none was available\.

```csharp
public System.Nullable<double> MeasuredValue { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoAgentLib.PlanOutcomeAssessment.Outcome'></a>

### PlanOutcomeAssessment\.Outcome Property

The assessed outcome\.

```csharp
public CoAgentLib.PlanOutcome Outcome { get; init; }
```

**Property Value**

[PlanOutcome](CoAgentLib.PlanOutcome.md 'CoAgentLib\.PlanOutcome')
