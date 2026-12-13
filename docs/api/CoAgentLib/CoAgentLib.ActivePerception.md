---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ActivePerception Class

Selects a measurement using the agent's current uncertainty and remaining observation budget\.

```csharp
public static class ActivePerception
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ActivePerception

## Methods

<a name='CoAgentLib.ActivePerception.Choose(System.Collections.Generic.IEnumerable_CoAgentLib.ObservationOption_,System.Collections.Generic.IEnumerable_string_,int)'></a>

### ActivePerception\.Choose\(IEnumerable&lt;ObservationOption\>, IEnumerable&lt;string\>, int\) Method

Maximizes distinct unresolved questions per cost unit\. Returns null when none is worth taking\.

```csharp
public static CoAgentLib.ObservationOption? Choose(System.Collections.Generic.IEnumerable<CoAgentLib.ObservationOption> options, System.Collections.Generic.IEnumerable<string> unresolved, int remainingBudget);
```

**Parameters**

<a name='CoAgentLib.ActivePerception.Choose(System.Collections.Generic.IEnumerable_CoAgentLib.ObservationOption_,System.Collections.Generic.IEnumerable_string_,int).options'></a>

`options` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[ObservationOption](CoAgentLib.ObservationOption.md 'CoAgentLib\.ObservationOption')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.ActivePerception.Choose(System.Collections.Generic.IEnumerable_CoAgentLib.ObservationOption_,System.Collections.Generic.IEnumerable_string_,int).unresolved'></a>

`unresolved` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.ActivePerception.Choose(System.Collections.Generic.IEnumerable_CoAgentLib.ObservationOption_,System.Collections.Generic.IEnumerable_string_,int).remainingBudget'></a>

`remainingBudget` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

**Returns**

[ObservationOption](CoAgentLib.ObservationOption.md 'CoAgentLib\.ObservationOption')
