---
Modified: 2026-12-14
---

[API reference](../index.md) / [DdcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DdCoModel Class

Defines the propositions and constraints for a deductive coherence assessment\.

```csharp
public sealed record DdCoModel : System.IEquatable<CoAgentLib.DdCoModel>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DdCoModel

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[DdCoModel](CoAgentLib.DdCoModel.md 'CoAgentLib\.DdCoModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.DdCoModel.DdCoModel(System.Collections.Generic.IReadOnlyList_CoAgentLib.Proposition_,System.Collections.Generic.IReadOnlyList_CoAgentLib.DdCoDeduction_,System.Collections.Generic.IReadOnlyList_CoAgentLib.DdCoContradiction_,double)'></a>

### DdCoModel\(IReadOnlyList&lt;Proposition\>, IReadOnlyList&lt;DdCoDeduction\>, IReadOnlyList&lt;DdCoContradiction\>, double\) Constructor

Defines the propositions and constraints for a deductive coherence assessment\.

```csharp
public DdCoModel(System.Collections.Generic.IReadOnlyList<CoAgentLib.Proposition> Propositions, System.Collections.Generic.IReadOnlyList<CoAgentLib.DdCoDeduction> Deductions, System.Collections.Generic.IReadOnlyList<CoAgentLib.DdCoContradiction> Contradictions, double AcceptanceThreshold=0.0);
```

**Parameters**

<a name='CoAgentLib.DdCoModel.DdCoModel(System.Collections.Generic.IReadOnlyList_CoAgentLib.Proposition_,System.Collections.Generic.IReadOnlyList_CoAgentLib.DdCoDeduction_,System.Collections.Generic.IReadOnlyList_CoAgentLib.DdCoContradiction_,double).Propositions'></a>

`Propositions` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[Proposition](../Agent/CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The propositions to evaluate, with unique case\-sensitive IDs\.

<a name='CoAgentLib.DdCoModel.DdCoModel(System.Collections.Generic.IReadOnlyList_CoAgentLib.Proposition_,System.Collections.Generic.IReadOnlyList_CoAgentLib.DdCoDeduction_,System.Collections.Generic.IReadOnlyList_CoAgentLib.DdCoContradiction_,double).Deductions'></a>

`Deductions` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[DdCoDeduction](CoAgentLib.DdCoDeduction.md 'CoAgentLib\.DdCoDeduction')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The deductions supplied by the model author\.

<a name='CoAgentLib.DdCoModel.DdCoModel(System.Collections.Generic.IReadOnlyList_CoAgentLib.Proposition_,System.Collections.Generic.IReadOnlyList_CoAgentLib.DdCoDeduction_,System.Collections.Generic.IReadOnlyList_CoAgentLib.DdCoContradiction_,double).Contradictions'></a>

`Contradictions` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[DdCoContradiction](CoAgentLib.DdCoContradiction.md 'CoAgentLib\.DdCoContradiction')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The contradictory proposition pairs supplied by the model author\.

<a name='CoAgentLib.DdCoModel.DdCoModel(System.Collections.Generic.IReadOnlyList_CoAgentLib.Proposition_,System.Collections.Generic.IReadOnlyList_CoAgentLib.DdCoDeduction_,System.Collections.Generic.IReadOnlyList_CoAgentLib.DdCoContradiction_,double).AcceptanceThreshold'></a>

`AcceptanceThreshold` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

A value from zero to one that activation must exceed to count as accepted\.

## Properties

<a name='CoAgentLib.DdCoModel.AcceptanceThreshold'></a>

### DdCoModel\.AcceptanceThreshold Property

A value from zero to one that activation must exceed to count as accepted\.

```csharp
public double AcceptanceThreshold { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.DdCoModel.Contradictions'></a>

### DdCoModel\.Contradictions Property

The contradictory proposition pairs supplied by the model author\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.DdCoContradiction> Contradictions { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[DdCoContradiction](CoAgentLib.DdCoContradiction.md 'CoAgentLib\.DdCoContradiction')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoAgentLib.DdCoModel.Deductions'></a>

### DdCoModel\.Deductions Property

The deductions supplied by the model author\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.DdCoDeduction> Deductions { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[DdCoDeduction](CoAgentLib.DdCoDeduction.md 'CoAgentLib\.DdCoDeduction')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoAgentLib.DdCoModel.Propositions'></a>

### DdCoModel\.Propositions Property

The propositions to evaluate, with unique case\-sensitive IDs\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.Proposition> Propositions { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[Proposition](../Agent/CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
