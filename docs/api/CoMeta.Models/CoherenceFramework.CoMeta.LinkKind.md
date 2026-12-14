---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# LinkKind Enum

Identifies the relationship that a link represents\.

```csharp
public enum LinkKind
```

## Fields

<a name='CoherenceFramework.CoMeta.LinkKind.Generic'></a>

`Generic` 0

A link without a specific relationship\.

<a name='CoherenceFramework.CoMeta.LinkKind.Excitatory'></a>

`Excitatory` 1

DeCo support between goals or actions\.

<a name='CoherenceFramework.CoMeta.LinkKind.Inhibitory'></a>

`Inhibitory` 2

DeCo incompatibility between goals or actions\.

<a name='CoherenceFramework.CoMeta.LinkKind.GoalExcitation'></a>

`GoalExcitation` 3

A DeCo priority input from a special unit to a goal\.

<a name='CoherenceFramework.CoMeta.LinkKind.Explanation'></a>

`Explanation` 4

An ExCo link from an explaining proposition to the explained proposition\.

<a name='CoherenceFramework.CoMeta.LinkKind.Conflict'></a>

`Conflict` 5

An ExCo conflict between two propositions\.

<a name='CoherenceFramework.CoMeta.LinkKind.Premise'></a>

`Premise` 6

A DdCo link from a premise to a deduction\.

<a name='CoherenceFramework.CoMeta.LinkKind.Conclusion'></a>

`Conclusion` 7

A DdCo link from a deduction to its conclusion\.

<a name='CoherenceFramework.CoMeta.LinkKind.Contradiction'></a>

`Contradiction` 8

A DdCo contradiction between two propositions\.

<a name='CoherenceFramework.CoMeta.LinkKind.Relation'></a>

`Relation` 9

A named AnCo relation between roles or entities\.

<a name='CoherenceFramework.CoMeta.LinkKind.AttributeSupport'></a>

`AttributeSupport` 10

A weighted CoCo link from an attribute to a concept\.

<a name='CoherenceFramework.CoMeta.LinkKind.Association'></a>

`Association` 11

A weighted CoCo association between two concepts\.

<a name='CoherenceFramework.CoMeta.LinkKind.Exclusion'></a>

`Exclusion` 12

A CoCo constraint that prevents accepting both concepts\.

<a name='CoherenceFramework.CoMeta.LinkKind.Influence'></a>

`Influence` 13

A directed, weighted EmCo influence\.
