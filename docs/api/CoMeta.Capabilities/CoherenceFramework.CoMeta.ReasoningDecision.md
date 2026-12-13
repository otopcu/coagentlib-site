---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# ReasoningDecision Class

Decision\-local results\. A prior explanation or deduction never becomes its own input\.

```csharp
public sealed record ReasoningDecision : System.IEquatable<CoherenceFramework.CoMeta.ReasoningDecision>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ReasoningDecision

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ReasoningDecision](CoherenceFramework.CoMeta.ReasoningDecision.md 'CoherenceFramework\.CoMeta\.ReasoningDecision')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ReasoningDecision(System.TimeSpan,int,int,int,System.Collections.Immutable.ImmutableArray_string_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ExplanationScore_,string,System.Collections.Immutable.ImmutableDictionary_string,double_,System.Collections.Immutable.ImmutableArray_CoAgentLib.DdCoAssessment_,System.Collections.Immutable.ImmutableArray_CoAgentLib.PlanApplicability_)'></a>

### ReasoningDecision\(TimeSpan, int, int, int, ImmutableArray&lt;string\>, ImmutableArray&lt;ExplanationScore\>, string, ImmutableDictionary&lt;string,double\>, ImmutableArray&lt;DdCoAssessment\>, ImmutableArray&lt;PlanApplicability\>\) Constructor

Decision\-local results\. A prior explanation or deduction never becomes its own input\.

```csharp
public ReasoningDecision(System.TimeSpan Time, int ExCoRevision, int DdCoRevision, int DeCoRevision, System.Collections.Immutable.ImmutableArray<string> Observations, System.Collections.Immutable.ImmutableArray<CoherenceFramework.CoMeta.ExplanationScore> Hypotheses, string? Adopted, System.Collections.Immutable.ImmutableDictionary<string,double> Priorities, System.Collections.Immutable.ImmutableArray<CoAgentLib.DdCoAssessment> Assessments, System.Collections.Immutable.ImmutableArray<CoAgentLib.PlanApplicability> Checks);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ReasoningDecision(System.TimeSpan,int,int,int,System.Collections.Immutable.ImmutableArray_string_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ExplanationScore_,string,System.Collections.Immutable.ImmutableDictionary_string,double_,System.Collections.Immutable.ImmutableArray_CoAgentLib.DdCoAssessment_,System.Collections.Immutable.ImmutableArray_CoAgentLib.PlanApplicability_).Time'></a>

`Time` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The simulation time of the decision\.

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ReasoningDecision(System.TimeSpan,int,int,int,System.Collections.Immutable.ImmutableArray_string_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ExplanationScore_,string,System.Collections.Immutable.ImmutableDictionary_string,double_,System.Collections.Immutable.ImmutableArray_CoAgentLib.DdCoAssessment_,System.Collections.Immutable.ImmutableArray_CoAgentLib.PlanApplicability_).ExCoRevision'></a>

`ExCoRevision` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The ExCo model revision\.

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ReasoningDecision(System.TimeSpan,int,int,int,System.Collections.Immutable.ImmutableArray_string_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ExplanationScore_,string,System.Collections.Immutable.ImmutableDictionary_string,double_,System.Collections.Immutable.ImmutableArray_CoAgentLib.DdCoAssessment_,System.Collections.Immutable.ImmutableArray_CoAgentLib.PlanApplicability_).DdCoRevision'></a>

`DdCoRevision` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The DdCo model revision\.

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ReasoningDecision(System.TimeSpan,int,int,int,System.Collections.Immutable.ImmutableArray_string_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ExplanationScore_,string,System.Collections.Immutable.ImmutableDictionary_string,double_,System.Collections.Immutable.ImmutableArray_CoAgentLib.DdCoAssessment_,System.Collections.Immutable.ImmutableArray_CoAgentLib.PlanApplicability_).DeCoRevision'></a>

`DeCoRevision` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The DeCo model revision\.

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ReasoningDecision(System.TimeSpan,int,int,int,System.Collections.Immutable.ImmutableArray_string_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ExplanationScore_,string,System.Collections.Immutable.ImmutableDictionary_string,double_,System.Collections.Immutable.ImmutableArray_CoAgentLib.DdCoAssessment_,System.Collections.Immutable.ImmutableArray_CoAgentLib.PlanApplicability_).Observations'></a>

`Observations` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

IDs of the positive observations used by ExCo\.

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ReasoningDecision(System.TimeSpan,int,int,int,System.Collections.Immutable.ImmutableArray_string_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ExplanationScore_,string,System.Collections.Immutable.ImmutableDictionary_string,double_,System.Collections.Immutable.ImmutableArray_CoAgentLib.DdCoAssessment_,System.Collections.Immutable.ImmutableArray_CoAgentLib.PlanApplicability_).Hypotheses'></a>

`Hypotheses` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[ExplanationScore](CoherenceFramework.CoMeta.ExplanationScore.md 'CoherenceFramework\.CoMeta\.ExplanationScore')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The hypotheses, highest activation first\.

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ReasoningDecision(System.TimeSpan,int,int,int,System.Collections.Immutable.ImmutableArray_string_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ExplanationScore_,string,System.Collections.Immutable.ImmutableDictionary_string,double_,System.Collections.Immutable.ImmutableArray_CoAgentLib.DdCoAssessment_,System.Collections.Immutable.ImmutableArray_CoAgentLib.PlanApplicability_).Adopted'></a>

