---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# EmCoDeCoComparison Class

DeCo results with and without the appraised goal priorities\.

```csharp
public sealed record EmCoDeCoComparison : System.IEquatable<CoherenceFramework.CoMeta.EmCoDeCoComparison>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → EmCoDeCoComparison

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[EmCoDeCoComparison](CoherenceFramework.CoMeta.EmCoDeCoComparison.md 'CoherenceFramework\.CoMeta\.EmCoDeCoComparison')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.EmCoDeCoComparison.EmCoDeCoComparison(System.Collections.Generic.IReadOnlyList_CoherenceFramework.CoMeta.AppraisedGoal_,CoAgentLib.DeCoDeliberation,CoAgentLib.DeCoDeliberation)'></a>

### EmCoDeCoComparison\(IReadOnlyList&lt;AppraisedGoal\>, DeCoDeliberation, DeCoDeliberation\) Constructor

DeCo results with and without the appraised goal priorities\.

```csharp
public EmCoDeCoComparison(System.Collections.Generic.IReadOnlyList<CoherenceFramework.CoMeta.AppraisedGoal> Goals, CoAgentLib.DeCoDeliberation Baseline, CoAgentLib.DeCoDeliberation WithAppraisal);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.EmCoDeCoComparison.EmCoDeCoComparison(System.Collections.Generic.IReadOnlyList_CoherenceFramework.CoMeta.AppraisedGoal_,CoAgentLib.DeCoDeliberation,CoAgentLib.DeCoDeliberation).Goals'></a>

`Goals` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[AppraisedGoal](CoherenceFramework.CoMeta.AppraisedGoal.md 'CoherenceFramework\.CoMeta\.AppraisedGoal')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The appraised goals\.

<a name='CoherenceFramework.CoMeta.EmCoDeCoComparison.EmCoDeCoComparison(System.Collections.Generic.IReadOnlyList_CoherenceFramework.CoMeta.AppraisedGoal_,CoAgentLib.DeCoDeliberation,CoAgentLib.DeCoDeliberation).Baseline'></a>

`Baseline` [DeCoDeliberation](../DecoAgent/CoAgentLib.DeCoDeliberation.md 'CoAgentLib\.DeCoDeliberation')

The result without appraisal\.

<a name='CoherenceFramework.CoMeta.EmCoDeCoComparison.EmCoDeCoComparison(System.Collections.Generic.IReadOnlyList_CoherenceFramework.CoMeta.AppraisedGoal_,CoAgentLib.DeCoDeliberation,CoAgentLib.DeCoDeliberation).WithAppraisal'></a>

`WithAppraisal` [DeCoDeliberation](../DecoAgent/CoAgentLib.DeCoDeliberation.md 'CoAgentLib\.DeCoDeliberation')

The result with appraisal\.

## Properties

<a name='CoherenceFramework.CoMeta.EmCoDeCoComparison.AdjustedPlan'></a>

### EmCoDeCoComparison\.AdjustedPlan Property

The accepted action with the highest activation after appraisal, or null if none\.

```csharp
public CoAgentLib.DeCoDecision? AdjustedPlan { get; }
```

**Property Value**

[DeCoDecision](../DecoAgent/CoAgentLib.DeCoDecision.md 'CoAgentLib\.DeCoDecision')

<a name='CoherenceFramework.CoMeta.EmCoDeCoComparison.Baseline'></a>

### EmCoDeCoComparison\.Baseline Property

The result without appraisal\.

```csharp
public CoAgentLib.DeCoDeliberation Baseline { get; init; }
```

**Property Value**

[DeCoDeliberation](../DecoAgent/CoAgentLib.DeCoDeliberation.md 'CoAgentLib\.DeCoDeliberation')

<a name='CoherenceFramework.CoMeta.EmCoDeCoComparison.Goals'></a>

### EmCoDeCoComparison\.Goals Property

The appraised goals\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoherenceFramework.CoMeta.AppraisedGoal> Goals { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[AppraisedGoal](CoherenceFramework.CoMeta.AppraisedGoal.md 'CoherenceFramework\.CoMeta\.AppraisedGoal')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoherenceFramework.CoMeta.EmCoDeCoComparison.OriginalPlan'></a>

### EmCoDeCoComparison\.OriginalPlan Property

The accepted action with the highest activation before appraisal, or null if none\.

```csharp
public CoAgentLib.DeCoDecision? OriginalPlan { get; }
```

**Property Value**

[DeCoDecision](../DecoAgent/CoAgentLib.DeCoDecision.md 'CoAgentLib\.DeCoDecision')

<a name='CoherenceFramework.CoMeta.EmCoDeCoComparison.PlanChanged'></a>

### EmCoDeCoComparison\.PlanChanged Property

True if appraisal changed the selected action\.

```csharp
public bool PlanChanged { get; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.EmCoDeCoComparison.WithAppraisal'></a>

### EmCoDeCoComparison\.WithAppraisal Property

The result with appraisal\.

```csharp
public CoAgentLib.DeCoDeliberation WithAppraisal { get; init; }
```

**Property Value**

[DeCoDeliberation](../DecoAgent/CoAgentLib.DeCoDeliberation.md 'CoAgentLib\.DeCoDeliberation')
