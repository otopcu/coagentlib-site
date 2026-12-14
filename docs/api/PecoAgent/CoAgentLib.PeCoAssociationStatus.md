---
Modified: 2026-12-14
---

[API reference](../index.md) / [PecoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PeCoAssociationStatus Enum

Describes whether the available percepts establish a unique association\.

```csharp
public enum PeCoAssociationStatus
```

## Fields

<a name='CoAgentLib.PeCoAssociationStatus.NoMatch'></a>

`NoMatch` 0

No candidate is acceptable\.

<a name='CoAgentLib.PeCoAssociationStatus.Ambiguous'></a>

`Ambiguous` 1

The best candidate does not lead the runner\-up by the required margin\.

<a name='CoAgentLib.PeCoAssociationStatus.Matched'></a>

`Matched` 2

One candidate is the unique match\.
