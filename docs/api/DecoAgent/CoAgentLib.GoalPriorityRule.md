---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# GoalPriorityRule Class

Derives the runtime priority of a goal from a conjunction of context conditions\.

```csharp
public sealed record GoalPriorityRule : System.IEquatable<CoAgentLib.GoalPriorityRule>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → GoalPriorityRule

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[GoalPriorityRule](CoAgentLib.GoalPriorityRule.md 'CoAgentLib\.GoalPriorityRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.GoalPriorityRule.GoalPriorityRule(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.GoalPriorityCondition_,double,double)'></a>

### GoalPriorityRule\(string, ImmutableArray&lt;GoalPriorityCondition\>, double, double\) Constructor

Derives the runtime priority of a goal from a conjunction of context conditions\.

```csharp
public GoalPriorityRule(string GoalId, System.Collections.Immutable.ImmutableArray<CoAgentLib.GoalPriorityCondition> WhenAll, double Priority, double Otherwise);
```

**Parameters**

<a name='CoAgentLib.GoalPriorityRule.GoalPriorityRule(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.GoalPriorityCondition_,double,double).GoalId'></a>

`GoalId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier of a goal in the DeCo network\.

<a name='CoAgentLib.GoalPriorityRule.GoalPriorityRule(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.GoalPriorityCondition_,double,double).WhenAll'></a>

`WhenAll` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[GoalPriorityCondition](CoAgentLib.GoalPriorityCondition.md 'CoAgentLib\.GoalPriorityCondition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The conditions that must all match for [Priority](CoAgentLib.GoalPriorityRule.md#CoAgentLib.GoalPriorityRule.GoalPriorityRule(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.GoalPriorityCondition_,double,double).Priority 'CoAgentLib\.GoalPriorityRule\.GoalPriorityRule\(string, System\.Collections\.Immutable\.ImmutableArray&lt;CoAgentLib\.GoalPriorityCondition\>, double, double\)\.Priority') to apply\.

<a name='CoAgentLib.GoalPriorityRule.GoalPriorityRule(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.GoalPriorityCondition_,double,double).Priority'></a>

`Priority` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The normalized priority when all conditions match\.

<a name='CoAgentLib.GoalPriorityRule.GoalPriorityRule(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.GoalPriorityCondition_,double,double).Otherwise'></a>

`Otherwise` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The normalized priority when at least one condition differs\.

## Properties

<a name='CoAgentLib.GoalPriorityRule.GoalId'></a>

### GoalPriorityRule\.GoalId Property

The identifier of a goal in the DeCo network\.

```csharp
public string GoalId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.GoalPriorityRule.Otherwise'></a>

### GoalPriorityRule\.Otherwise Property

The normalized priority when at least one condition differs\.

```csharp
public double Otherwise { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GoalPriorityRule.Priority'></a>

### GoalPriorityRule\.Priority Property

The normalized priority when all conditions match\.

```csharp
public double Priority { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GoalPriorityRule.WhenAll'></a>

### GoalPriorityRule\.WhenAll Property

The conditions that must all match for Priority to apply\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.GoalPriorityCondition> WhenAll { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[GoalPriorityCondition](CoAgentLib.GoalPriorityCondition.md 'CoAgentLib\.GoalPriorityCondition')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

## Methods

<a name='CoAgentLib.GoalPriorityRule.Load(string)'></a>

### GoalPriorityRule\.Load\(string\) Method

Loads a JSON array of priority rules for a DeCo network\.

```csharp
public static System.Collections.Immutable.ImmutableArray<CoAgentLib.GoalPriorityRule> Load(string file);
```

**Parameters**

<a name='CoAgentLib.GoalPriorityRule.Load(string).file'></a>

`file` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[GoalPriorityRule](CoAgentLib.GoalPriorityRule.md 'CoAgentLib\.GoalPriorityRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.GoalPriorityRule.Parse(string)'></a>

### GoalPriorityRule\.Parse\(string\) Method

Reads a JSON array in the same format as a priority rule file\.

```csharp
public static System.Collections.Immutable.ImmutableArray<CoAgentLib.GoalPriorityRule> Parse(string json);
```

**Parameters**

<a name='CoAgentLib.GoalPriorityRule.Parse(string).json'></a>

`json` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[GoalPriorityRule](CoAgentLib.GoalPriorityRule.md 'CoAgentLib\.GoalPriorityRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')
