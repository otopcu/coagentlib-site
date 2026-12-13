---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib').[ReconfigurableDeCoAgent](CoAgentLib.ReconfigurableDeCoAgent.md 'CoAgentLib\.ReconfigurableDeCoAgent')

# ReconfigurableDeCoAgent\.ModelIds Class

The IDs that other capabilities can bind to\.

```csharp
protected sealed record ReconfigurableDeCoAgent.ModelIds : System.IEquatable<CoAgentLib.ReconfigurableDeCoAgent.ModelIds>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ModelIds

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ModelIds](CoAgentLib.ReconfigurableDeCoAgent.ModelIds.md 'CoAgentLib\.ReconfigurableDeCoAgent\.ModelIds')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ReconfigurableDeCoAgent.ModelIds.ModelIds(System.Collections.Immutable.ImmutableHashSet_string_,System.Collections.Immutable.ImmutableHashSet_string_)'></a>

### ModelIds\(ImmutableHashSet&lt;string\>, ImmutableHashSet&lt;string\>\) Constructor

The IDs that other capabilities can bind to\.

```csharp
public ModelIds(System.Collections.Immutable.ImmutableHashSet<string> Goals, System.Collections.Immutable.ImmutableHashSet<string> Actions);
```

**Parameters**

<a name='CoAgentLib.ReconfigurableDeCoAgent.ModelIds.ModelIds(System.Collections.Immutable.ImmutableHashSet_string_,System.Collections.Immutable.ImmutableHashSet_string_).Goals'></a>

`Goals` [System\.Collections\.Immutable\.ImmutableHashSet&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablehashset-1 'System\.Collections\.Immutable\.ImmutableHashSet\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablehashset-1 'System\.Collections\.Immutable\.ImmutableHashSet\`1')

The goal IDs\.

<a name='CoAgentLib.ReconfigurableDeCoAgent.ModelIds.ModelIds(System.Collections.Immutable.ImmutableHashSet_string_,System.Collections.Immutable.ImmutableHashSet_string_).Actions'></a>

`Actions` [System\.Collections\.Immutable\.ImmutableHashSet&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablehashset-1 'System\.Collections\.Immutable\.ImmutableHashSet\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablehashset-1 'System\.Collections\.Immutable\.ImmutableHashSet\`1')

The action IDs\.

## Properties

<a name='CoAgentLib.ReconfigurableDeCoAgent.ModelIds.Actions'></a>

### ReconfigurableDeCoAgent\.ModelIds\.Actions Property

The action IDs\.

```csharp
public System.Collections.Immutable.ImmutableHashSet<string> Actions { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableHashSet&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablehashset-1 'System\.Collections\.Immutable\.ImmutableHashSet\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablehashset-1 'System\.Collections\.Immutable\.ImmutableHashSet\`1')

<a name='CoAgentLib.ReconfigurableDeCoAgent.ModelIds.Goals'></a>

### ReconfigurableDeCoAgent\.ModelIds\.Goals Property

The goal IDs\.

```csharp
public System.Collections.Immutable.ImmutableHashSet<string> Goals { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableHashSet&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablehashset-1 'System\.Collections\.Immutable\.ImmutableHashSet\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablehashset-1 'System\.Collections\.Immutable\.ImmutableHashSet\`1')

<a name='CoAgentLib.ReconfigurableDeCoAgent.ModelIds.Plans'></a>

### ReconfigurableDeCoAgent\.ModelIds\.Plans Property

Plan keys by action ID\.

```csharp
public System.Collections.Immutable.ImmutableDictionary<string,string> Plans { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')
