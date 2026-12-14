---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# UnitKind Enum

Identifies the role of a unit in a network\.

```csharp
public enum UnitKind
```

## Fields

<a name='CoherenceFramework.CoMeta.UnitKind.Generic'></a>

`Generic` 0

A unit without a specific role\.

<a name='CoherenceFramework.CoMeta.UnitKind.Goal'></a>

`Goal` 1

A DeCo goal\.

<a name='CoherenceFramework.CoMeta.UnitKind.Action'></a>

`Action` 2

A DeCo action\.

<a name='CoherenceFramework.CoMeta.UnitKind.Special'></a>

`Special` 3

A DeCo source unit that supplies a goal priority\.

<a name='CoherenceFramework.CoMeta.UnitKind.Hypothesis'></a>

`Hypothesis` 4

An ExCo hypothesis\.

<a name='CoherenceFramework.CoMeta.UnitKind.Observation'></a>

`Observation` 5

An ExCo observation\.

<a name='CoherenceFramework.CoMeta.UnitKind.Proposition'></a>

`Proposition` 6

A DdCo proposition\.

<a name='CoherenceFramework.CoMeta.UnitKind.Deduction'></a>

`Deduction` 7

A DdCo deduction that joins premises to a conclusion\.

<a name='CoherenceFramework.CoMeta.UnitKind.ReferenceTrack'></a>

`ReferenceTrack` 8

The PeCo track to associate with a candidate\.

<a name='CoherenceFramework.CoMeta.UnitKind.CandidateTrack'></a>

`CandidateTrack` 9

A PeCo track considered as a match for the reference\.

<a name='CoherenceFramework.CoMeta.UnitKind.CaseRole'></a>

`CaseRole` 10

A role in a prior AnCo case\.

<a name='CoherenceFramework.CoMeta.UnitKind.FocusRole'></a>

`FocusRole` 11

The AnCo case role that the explanation and plan concern\.

<a name='CoherenceFramework.CoMeta.UnitKind.Entity'></a>

`Entity` 12

An entity in the current AnCo situation\.

<a name='CoherenceFramework.CoMeta.UnitKind.Attribute'></a>

`Attribute` 13

A CoCo attribute that can be observed\.

<a name='CoherenceFramework.CoMeta.UnitKind.Concept'></a>

`Concept` 14

A CoCo concept to classify\.

<a name='CoherenceFramework.CoMeta.UnitKind.Affect'></a>

`Affect` 15

An EmCo element with a valence\.

<a name='CoherenceFramework.CoMeta.UnitKind.Appraisal'></a>

`Appraisal` 16

An EmCo element that suggests a priority for a DeCo goal\.
