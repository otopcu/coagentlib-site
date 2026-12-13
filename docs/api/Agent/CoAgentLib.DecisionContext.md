---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DecisionContext Class

A read\-only view of the agent's observations, beliefs, and task applicability for one decision\.

```csharp
public sealed class DecisionContext
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DecisionContext

## Properties

<a name='CoAgentLib.DecisionContext.Applicability'></a>

### DecisionContext\.Applicability Property

Gets the latest known applicability checks, indexed by task identifier\.

```csharp
public System.Collections.Immutable.ImmutableDictionary<string,CoAgentLib.PlanApplicability> Applicability { get; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[PlanApplicability](CoAgentLib.PlanApplicability.md 'CoAgentLib\.PlanApplicability')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')

<a name='CoAgentLib.DecisionContext.Beliefs'></a>

### DecisionContext\.Beliefs Property

Gets the beliefs available at the decision time, indexed by proposition identifier\.

```csharp
public System.Collections.Immutable.ImmutableDictionary<string,CoAgentLib.Belief> Beliefs { get; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[Belief](CoAgentLib.Belief.md 'CoAgentLib\.Belief')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')

<a name='CoAgentLib.DecisionContext.Observations'></a>

### DecisionContext\.Observations Property

Gets the observations available at the decision time, indexed by proposition identifier\.

```csharp
public System.Collections.Immutable.ImmutableDictionary<string,CoAgentLib.Observation> Observations { get; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')[Observation](CoAgentLib.Observation.md 'CoAgentLib\.Observation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutabledictionary-2 'System\.Collections\.Immutable\.ImmutableDictionary\`2')

<a name='CoAgentLib.DecisionContext.SimulationTime'></a>

### DecisionContext\.SimulationTime Property

Gets the time on the agent's clock for which the context was captured\.

```csharp
public System.TimeSpan SimulationTime { get; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

## Methods

<a name='CoAgentLib.DecisionContext.AssumeMissing(CoAgentLib.Proposition,bool)'></a>

### DecisionContext\.AssumeMissing\(Proposition, bool\) Method

Returns an isolated scenario with a possible reading for a missing claim\.
Current beliefs and task checks are preserved\. Nothing is recorded in the World Model\.

```csharp
public CoAgentLib.DecisionContext AssumeMissing(CoAgentLib.Proposition claim, bool holds);
```

**Parameters**

<a name='CoAgentLib.DecisionContext.AssumeMissing(CoAgentLib.Proposition,bool).claim'></a>

`claim` [Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

<a name='CoAgentLib.DecisionContext.AssumeMissing(CoAgentLib.Proposition,bool).holds'></a>

`holds` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

**Returns**

[DecisionContext](CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.DecisionContext.AssumeMissingBelief(CoAgentLib.Proposition,bool)'></a>

### DecisionContext\.AssumeMissingBelief\(Proposition, bool\) Method

Preview acceptance of a report as a belief without inventing a local sensor reading\.

```csharp
public CoAgentLib.DecisionContext AssumeMissingBelief(CoAgentLib.Proposition claim, bool holds);
```

**Parameters**

<a name='CoAgentLib.DecisionContext.AssumeMissingBelief(CoAgentLib.Proposition,bool).claim'></a>

`claim` [Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

<a name='CoAgentLib.DecisionContext.AssumeMissingBelief(CoAgentLib.Proposition,bool).holds'></a>

`holds` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

**Returns**

[DecisionContext](CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.DecisionContext.WithDerivedObservation(CoAgentLib.Proposition,bool,System.Collections.Immutable.ImmutableArray_string_)'></a>

### DecisionContext\.WithDerivedObservation\(Proposition, bool, ImmutableArray&lt;string\>\) Method

Add evidence for a new claim to this decision only\. Existing readings and beliefs take precedence\.

```csharp
public CoAgentLib.DecisionContext WithDerivedObservation(CoAgentLib.Proposition claim, bool holds, System.Collections.Immutable.ImmutableArray<string> evidenceIds);
```

**Parameters**

<a name='CoAgentLib.DecisionContext.WithDerivedObservation(CoAgentLib.Proposition,bool,System.Collections.Immutable.ImmutableArray_string_).claim'></a>

`claim` [Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

<a name='CoAgentLib.DecisionContext.WithDerivedObservation(CoAgentLib.Proposition,bool,System.Collections.Immutable.ImmutableArray_string_).holds'></a>

`holds` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.DecisionContext.WithDerivedObservation(CoAgentLib.Proposition,bool,System.Collections.Immutable.ImmutableArray_string_).evidenceIds'></a>

`evidenceIds` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

**Returns**

[DecisionContext](CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')