`Adopted` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the adopted hypothesis, or null if none was adopted\.

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ReasoningDecision(System.TimeSpan,int,int,int,System.Collections.Immutable.ImmutableArray_string_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ExplanationScore_,string,System.Collections.Immutable.ImmutableDictionary_string,double_,System.Collections.Immutable.ImmutableArray_CoAgentLib.DdCoAssessment_,System.Collections.Immutable.ImmutableArray_CoAgentLib.PlanApplicability_).Priorities'></a>

`Priorities` [System\.Collections\.Immutable\.ImmutableDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')

Goal priorities supplied to DeCo, by goal ID\.

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ReasoningDecision(System.TimeSpan,int,int,int,System.Collections.Immutable.ImmutableArray_string_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ExplanationScore_,string,System.Collections.Immutable.ImmutableDictionary_string,double_,System.Collections.Immutable.ImmutableArray_CoAgentLib.DdCoAssessment_,System.Collections.Immutable.ImmutableArray_CoAgentLib.PlanApplicability_).Assessments'></a>

`Assessments` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[DdCoAssessment](../DdcoAgent/CoAgentLib.DdCoAssessment.md 'CoAgentLib\.DdCoAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The DdCo assessments\.

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ReasoningDecision(System.TimeSpan,int,int,int,System.Collections.Immutable.ImmutableArray_string_,System.Collections.Immutable.ImmutableArray_CoherenceFramework.CoMeta.ExplanationScore_,string,System.Collections.Immutable.ImmutableDictionary_string,double_,System.Collections.Immutable.ImmutableArray_CoAgentLib.DdCoAssessment_,System.Collections.Immutable.ImmutableArray_CoAgentLib.PlanApplicability_).Checks'></a>

`Checks` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[PlanApplicability](../Agent/CoAgentLib.PlanApplicability.md 'CoAgentLib\.PlanApplicability')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The task precondition checks\.

## Properties

<a name='CoherenceFramework.CoMeta.ReasoningDecision.Adopted'></a>

### ReasoningDecision\.Adopted Property

The ID of the adopted hypothesis, or null if none was adopted\.

```csharp
public string? Adopted { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.Assessments'></a>

### ReasoningDecision\.Assessments Property

The DdCo assessments\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.DdCoAssessment> Assessments { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[DdCoAssessment](../DdcoAgent/CoAgentLib.DdCoAssessment.md 'CoAgentLib\.DdCoAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.Checks'></a>

### ReasoningDecision\.Checks Property

The task precondition checks\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.PlanApplicability> Checks { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[PlanApplicability](../Agent/CoAgentLib.PlanApplicability.md 'CoAgentLib\.PlanApplicability')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.CompositionSteps'></a>

### ReasoningDecision\.CompositionSteps Property

The results of the PeCo, CoCo, EmCo and AnCo inputs\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoherenceFramework.CoMeta.CompositionStep> CompositionSteps { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[CompositionStep](CoherenceFramework.CoMeta.CompositionStep.md 'CoherenceFramework\.CoMeta\.CompositionStep')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.DdCoRevision'></a>

### ReasoningDecision\.DdCoRevision Property

The DdCo model revision\.

```csharp
public int DdCoRevision { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.DeCoRevision'></a>

### ReasoningDecision\.DeCoRevision Property

The DeCo model revision\.

```csharp
public int DeCoRevision { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ExCoRevision'></a>

### ReasoningDecision\.ExCoRevision Property

The ExCo model revision\.

```csharp
public int ExCoRevision { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.Hypotheses'></a>

### ReasoningDecision\.Hypotheses Property

The hypotheses, highest activation first\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoherenceFramework.CoMeta.ExplanationScore> Hypotheses { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[ExplanationScore](CoherenceFramework.CoMeta.ExplanationScore.md 'CoherenceFramework\.CoMeta\.ExplanationScore')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.ObservationEvidence'></a>

### ReasoningDecision\.ObservationEvidence Property

Evidence behind the positive observations used by ExCo, preserved after expiry\.

```csharp
public System.Collections.Immutable.ImmutableDictionary<string,System.Collections.Immutable.ImmutableArray<string>> ObservationEvidence { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.Observations'></a>

### ReasoningDecision\.Observations Property

IDs of the positive observations used by ExCo\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> Observations { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.Priorities'></a>

### ReasoningDecision\.Priorities Property

Goal priorities supplied to DeCo, by goal ID\.

```csharp
public System.Collections.Immutable.ImmutableDictionary<string,double> Priorities { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.RecalledEpisode'></a>

### ReasoningDecision\.RecalledEpisode Property

The ID of the earlier episode that influenced the priorities, if any\.

```csharp
public System.Nullable<System.Guid> RecalledEpisode { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.Time'></a>

### ReasoningDecision\.Time Property

The simulation time of the decision\.

```csharp
public System.TimeSpan Time { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoherenceFramework.CoMeta.ReasoningDecision.WithheldAction'></a>

### ReasoningDecision\.WithheldAction Property

The action excluded because its AnCo input was inactive or had no mapping, if any\.

```csharp
public string? WithheldAction { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
