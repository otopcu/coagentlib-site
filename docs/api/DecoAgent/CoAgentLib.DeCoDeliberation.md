---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DeCoDeliberation Class

Contains solver decisions and the effective priorities evaluated from context\.

```csharp
public sealed record DeCoDeliberation : System.IEquatable<CoAgentLib.DeCoDeliberation>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DeCoDeliberation

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[DeCoDeliberation](CoAgentLib.DeCoDeliberation.md 'CoAgentLib\.DeCoDeliberation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.DeCoDeliberation.DeCoDeliberation(System.Collections.Generic.IReadOnlyList_CoAgentLib.DeCoDecision_,System.Collections.Generic.IReadOnlyDictionary_string,CoAgentLib.GoalPriorityEvaluation_)'></a>

### DeCoDeliberation\(IReadOnlyList&lt;DeCoDecision\>, IReadOnlyDictionary&lt;string,GoalPriorityEvaluation\>\) Constructor

Contains solver decisions and the effective priorities evaluated from context\.

```csharp
public DeCoDeliberation(System.Collections.Generic.IReadOnlyList<CoAgentLib.DeCoDecision> Decisions, System.Collections.Generic.IReadOnlyDictionary<string,CoAgentLib.GoalPriorityEvaluation> GoalPriorities);
```

**Parameters**

<a name='CoAgentLib.DeCoDeliberation.DeCoDeliberation(System.Collections.Generic.IReadOnlyList_CoAgentLib.DeCoDecision_,System.Collections.Generic.IReadOnlyDictionary_string,CoAgentLib.GoalPriorityEvaluation_).Decisions'></a>

`Decisions` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[DeCoDecision](CoAgentLib.DeCoDecision.md 'CoAgentLib\.DeCoDecision')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The solver decisions for goals and actions\.

<a name='CoAgentLib.DeCoDeliberation.DeCoDeliberation(System.Collections.Generic.IReadOnlyList_CoAgentLib.DeCoDecision_,System.Collections.Generic.IReadOnlyDictionary_string,CoAgentLib.GoalPriorityEvaluation_).GoalPriorities'></a>

`GoalPriorities` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[GoalPriorityEvaluation](CoAgentLib.GoalPriorityEvaluation.md 'CoAgentLib\.GoalPriorityEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

The contextual priority evaluations by goal identifier\.

## Properties

<a name='CoAgentLib.DeCoDeliberation.Decisions'></a>

### DeCoDeliberation\.Decisions Property

The solver decisions for goals and actions\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.DeCoDecision> Decisions { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[DeCoDecision](CoAgentLib.DeCoDecision.md 'CoAgentLib\.DeCoDecision')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

<a name='CoAgentLib.DeCoDeliberation.GoalPriorities'></a>

### DeCoDeliberation\.GoalPriorities Property

The contextual priority evaluations by goal identifier\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<string,CoAgentLib.GoalPriorityEvaluation> GoalPriorities { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[GoalPriorityEvaluation](CoAgentLib.GoalPriorityEvaluation.md 'CoAgentLib\.GoalPriorityEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.DeCoDeliberation.TaskLinks'></a>

### DeCoDeliberation\.TaskLinks Property

Gets the effective degrees and evaluated effects for contextual task links\.

```csharp
public System.Collections.Generic.IReadOnlyDictionary<string,CoAgentLib.TaskLinkEvaluation> TaskLinks { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[TaskLinkEvaluation](CoAgentLib.TaskLinkEvaluation.md 'CoAgentLib\.TaskLinkEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

<a name='CoAgentLib.DeCoDeliberation.Timings'></a>

### DeCoDeliberation\.Timings Property

Runtime forecasts for eligible timed tasks in input order\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.TaskTimeEvaluation> Timings { get; init; }
```

**Property Value**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[TaskTimeEvaluation](CoAgentLib.TaskTimeEvaluation.md 'CoAgentLib\.TaskTimeEvaluation')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
