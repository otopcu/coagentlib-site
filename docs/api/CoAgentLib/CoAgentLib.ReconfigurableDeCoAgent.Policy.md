---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib').[ReconfigurableDeCoAgent](CoAgentLib.ReconfigurableDeCoAgent.md 'CoAgentLib\.ReconfigurableDeCoAgent')

# ReconfigurableDeCoAgent\.Policy Class

A validated DeCo model with its plan bindings\.

```csharp
protected sealed record ReconfigurableDeCoAgent.Policy : System.IEquatable<CoAgentLib.ReconfigurableDeCoAgent.Policy>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → Policy

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[Policy](CoAgentLib.ReconfigurableDeCoAgent.Policy.md 'CoAgentLib\.ReconfigurableDeCoAgent\.Policy')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ReconfigurableDeCoAgent.Policy.Policy(CoherenceFramework.CoMeta.INetwork,System.Collections.Immutable.ImmutableDictionary_string,string_,CoAgentLib.ReconfigurableDeCoAgent.ModelIds,int)'></a>

### Policy\(INetwork, ImmutableDictionary&lt;string,string\>, ModelIds, int\) Constructor

A validated DeCo model with its plan bindings\.

```csharp
public Policy(CoherenceFramework.CoMeta.INetwork Model, System.Collections.Immutable.ImmutableDictionary<string,string> Bindings, CoAgentLib.ReconfigurableDeCoAgent.ModelIds Ids, int Revision);
```

**Parameters**

<a name='CoAgentLib.ReconfigurableDeCoAgent.Policy.Policy(CoherenceFramework.CoMeta.INetwork,System.Collections.Immutable.ImmutableDictionary_string,string_,CoAgentLib.ReconfigurableDeCoAgent.ModelIds,int).Model'></a>

`Model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The DeCo network\.

<a name='CoAgentLib.ReconfigurableDeCoAgent.Policy.Policy(CoherenceFramework.CoMeta.INetwork,System.Collections.Immutable.ImmutableDictionary_string,string_,CoAgentLib.ReconfigurableDeCoAgent.ModelIds,int).Bindings'></a>

`Bindings` [System\.Collections\.Immutable\.ImmutableDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')

Plan keys by action ID\.

<a name='CoAgentLib.ReconfigurableDeCoAgent.Policy.Policy(CoherenceFramework.CoMeta.INetwork,System.Collections.Immutable.ImmutableDictionary_string,string_,CoAgentLib.ReconfigurableDeCoAgent.ModelIds,int).Ids'></a>

`Ids` [ModelIds](CoAgentLib.ReconfigurableDeCoAgent.ModelIds.md 'CoAgentLib\.ReconfigurableDeCoAgent\.ModelIds')

The goal and action IDs of the model\.

<a name='CoAgentLib.ReconfigurableDeCoAgent.Policy.Policy(CoherenceFramework.CoMeta.INetwork,System.Collections.Immutable.ImmutableDictionary_string,string_,CoAgentLib.ReconfigurableDeCoAgent.ModelIds,int).Revision'></a>

`Revision` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The installed revision number\.

## Properties

<a name='CoAgentLib.ReconfigurableDeCoAgent.Policy.Bindings'></a>

### ReconfigurableDeCoAgent\.Policy\.Bindings Property

Plan keys by action ID\.

```csharp
public System.Collections.Immutable.ImmutableDictionary<string,string> Bindings { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')

<a name='CoAgentLib.ReconfigurableDeCoAgent.Policy.Ids'></a>

### ReconfigurableDeCoAgent\.Policy\.Ids Property

The goal and action IDs of the model\.

```csharp
public CoAgentLib.ReconfigurableDeCoAgent.ModelIds Ids { get; init; }
```

**Property Value**

[ModelIds](CoAgentLib.ReconfigurableDeCoAgent.ModelIds.md 'CoAgentLib\.ReconfigurableDeCoAgent\.ModelIds')

<a name='CoAgentLib.ReconfigurableDeCoAgent.Policy.Model'></a>

### ReconfigurableDeCoAgent\.Policy\.Model Property

The DeCo network\.

```csharp
public CoherenceFramework.CoMeta.INetwork Model { get; init; }
```

**Property Value**

[INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

<a name='CoAgentLib.ReconfigurableDeCoAgent.Policy.Revision'></a>

### ReconfigurableDeCoAgent\.Policy\.Revision Property

The installed revision number\.

```csharp
public int Revision { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')
