---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# AuditPolicy Enum

How an audit spends its label budget\.

```csharp
public enum AuditPolicy
```

## Fields

<a name='CoAgentLib.AuditPolicy.Uniform'></a>

`Uniform` 0

Sample from all visits\.

<a name='CoAgentLib.AuditPolicy.Disagreement'></a>

`Disagreement` 1

Sample only visits where the two models disagree about checking\.

<a name='CoAgentLib.AuditPolicy.EarlyStop'></a>

`EarlyStop` 2

Sample disagreements and stop once the bounds settle the decision\.
