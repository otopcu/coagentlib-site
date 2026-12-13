---
Modified: 2026-12-14
---

[API reference](../index.md) / [AncoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# AnCoCapability Class

Finds complete, injective correspondences for small relational case graphs\.

```csharp
public sealed class AnCoCapability
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → AnCoCapability

## Methods

<a name='CoAgentLib.AnCoCapability.Map(System.Collections.Generic.IEnumerable_CoAgentLib.AnCoCase_,string,System.Collections.Generic.IEnumerable_CoAgentLib.AnCoRelation_)'></a>

### AnCoCapability\.Map\(IEnumerable&lt;AnCoCase\>, string, IEnumerable&lt;AnCoRelation\>\) Method

Returns alternatives for assessment\. A mapping alone establishes no belief\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.AnCoMapping> Map(System.Collections.Generic.IEnumerable<CoAgentLib.AnCoCase> memory, string purpose, System.Collections.Generic.IEnumerable<CoAgentLib.AnCoRelation> situation);
```

**Parameters**

<a name='CoAgentLib.AnCoCapability.Map(System.Collections.Generic.IEnumerable_CoAgentLib.AnCoCase_,string,System.Collections.Generic.IEnumerable_CoAgentLib.AnCoRelation_).memory'></a>

`memory` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[AnCoCase](CoAgentLib.AnCoCase.md 'CoAgentLib\.AnCoCase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.AnCoCapability.Map(System.Collections.Generic.IEnumerable_CoAgentLib.AnCoCase_,string,System.Collections.Generic.IEnumerable_CoAgentLib.AnCoRelation_).purpose'></a>

`purpose` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.AnCoCapability.Map(System.Collections.Generic.IEnumerable_CoAgentLib.AnCoCase_,string,System.Collections.Generic.IEnumerable_CoAgentLib.AnCoRelation_).situation'></a>

`situation` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[AnCoRelation](CoAgentLib.AnCoRelation.md 'CoAgentLib\.AnCoRelation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[AnCoMapping](CoAgentLib.AnCoMapping.md 'CoAgentLib\.AnCoMapping')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
