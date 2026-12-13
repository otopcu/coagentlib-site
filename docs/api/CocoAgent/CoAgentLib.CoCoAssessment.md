---
Modified: 2026-12-14
---

[API reference](../index.md) / [CocoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# CoCoAssessment Class

The result of a joint classification\.

```csharp
public sealed record CoCoAssessment : System.IEquatable<CoAgentLib.CoCoAssessment>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CoCoAssessment

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[CoCoAssessment](CoAgentLib.CoCoAssessment.md 'CoAgentLib\.CoCoAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.CoCoAssessment.CoCoAssessment(System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IReadOnlyList_string_,System.Collections.Generic.IReadOnlyList_string_,double)'></a>

### CoCoAssessment\(IReadOnlyDictionary&lt;string,double\>, IReadOnlyList&lt;string\>, IReadOnlyList&lt;string\>, double\) Constructor

The result of a joint classification\.

```csharp
public CoCoAssessment(System.Collections.Generic.IReadOnlyDictionary<string,double> DirectSupport, System.Collections.Generic.IReadOnlyList<string> Accepted, System.Collections.Generic.IReadOnlyList<string> Undetermined, double Score);
```

**Parameters**

<a name='CoAgentLib.CoCoAssessment.CoCoAssessment(System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IReadOnlyList_string_,System.Collections.Generic.IReadOnlyList_string_,double).DirectSupport'></a>

`DirectSupport` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

The support from observed attributes, by concept ID\.

<a name='CoAgentLib.CoCoAssessment.CoCoAssessment(System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IReadOnlyList_string_,System.Collections.Generic.IReadOnlyList_string_,double).Accepted'></a>

`Accepted` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

IDs of the concepts accepted in every best classification\.

<a name='CoAgentLib.CoCoAssessment.CoCoAssessment(System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IReadOnlyList_string_,System.Collections.Generic.IReadOnlyList_string_,double).Undetermined'></a>

`Undetermined` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

IDs of the concepts accepted in only some of the best classifications\.

<a name='CoAgentLib.CoCoAssessment.CoCoAssessment(System.Collections.Generic.IReadOnlyDictionary_string,double_,System.Collections.Generic.IReadOnlyList_string_,System.Collections.Generic.IReadOnlyList_string_,double).Score'></a>

`Score` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The score of the best classification\.

## Properties

<a name='CoAgentLib.CoCoAssessment.Accepted'></a>

### CoCoAssessment\.Accepted Property

IDs of the concepts accepted in every best classification\.

```csharp
public System.Collections.Generic.IReadOnlyList<string> Accepted { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoAgentLib.CoCoAssessment.DirectSupport'></a>

### CoCoAssessment\.DirectSupport Property

The support from observed attributes, by concept ID\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<string,double> DirectSupport { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.CoCoAssessment.Score'></a>

### CoCoAssessment\.Score Property

The score of the best classification\.

```csharp
public double Score { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.CoCoAssessment.Undetermined'></a>

### CoCoAssessment\.Undetermined Property

IDs of the concepts accepted in only some of the best classifications\.

```csharp
public System.Collections.Generic.IReadOnlyList<string> Undetermined { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
