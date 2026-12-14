---
Modified: 2026-12-14
---

[API reference](../index.md) / [DdcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# TaskPreconditionRule Class

Requires the listed propositions to hold before an action is considered\.

```csharp
public sealed record TaskPreconditionRule : System.IEquatable<CoAgentLib.TaskPreconditionRule>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → TaskPreconditionRule

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[TaskPreconditionRule](CoAgentLib.TaskPreconditionRule.md 'CoAgentLib\.TaskPreconditionRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.TaskPreconditionRule.TaskPreconditionRule(string,System.Collections.Immutable.ImmutableArray_string_)'></a>

### TaskPreconditionRule\(string, ImmutableArray&lt;string\>\) Constructor

Requires the listed propositions to hold before an action is considered\.

```csharp
public TaskPreconditionRule(string TaskId, System.Collections.Immutable.ImmutableArray<string> Requires);
```

**Parameters**

<a name='CoAgentLib.TaskPreconditionRule.TaskPreconditionRule(string,System.Collections.Immutable.ImmutableArray_string_).TaskId'></a>

`TaskId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier of the task\.

<a name='CoAgentLib.TaskPreconditionRule.TaskPreconditionRule(string,System.Collections.Immutable.ImmutableArray_string_).Requires'></a>

`Requires` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The identifiers of the propositions that must hold\.

## Properties

<a name='CoAgentLib.TaskPreconditionRule.Requires'></a>

### TaskPreconditionRule\.Requires Property

The identifiers of the propositions that must hold\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> Requires { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.TaskPreconditionRule.TaskId'></a>

### TaskPreconditionRule\.TaskId Property

The identifier of the task\.

```csharp
public string TaskId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoAgentLib.TaskPreconditionRule.Load(string)'></a>

### TaskPreconditionRule\.Load\(string\) Method

Loads task requirements declared against a deductive model\.

```csharp
public static System.Collections.Generic.IReadOnlyList<CoAgentLib.TaskPreconditionRule> Load(string path);
```

**Parameters**

<a name='CoAgentLib.TaskPreconditionRule.Load(string).path'></a>

`path` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[TaskPreconditionRule](CoAgentLib.TaskPreconditionRule.md 'CoAgentLib\.TaskPreconditionRule')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
