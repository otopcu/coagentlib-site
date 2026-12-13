---
Modified: 2026-12-14
---

[API reference](../index.md) / [ExcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ExCoModel Class

The propositions and constraints of an explanatory coherence assessment\.

```csharp
public sealed record ExCoModel : System.IEquatable<CoAgentLib.ExCoModel>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExCoModel

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ExCoModel](CoAgentLib.ExCoModel.md 'CoAgentLib\.ExCoModel')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ExCoModel.ExCoModel(System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoProposition_,System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoExplanation_,System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoConflict_)'></a>

### ExCoModel\(IReadOnlyList&lt;ExCoProposition\>, IReadOnlyList&lt;ExCoExplanation\>, IReadOnlyList&lt;ExCoConflict\>\) Constructor

The propositions and constraints of an explanatory coherence assessment\.

```csharp
public ExCoModel(System.Collections.Generic.IReadOnlyList<CoAgentLib.ExCoProposition> Propositions, System.Collections.Generic.IReadOnlyList<CoAgentLib.ExCoExplanation> Explanations, System.Collections.Generic.IReadOnlyList<CoAgentLib.ExCoConflict> Conflicts);
```

**Parameters**

<a name='CoAgentLib.ExCoModel.ExCoModel(System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoProposition_,System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoExplanation_,System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoConflict_).Propositions'></a>

`Propositions` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[ExCoProposition](CoAgentLib.ExCoProposition.md 'CoAgentLib\.ExCoProposition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The propositions to assess\.

<a name='CoAgentLib.ExCoModel.ExCoModel(System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoProposition_,System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoExplanation_,System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoConflict_).Explanations'></a>

`Explanations` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[ExCoExplanation](CoAgentLib.ExCoExplanation.md 'CoAgentLib\.ExCoExplanation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The explanations between propositions\.

<a name='CoAgentLib.ExCoModel.ExCoModel(System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoProposition_,System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoExplanation_,System.Collections.Generic.IReadOnlyList_CoAgentLib.ExCoConflict_).Conflicts'></a>

`Conflicts` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[ExCoConflict](CoAgentLib.ExCoConflict.md 'CoAgentLib\.ExCoConflict')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The conflicts between propositions\.

## Properties

<a name='CoAgentLib.ExCoModel.Conflicts'></a>

### ExCoModel\.Conflicts Property

The conflicts between propositions\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.ExCoConflict> Conflicts { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[ExCoConflict](CoAgentLib.ExCoConflict.md 'CoAgentLib\.ExCoConflict')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoAgentLib.ExCoModel.Explanations'></a>

### ExCoModel\.Explanations Property

The explanations between propositions\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.ExCoExplanation> Explanations { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[ExCoExplanation](CoAgentLib.ExCoExplanation.md 'CoAgentLib\.ExCoExplanation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoAgentLib.ExCoModel.Propositions'></a>

### ExCoModel\.Propositions Property

The propositions to assess\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.ExCoProposition> Propositions { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[ExCoProposition](CoAgentLib.ExCoProposition.md 'CoAgentLib\.ExCoProposition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
