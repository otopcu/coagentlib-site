---
Modified: 2026-12-14
---

[API reference](../index.md) / [ExcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ExCoNetworkRunner Class

Evaluates ExCo networks authored in CoMeta\.

```csharp
public static class ExCoNetworkRunner
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExCoNetworkRunner

## Methods

<a name='CoAgentLib.ExCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork)'></a>

### ExCoNetworkRunner\.Run\(INetwork\) Method

Evaluates a CoMeta ExCo network using its observation activations as evidence strengths\.

```csharp
public static System.Collections.Generic.IReadOnlyList<CoAgentLib.ExCoNetworkAssessment> Run(CoherenceFramework.CoMeta.INetwork network);
```

**Parameters**

<a name='CoAgentLib.ExCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork).network'></a>

`network` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[ExCoNetworkAssessment](CoAgentLib.ExCoNetworkAssessment.md 'CoAgentLib\.ExCoNetworkAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoAgentLib.ExCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork,System.Collections.Generic.IReadOnlyDictionary_string,double_)'></a>

### ExCoNetworkRunner\.Run\(INetwork, IReadOnlyDictionary&lt;string,double\>\) Method

Evaluates a model using supplied evidence in place of authored strengths\.

```csharp
public static System.Collections.Generic.IReadOnlyList<CoAgentLib.ExCoNetworkAssessment> Run(CoherenceFramework.CoMeta.INetwork network, System.Collections.Generic.IReadOnlyDictionary<string,double>? evidence);
```

**Parameters**

<a name='CoAgentLib.ExCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork,System.Collections.Generic.IReadOnlyDictionary_string,double_).network'></a>

`network` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

<a name='CoAgentLib.ExCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork,System.Collections.Generic.IReadOnlyDictionary_string,double_).evidence'></a>

`evidence` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[ExCoNetworkAssessment](CoAgentLib.ExCoNetworkAssessment.md 'CoAgentLib\.ExCoNetworkAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
