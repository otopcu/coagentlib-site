---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# EmCoEvaluation Class

The result of an EmCo evaluation\.

```csharp
public sealed record EmCoEvaluation : System.IEquatable<CoherenceFramework.CoMeta.EmCoEvaluation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → EmCoEvaluation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[EmCoEvaluation](CoherenceFramework.CoMeta.EmCoEvaluation.md 'CoherenceFramework\.CoMeta\.EmCoEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.EmCoEvaluation.EmCoEvaluation(System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IReadOnlyDictionary_string,double_)'></a>

### EmCoEvaluation\(IReadOnlyDictionary&lt;string,double\>, IReadOnlyDictionary&lt;string,double\>\) Constructor

The result of an EmCo evaluation\.

```csharp
public EmCoEvaluation(System.Collections.Generic.IReadOnlyDictionary<string,double> Valences, System.Collections.Generic.IReadOnlyDictionary<string,double> GoalPriorities);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.EmCoEvaluation.EmCoEvaluation(System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IReadOnlyDictionary_string,double_).Valences'></a>

`Valences` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

Computed valences by unit ID\.

<a name='CoherenceFramework.CoMeta.EmCoEvaluation.EmCoEvaluation(System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IReadOnlyDictionary_string,double_).GoalPriorities'></a>

`GoalPriorities` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

Suggested priorities by DeCo goal ID\.

## Properties

<a name='CoherenceFramework.CoMeta.EmCoEvaluation.GoalPriorities'></a>

### EmCoEvaluation\.GoalPriorities Property

Suggested priorities by DeCo goal ID\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<string,double> GoalPriorities { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoherenceFramework.CoMeta.EmCoEvaluation.Valences'></a>

### EmCoEvaluation\.Valences Property

Computed valences by unit ID\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<string,double> Valences { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')
