---
Modified: 2026-12-14
---

[API reference](../index.md) / [CocoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# CoCoConcept Class

Signed contributions from observed attributes of a single entity\.

```csharp
public sealed record CoCoConcept : System.IEquatable<CoAgentLib.CoCoConcept>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CoCoConcept

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[CoCoConcept](CoAgentLib.CoCoConcept.md 'CoAgentLib\.CoCoConcept')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.CoCoConcept.CoCoConcept(string,System.Collections.Generic.IReadOnlyDictionary_string,double_)'></a>

### CoCoConcept\(string, IReadOnlyDictionary&lt;string,double\>\) Constructor

Signed contributions from observed attributes of a single entity\.

```csharp
public CoCoConcept(string Id, System.Collections.Generic.IReadOnlyDictionary<string,double> Attributes);
```

**Parameters**

<a name='CoAgentLib.CoCoConcept.CoCoConcept(string,System.Collections.Generic.IReadOnlyDictionary_string,double_).Id'></a>

`Id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The unique concept ID\.

<a name='CoAgentLib.CoCoConcept.CoCoConcept(string,System.Collections.Generic.IReadOnlyDictionary_string,double_).Attributes'></a>

`Attributes` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

Weights from \-1 to 1 by attribute ID\.

## Properties

<a name='CoAgentLib.CoCoConcept.Attributes'></a>

### CoCoConcept\.Attributes Property

Weights from \-1 to 1 by attribute ID\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<string,double> Attributes { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.CoCoConcept.Id'></a>

### CoCoConcept\.Id Property

The unique concept ID\.

```csharp
public string Id { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
