---
Modified: 2026-12-14
---

[API reference](../index.md) / [ExcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ExCoCapability Class

Provides explanatory coherence for a CoMeta network\.

```csharp
public sealed class ExCoCapability
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExCoCapability

## Methods

<a name='CoAgentLib.ExCoCapability.Explain(CoherenceFramework.CoMeta.INetwork)'></a>

### ExCoCapability\.Explain\(INetwork\) Method

Evaluates a network using the evidence strengths on its observation units\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.ExCoNetworkAssessment> Explain(CoherenceFramework.CoMeta.INetwork model);
```

**Parameters**

<a name='CoAgentLib.ExCoCapability.Explain(CoherenceFramework.CoMeta.INetwork).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The ExCo network to evaluate\.

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[ExCoNetworkAssessment](CoAgentLib.ExCoNetworkAssessment.md 'CoAgentLib\.ExCoNetworkAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')<br>
The final activation of each proposition in the network\.

<a name='CoAgentLib.ExCoCapability.Explain(CoherenceFramework.CoMeta.INetwork,System.Collections.Generic.IReadOnlyDictionary_string,double_)'></a>

### ExCoCapability\.Explain\(INetwork, IReadOnlyDictionary&lt;string,double\>\) Method

Evaluates a network using current evidence keyed by the model's observation IDs\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.ExCoNetworkAssessment> Explain(CoherenceFramework.CoMeta.INetwork model, System.Collections.Generic.IReadOnlyDictionary<string,double> evidence);
```

**Parameters**

<a name='CoAgentLib.ExCoCapability.Explain(CoherenceFramework.CoMeta.INetwork,System.Collections.Generic.IReadOnlyDictionary_string,double_).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

<a name='CoAgentLib.ExCoCapability.Explain(CoherenceFramework.CoMeta.INetwork,System.Collections.Generic.IReadOnlyDictionary_string,double_).evidence'></a>

`evidence` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[ExCoNetworkAssessment](CoAgentLib.ExCoNetworkAssessment.md 'CoAgentLib\.ExCoNetworkAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
