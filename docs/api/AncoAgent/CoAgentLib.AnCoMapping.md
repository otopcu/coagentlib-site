---
Modified: 2026-12-14
---

[API reference](../index.md) / [AncoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# AnCoMapping Class

A complete match between a prior case and the current situation\.

```csharp
public sealed record AnCoMapping : System.IEquatable<CoAgentLib.AnCoMapping>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → AnCoMapping

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[AnCoMapping](CoAgentLib.AnCoMapping.md 'CoAgentLib\.AnCoMapping')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.AnCoMapping.AnCoMapping(string,System.Collections.Generic.IReadOnlyDictionary_string,string_,string,string,string)'></a>

### AnCoMapping\(string, IReadOnlyDictionary&lt;string,string\>, string, string, string\) Constructor

A complete match between a prior case and the current situation\.

```csharp
public AnCoMapping(string CaseId, System.Collections.Generic.IReadOnlyDictionary<string,string> Bindings, string Entity, string Explanation, string Plan);
```

**Parameters**

<a name='CoAgentLib.AnCoMapping.AnCoMapping(string,System.Collections.Generic.IReadOnlyDictionary_string,string_,string,string,string).CaseId'></a>

`CaseId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the matched case\.

<a name='CoAgentLib.AnCoMapping.AnCoMapping(string,System.Collections.Generic.IReadOnlyDictionary_string,string_,string,string,string).Bindings'></a>

`Bindings` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

Entity IDs by role\.

<a name='CoAgentLib.AnCoMapping.AnCoMapping(string,System.Collections.Generic.IReadOnlyDictionary_string,string_,string,string,string).Entity'></a>

`Entity` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The entity bound to the focus role\.

<a name='CoAgentLib.AnCoMapping.AnCoMapping(string,System.Collections.Generic.IReadOnlyDictionary_string,string_,string,string,string).Explanation'></a>

`Explanation` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The explanation proposed by the case\.

<a name='CoAgentLib.AnCoMapping.AnCoMapping(string,System.Collections.Generic.IReadOnlyDictionary_string,string_,string,string,string).Plan'></a>

`Plan` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The plan proposed by the case\.

## Properties

<a name='CoAgentLib.AnCoMapping.Bindings'></a>

### AnCoMapping\.Bindings Property

Entity IDs by role\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<string,string> Bindings { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.AnCoMapping.CaseId'></a>

### AnCoMapping\.CaseId Property

The ID of the matched case\.

```csharp
public string CaseId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.AnCoMapping.Entity'></a>

### AnCoMapping\.Entity Property

The entity bound to the focus role\.

```csharp
public string Entity { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.AnCoMapping.Explanation'></a>

### AnCoMapping\.Explanation Property

The explanation proposed by the case\.

```csharp
public string Explanation { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.AnCoMapping.Plan'></a>

### AnCoMapping\.Plan Property

The plan proposed by the case\.

```csharp
public string Plan { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
