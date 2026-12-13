---
Modified: 2026-12-14
---

[API reference](../index.md) / [ExcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ExCoExplanation Class

States that one or more propositions jointly explain another\.

```csharp
public sealed record ExCoExplanation : System.IEquatable<CoAgentLib.ExCoExplanation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExCoExplanation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ExCoExplanation](CoAgentLib.ExCoExplanation.md 'CoAgentLib\.ExCoExplanation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ExCoExplanation.ExCoExplanation(string,System.Collections.Generic.IReadOnlyList_string_)'></a>

### ExCoExplanation\(string, IReadOnlyList&lt;string\>\) Constructor

States that one or more propositions jointly explain another\.

```csharp
public ExCoExplanation(string ExplainedId, System.Collections.Generic.IReadOnlyList<string> ExplainingIds);
```

**Parameters**

<a name='CoAgentLib.ExCoExplanation.ExCoExplanation(string,System.Collections.Generic.IReadOnlyList_string_).ExplainedId'></a>

`ExplainedId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the explained proposition\.

<a name='CoAgentLib.ExCoExplanation.ExCoExplanation(string,System.Collections.Generic.IReadOnlyList_string_).ExplainingIds'></a>

`ExplainingIds` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The distinct IDs of the explaining propositions\.

## Properties

<a name='CoAgentLib.ExCoExplanation.ExplainedId'></a>

### ExCoExplanation\.ExplainedId Property

The ID of the explained proposition\.

```csharp
public string ExplainedId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.ExCoExplanation.ExplainingIds'></a>

### ExCoExplanation\.ExplainingIds Property

The distinct IDs of the explaining propositions\.

```csharp
public System.Collections.Generic.IReadOnlyList<string> ExplainingIds { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
