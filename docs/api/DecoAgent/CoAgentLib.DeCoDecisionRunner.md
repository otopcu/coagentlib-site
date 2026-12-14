---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DeCoDecisionRunner Class

Evaluates CoMeta deliberation networks with the DeCo solver\.

```csharp
public static class DeCoDecisionRunner
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DeCoDecisionRunner

## Methods

<a name='CoAgentLib.DeCoDecisionRunner.Run(CoherenceFramework.CoMeta.INetwork)'></a>

### DeCoDecisionRunner\.Run\(INetwork\) Method

Settles a DeCo network and reports a decision for each goal and action\.

```csharp
public static System.Collections.Generic.IReadOnlyList<CoAgentLib.DeCoDecision> Run(CoherenceFramework.CoMeta.INetwork model);
```

**Parameters**

<a name='CoAgentLib.DeCoDecisionRunner.Run(CoherenceFramework.CoMeta.INetwork).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The DeCo network\.

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[DeCoDecision](CoAgentLib.DeCoDecision.md 'CoAgentLib\.DeCoDecision')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')<br>
The decisions in model unit order\.
