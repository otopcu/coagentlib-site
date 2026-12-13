---
Modified: 2026-12-14
---

[API reference](../index.md) / [CocoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# CoCoCapability Class

Exact joint classification for small sets of competing concepts\.

```csharp
public sealed class CoCoCapability
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CoCoCapability

## Methods

<a name='CoAgentLib.CoCoCapability.Classify(System.Collections.Generic.IEnumerable_CoAgentLib.CoCoConcept_,System.Collections.Generic.IEnumerable_CoAgentLib.CoCoAssociation_,System.Collections.Generic.IEnumerable_string_,double)'></a>

### CoCoCapability\.Classify\(IEnumerable&lt;CoCoConcept\>, IEnumerable&lt;CoCoAssociation\>, IEnumerable&lt;string\>, double\) Method

Only concepts with positive direct support compete\. Ties retain just the shared conclusions\.

```csharp
public CoAgentLib.CoCoAssessment Classify(System.Collections.Generic.IEnumerable<CoAgentLib.CoCoConcept> concepts, System.Collections.Generic.IEnumerable<CoAgentLib.CoCoAssociation> associations, System.Collections.Generic.IEnumerable<string> attributes, double threshold=0.5);
```

**Parameters**

<a name='CoAgentLib.CoCoCapability.Classify(System.Collections.Generic.IEnumerable_CoAgentLib.CoCoConcept_,System.Collections.Generic.IEnumerable_CoAgentLib.CoCoAssociation_,System.Collections.Generic.IEnumerable_string_,double).concepts'></a>

`concepts` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[CoCoConcept](CoAgentLib.CoCoConcept.md 'CoAgentLib\.CoCoConcept')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.CoCoCapability.Classify(System.Collections.Generic.IEnumerable_CoAgentLib.CoCoConcept_,System.Collections.Generic.IEnumerable_CoAgentLib.CoCoAssociation_,System.Collections.Generic.IEnumerable_string_,double).associations'></a>

`associations` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[CoCoAssociation](CoAgentLib.CoCoAssociation.md 'CoAgentLib\.CoCoAssociation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.CoCoCapability.Classify(System.Collections.Generic.IEnumerable_CoAgentLib.CoCoConcept_,System.Collections.Generic.IEnumerable_CoAgentLib.CoCoAssociation_,System.Collections.Generic.IEnumerable_string_,double).attributes'></a>

`attributes` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.CoCoCapability.Classify(System.Collections.Generic.IEnumerable_CoAgentLib.CoCoConcept_,System.Collections.Generic.IEnumerable_CoAgentLib.CoCoAssociation_,System.Collections.Generic.IEnumerable_string_,double).threshold'></a>

`threshold` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[CoCoAssessment](CoAgentLib.CoCoAssessment.md 'CoAgentLib\.CoCoAssessment')

<a name='CoAgentLib.CoCoCapability.MeasureSupport(System.Collections.Generic.IEnumerable_CoAgentLib.CoCoConcept_,System.Collections.Generic.IEnumerable_string_)'></a>

### CoCoCapability\.MeasureSupport\(IEnumerable&lt;CoCoConcept\>, IEnumerable&lt;string\>\) Method

Measures raw evidence for each concept before any joint classification\.

```csharp
public static System.Collections.Generic.IReadOnlyDictionary<string,double> MeasureSupport(System.Collections.Generic.IEnumerable<CoAgentLib.CoCoConcept> concepts, System.Collections.Generic.IEnumerable<string> attributes);
```

**Parameters**

<a name='CoAgentLib.CoCoCapability.MeasureSupport(System.Collections.Generic.IEnumerable_CoAgentLib.CoCoConcept_,System.Collections.Generic.IEnumerable_string_).concepts'></a>

`concepts` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[CoCoConcept](CoAgentLib.CoCoConcept.md 'CoAgentLib\.CoCoConcept')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.CoCoCapability.MeasureSupport(System.Collections.Generic.IEnumerable_CoAgentLib.CoCoConcept_,System.Collections.Generic.IEnumerable_string_).attributes'></a>

`attributes` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

**Returns**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')
