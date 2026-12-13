---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ErrorPattern Class

A candidate conjunction discovered in labelled experiences\.

```csharp
public sealed record ErrorPattern : System.IEquatable<CoAgentLib.ErrorPattern>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ErrorPattern

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ErrorPattern](CoAgentLib.ErrorPattern.md 'CoAgentLib\.ErrorPattern')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ErrorPattern.ErrorPattern(System.Collections.Immutable.ImmutableArray_string_,CoAgentLib.ReliabilityCounts,CoAgentLib.ReliabilityCounts)'></a>

### ErrorPattern\(ImmutableArray&lt;string\>, ReliabilityCounts, ReliabilityCounts\) Constructor

A candidate conjunction discovered in labelled experiences\.

```csharp
public ErrorPattern(System.Collections.Immutable.ImmutableArray<string> Premises, CoAgentLib.ReliabilityCounts Inside, CoAgentLib.ReliabilityCounts Outside);
```

**Parameters**

<a name='CoAgentLib.ErrorPattern.ErrorPattern(System.Collections.Immutable.ImmutableArray_string_,CoAgentLib.ReliabilityCounts,CoAgentLib.ReliabilityCounts).Premises'></a>

`Premises` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The facts that must occur together\.

<a name='CoAgentLib.ErrorPattern.ErrorPattern(System.Collections.Immutable.ImmutableArray_string_,CoAgentLib.ReliabilityCounts,CoAgentLib.ReliabilityCounts).Inside'></a>

`Inside` [ReliabilityCounts](CoAgentLib.ReliabilityCounts.md 'CoAgentLib\.ReliabilityCounts')

Prediction counts where all premises hold\.

<a name='CoAgentLib.ErrorPattern.ErrorPattern(System.Collections.Immutable.ImmutableArray_string_,CoAgentLib.ReliabilityCounts,CoAgentLib.ReliabilityCounts).Outside'></a>

`Outside` [ReliabilityCounts](CoAgentLib.ReliabilityCounts.md 'CoAgentLib\.ReliabilityCounts')

Prediction counts for the remaining experiences\.

## Properties

<a name='CoAgentLib.ErrorPattern.Inside'></a>

### ErrorPattern\.Inside Property

Prediction counts where all premises hold\.

```csharp
public CoAgentLib.ReliabilityCounts Inside { get; init; }
```

**Property Value**

[ReliabilityCounts](CoAgentLib.ReliabilityCounts.md 'CoAgentLib\.ReliabilityCounts')

<a name='CoAgentLib.ErrorPattern.Outside'></a>

### ErrorPattern\.Outside Property

Prediction counts for the remaining experiences\.

```csharp
public CoAgentLib.ReliabilityCounts Outside { get; init; }
```

**Property Value**

[ReliabilityCounts](CoAgentLib.ReliabilityCounts.md 'CoAgentLib\.ReliabilityCounts')

<a name='CoAgentLib.ErrorPattern.Premises'></a>

### ErrorPattern\.Premises Property

The facts that must occur together\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> Premises { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')
