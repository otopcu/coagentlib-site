---
Modified: 2026-12-14
---

[API reference](../index.md) / [EmcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# EmCoCapability Class

Propagates signed valences along directed relations without changing evidence or plan eligibility\.

```csharp
public sealed class EmCoCapability
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → EmCoCapability

## Methods

<a name='CoAgentLib.EmCoCapability.AdjustPriority(double,double,double)'></a>

### EmCoCapability\.AdjustPriority\(double, double, double\) Method

Apply an explicit signed influence to one goal for one deliberation\.

```csharp
public static double AdjustPriority(double baseline, double appraisal, double influence);
```

**Parameters**

<a name='CoAgentLib.EmCoCapability.AdjustPriority(double,double,double).baseline'></a>

`baseline` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.EmCoCapability.AdjustPriority(double,double,double).appraisal'></a>

`appraisal` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.EmCoCapability.AdjustPriority(double,double,double).influence'></a>

`influence` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.EmCoCapability.Appraise(System.Collections.Generic.IEnumerable_CoAgentLib.EmCoElement_,System.Collections.Generic.IEnumerable_CoAgentLib.EmCoLink_)'></a>

### EmCoCapability\.Appraise\(IEnumerable&lt;EmCoElement\>, IEnumerable&lt;EmCoLink\>\) Method

Uses simultaneous updates and bounded incoming influence, including on cyclic networks\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<string,double> Appraise(System.Collections.Generic.IEnumerable<CoAgentLib.EmCoElement> elements, System.Collections.Generic.IEnumerable<CoAgentLib.EmCoLink> links);
```

**Parameters**

<a name='CoAgentLib.EmCoCapability.Appraise(System.Collections.Generic.IEnumerable_CoAgentLib.EmCoElement_,System.Collections.Generic.IEnumerable_CoAgentLib.EmCoLink_).elements'></a>

`elements` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[EmCoElement](CoAgentLib.EmCoElement.md 'CoAgentLib\.EmCoElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.EmCoCapability.Appraise(System.Collections.Generic.IEnumerable_CoAgentLib.EmCoElement_,System.Collections.Generic.IEnumerable_CoAgentLib.EmCoLink_).links'></a>

`links` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[EmCoLink](CoAgentLib.EmCoLink.md 'CoAgentLib\.EmCoLink')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

**Returns**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')
