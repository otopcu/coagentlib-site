---
Modified: 2026-12-14
---

[API reference](../index.md) / [DdcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DdCoDeduction Class

Declares that a set of premises jointly entails a conclusion\.

```csharp
public sealed record DdCoDeduction : System.IEquatable<CoAgentLib.DdCoDeduction>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DdCoDeduction

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[DdCoDeduction](CoAgentLib.DdCoDeduction.md 'CoAgentLib\.DdCoDeduction')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.DdCoDeduction.DdCoDeduction(string,System.Collections.Generic.IReadOnlyList_string_)'></a>

### DdCoDeduction\(string, IReadOnlyList&lt;string\>\) Constructor

Declares that a set of premises jointly entails a conclusion\.

```csharp
public DdCoDeduction(string ConclusionId, System.Collections.Generic.IReadOnlyList<string> PremiseIds);
```

**Parameters**

<a name='CoAgentLib.DdCoDeduction.DdCoDeduction(string,System.Collections.Generic.IReadOnlyList_string_).ConclusionId'></a>

`ConclusionId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the proposition entailed by the premises\.

<a name='CoAgentLib.DdCoDeduction.DdCoDeduction(string,System.Collections.Generic.IReadOnlyList_string_).PremiseIds'></a>

`PremiseIds` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The IDs of the distinct propositions used together in the deduction\.

## Properties

<a name='CoAgentLib.DdCoDeduction.ConclusionId'></a>

### DdCoDeduction\.ConclusionId Property

The ID of the proposition entailed by the premises\.

```csharp
public string ConclusionId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.DdCoDeduction.PremiseIds'></a>

### DdCoDeduction\.PremiseIds Property

The IDs of the distinct propositions used together in the deduction\.

```csharp
public System.Collections.Generic.IReadOnlyList<string> PremiseIds { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
