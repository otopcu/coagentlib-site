---
Modified: 2026-12-14
---

[API reference](../index.md) / [PecoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PeCoCapability Class

Compares competing interpretations of contact measurements using perceptual coherence\.

```csharp
public sealed class PeCoCapability
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PeCoCapability

## Methods

<a name='CoAgentLib.PeCoCapability.Associate(CoAgentLib.PeCoTrack,System.Collections.Generic.IReadOnlyList_CoAgentLib.PeCoTrack_,CoAgentLib.PeCoAssociationSettings)'></a>

### PeCoCapability\.Associate\(PeCoTrack, IReadOnlyList&lt;PeCoTrack\>, PeCoAssociationSettings\) Method

Assesses which candidate, if any, represents the same contact as the reference\.

```csharp
public CoAgentLib.PeCoAssociation Associate(CoAgentLib.PeCoTrack reference, System.Collections.Generic.IReadOnlyList<CoAgentLib.PeCoTrack> candidates, CoAgentLib.PeCoAssociationSettings settings);
```

**Parameters**

<a name='CoAgentLib.PeCoCapability.Associate(CoAgentLib.PeCoTrack,System.Collections.Generic.IReadOnlyList_CoAgentLib.PeCoTrack_,CoAgentLib.PeCoAssociationSettings).reference'></a>

`reference` [PeCoTrack](CoAgentLib.PeCoTrack.md 'CoAgentLib\.PeCoTrack')

<a name='CoAgentLib.PeCoCapability.Associate(CoAgentLib.PeCoTrack,System.Collections.Generic.IReadOnlyList_CoAgentLib.PeCoTrack_,CoAgentLib.PeCoAssociationSettings).candidates'></a>

`candidates` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[PeCoTrack](CoAgentLib.PeCoTrack.md 'CoAgentLib\.PeCoTrack')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoAgentLib.PeCoCapability.Associate(CoAgentLib.PeCoTrack,System.Collections.Generic.IReadOnlyList_CoAgentLib.PeCoTrack_,CoAgentLib.PeCoAssociationSettings).settings'></a>

`settings` [PeCoAssociationSettings](CoAgentLib.PeCoAssociationSettings.md 'CoAgentLib\.PeCoAssociationSettings')

**Returns**

[PeCoAssociation](CoAgentLib.PeCoAssociation.md 'CoAgentLib\.PeCoAssociation')

## Remarks
Provide positions and velocities in the same frame, units, and decision time\.
