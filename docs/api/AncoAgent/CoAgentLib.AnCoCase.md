---
Modified: 2026-12-14
---

[API reference](../index.md) / [AncoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# AnCoCase Class

The prior explanation and plan concern the entity bound to Focus\.

```csharp
public sealed record AnCoCase : System.IEquatable<CoAgentLib.AnCoCase>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → AnCoCase

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[AnCoCase](CoAgentLib.AnCoCase.md 'CoAgentLib\.AnCoCase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.AnCoCase.AnCoCase(string,string,System.Collections.Generic.IReadOnlyList_CoAgentLib.AnCoRelation_,string,string,string)'></a>

### AnCoCase\(string, string, IReadOnlyList&lt;AnCoRelation\>, string, string, string\) Constructor

The prior explanation and plan concern the entity bound to Focus\.

```csharp
public AnCoCase(string Id, string Purpose, System.Collections.Generic.IReadOnlyList<CoAgentLib.AnCoRelation> Relations, string Focus, string Explanation, string Plan);
```

**Parameters**

<a name='CoAgentLib.AnCoCase.AnCoCase(string,string,System.Collections.Generic.IReadOnlyList_CoAgentLib.AnCoRelation_,string,string,string).Id'></a>

`Id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The unique case ID\.

<a name='CoAgentLib.AnCoCase.AnCoCase(string,string,System.Collections.Generic.IReadOnlyList_CoAgentLib.AnCoRelation_,string,string,string).Purpose'></a>

`Purpose` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The purpose for which the case can be compared\.

<a name='CoAgentLib.AnCoCase.AnCoCase(string,string,System.Collections.Generic.IReadOnlyList_CoAgentLib.AnCoRelation_,string,string,string).Relations'></a>

`Relations` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[AnCoRelation](CoAgentLib.AnCoRelation.md 'CoAgentLib\.AnCoRelation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The relations between the roles of the case\.

<a name='CoAgentLib.AnCoCase.AnCoCase(string,string,System.Collections.Generic.IReadOnlyList_CoAgentLib.AnCoRelation_,string,string,string).Focus'></a>

`Focus` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The role that the explanation and plan concern\.

<a name='CoAgentLib.AnCoCase.AnCoCase(string,string,System.Collections.Generic.IReadOnlyList_CoAgentLib.AnCoRelation_,string,string,string).Explanation'></a>

`Explanation` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The explanation from the prior case\.

<a name='CoAgentLib.AnCoCase.AnCoCase(string,string,System.Collections.Generic.IReadOnlyList_CoAgentLib.AnCoRelation_,string,string,string).Plan'></a>

`Plan` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The plan from the prior case\.

## Properties

<a name='CoAgentLib.AnCoCase.Explanation'></a>

### AnCoCase\.Explanation Property

The explanation from the prior case\.

```csharp
public string Explanation { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.AnCoCase.Focus'></a>

### AnCoCase\.Focus Property

The role that the explanation and plan concern\.

```csharp
public string Focus { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.AnCoCase.Id'></a>

### AnCoCase\.Id Property

The unique case ID\.

```csharp
public string Id { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.AnCoCase.Plan'></a>

### AnCoCase\.Plan Property

The plan from the prior case\.

```csharp
public string Plan { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.AnCoCase.Purpose'></a>

### AnCoCase\.Purpose Property

The purpose for which the case can be compared\.

```csharp
public string Purpose { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.AnCoCase.Relations'></a>

### AnCoCase\.Relations Property

The relations between the roles of the case\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.AnCoRelation> Relations { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[AnCoRelation](CoAgentLib.AnCoRelation.md 'CoAgentLib\.AnCoRelation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
