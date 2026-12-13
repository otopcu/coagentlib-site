---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# CoCoNetworkInputs Class

The classifier inputs read from a CoCo network\.

```csharp
public sealed record CoCoNetworkInputs : System.IEquatable<CoherenceFramework.CoMeta.CoCoNetworkInputs>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CoCoNetworkInputs

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[CoCoNetworkInputs](CoherenceFramework.CoMeta.CoCoNetworkInputs.md 'CoherenceFramework\.CoMeta\.CoCoNetworkInputs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.CoCoNetworkInputs.CoCoNetworkInputs(System.Collections.Generic.IReadOnlyList_CoAgentLib.CoCoConcept_,System.Collections.Generic.IReadOnlyList_CoAgentLib.CoCoAssociation_,System.Collections.Generic.IReadOnlyList_string_,double)'></a>

### CoCoNetworkInputs\(IReadOnlyList&lt;CoCoConcept\>, IReadOnlyList&lt;CoCoAssociation\>, IReadOnlyList&lt;string\>, double\) Constructor

The classifier inputs read from a CoCo network\.

```csharp
public CoCoNetworkInputs(System.Collections.Generic.IReadOnlyList<CoAgentLib.CoCoConcept> Concepts, System.Collections.Generic.IReadOnlyList<CoAgentLib.CoCoAssociation> Associations, System.Collections.Generic.IReadOnlyList<string> Observed, double Threshold);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.CoCoNetworkInputs.CoCoNetworkInputs(System.Collections.Generic.IReadOnlyList_CoAgentLib.CoCoConcept_,System.Collections.Generic.IReadOnlyList_CoAgentLib.CoCoAssociation_,System.Collections.Generic.IReadOnlyList_string_,double).Concepts'></a>

`Concepts` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[CoCoConcept](../CocoAgent/CoAgentLib.CoCoConcept.md 'CoAgentLib\.CoCoConcept')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The concepts with their attribute weights\.

<a name='CoherenceFramework.CoMeta.CoCoNetworkInputs.CoCoNetworkInputs(System.Collections.Generic.IReadOnlyList_CoAgentLib.CoCoConcept_,System.Collections.Generic.IReadOnlyList_CoAgentLib.CoCoAssociation_,System.Collections.Generic.IReadOnlyList_string_,double).Associations'></a>

`Associations` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[CoCoAssociation](../CocoAgent/CoAgentLib.CoCoAssociation.md 'CoAgentLib\.CoCoAssociation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The associations and exclusions between concepts\.

<a name='CoherenceFramework.CoMeta.CoCoNetworkInputs.CoCoNetworkInputs(System.Collections.Generic.IReadOnlyList_CoAgentLib.CoCoConcept_,System.Collections.Generic.IReadOnlyList_CoAgentLib.CoCoAssociation_,System.Collections.Generic.IReadOnlyList_string_,double).Observed'></a>

`Observed` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

IDs of the attributes marked as observed\.

<a name='CoherenceFramework.CoMeta.CoCoNetworkInputs.CoCoNetworkInputs(System.Collections.Generic.IReadOnlyList_CoAgentLib.CoCoConcept_,System.Collections.Generic.IReadOnlyList_CoAgentLib.CoCoAssociation_,System.Collections.Generic.IReadOnlyList_string_,double).Threshold'></a>

`Threshold` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The acceptance threshold\.

## Properties

<a name='CoherenceFramework.CoMeta.CoCoNetworkInputs.Associations'></a>

### CoCoNetworkInputs\.Associations Property

The associations and exclusions between concepts\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.CoCoAssociation> Associations { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[CoCoAssociation](../CocoAgent/CoAgentLib.CoCoAssociation.md 'CoAgentLib\.CoCoAssociation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoherenceFramework.CoMeta.CoCoNetworkInputs.Concepts'></a>

### CoCoNetworkInputs\.Concepts Property

The concepts with their attribute weights\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.CoCoConcept> Concepts { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[CoCoConcept](../CocoAgent/CoAgentLib.CoCoConcept.md 'CoAgentLib\.CoCoConcept')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoherenceFramework.CoMeta.CoCoNetworkInputs.Observed'></a>

### CoCoNetworkInputs\.Observed Property

IDs of the attributes marked as observed\.

```csharp
public System.Collections.Generic.IReadOnlyList<string> Observed { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoherenceFramework.CoMeta.CoCoNetworkInputs.Threshold'></a>

### CoCoNetworkInputs\.Threshold Property

The acceptance threshold\.

```csharp
public double Threshold { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
