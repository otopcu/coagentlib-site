---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskEffectRule Class

Associates context\-dependent task effects with an existing action\-to\-goal support link\.

```csharp
public sealed record TaskEffectRule : System.IEquatable<CoAgentLib.TaskEffectRule>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskEffectRule

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[TaskEffectRule](CoAgentLib.TaskEffectRule.md 'CoAgentLib\.TaskEffectRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Remarks
The authored degree applies when no effect case matches\.

## Constructors

<a name='CoAgentLib.TaskEffectRule.TaskEffectRule(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.TaskEffectCase_)'></a>

### TaskEffectRule\(string, ImmutableArray&lt;TaskEffectCase\>\) Constructor

Associates context\-dependent task effects with an existing action\-to\-goal support link\.

```csharp
public TaskEffectRule(string LinkId, System.Collections.Immutable.ImmutableArray<CoAgentLib.TaskEffectCase> Cases);
```

**Parameters**

<a name='CoAgentLib.TaskEffectRule.TaskEffectRule(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.TaskEffectCase_).LinkId'></a>

`LinkId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier of the support link\.

<a name='CoAgentLib.TaskEffectRule.TaskEffectRule(string,System.Collections.Immutable.ImmutableArray_CoAgentLib.TaskEffectCase_).Cases'></a>

`Cases` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[TaskEffectCase](CoAgentLib.TaskEffectCase.md 'CoAgentLib\.TaskEffectCase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The effect cases to evaluate\.

## Remarks
The authored degree applies when no effect case matches\.

## Properties

<a name='CoAgentLib.TaskEffectRule.Cases'></a>

### TaskEffectRule\.Cases Property

The effect cases to evaluate\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.TaskEffectCase> Cases { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[TaskEffectCase](CoAgentLib.TaskEffectCase.md 'CoAgentLib\.TaskEffectCase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.TaskEffectRule.LinkId'></a>

### TaskEffectRule\.LinkId Property

The identifier of the support link\.

```csharp
public string LinkId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoAgentLib.TaskEffectRule.Load(string)'></a>

### TaskEffectRule\.Load\(string\) Method

Loads a JSON array of task effect rules for a DeCo network\.

```csharp
public static System.Collections.Immutable.ImmutableArray<CoAgentLib.TaskEffectRule> Load(string file);
```

**Parameters**

<a name='CoAgentLib.TaskEffectRule.Load(string).file'></a>

`file` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[TaskEffectRule](CoAgentLib.TaskEffectRule.md 'CoAgentLib\.TaskEffectRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.TaskEffectRule.Parse(string)'></a>

### TaskEffectRule\.Parse\(string\) Method

Reads a JSON array in the same format as a task effect rule file\.

```csharp
public static System.Collections.Immutable.ImmutableArray<CoAgentLib.TaskEffectRule> Parse(string json);
```

**Parameters**

<a name='CoAgentLib.TaskEffectRule.Parse(string).json'></a>

`json` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[TaskEffectRule](CoAgentLib.TaskEffectRule.md 'CoAgentLib\.TaskEffectRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')
