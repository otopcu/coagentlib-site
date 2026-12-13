---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# AnCoNetworkRunner Class

Maps directed case relations onto entities\. Bindings use stable CoMeta unit IDs\.

```csharp
public static class AnCoNetworkRunner
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → AnCoNetworkRunner

## Methods

<a name='CoherenceFramework.CoMeta.AnCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork)'></a>

### AnCoNetworkRunner\.Run\(INetwork\) Method

Compares the prior cases of an AnCo network with the current situation\.

```csharp
public static System.Collections.Generic.IReadOnlyList<CoAgentLib.AnCoMapping> Run(CoherenceFramework.CoMeta.INetwork model);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.AnCoNetworkRunner.Run(CoherenceFramework.CoMeta.INetwork).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The AnCo network\.

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[AnCoMapping](../AncoAgent/CoAgentLib.AnCoMapping.md 'CoAgentLib\.AnCoMapping')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')<br>
The mappings found for the prior cases\.
