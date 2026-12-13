---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ModelDecision Class

The eligible actions in selection order for one decision, independent of future model edits\.

```csharp
public sealed record ModelDecision : System.IEquatable<CoAgentLib.ModelDecision>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ModelDecision

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ModelDecision](CoAgentLib.ModelDecision.md 'CoAgentLib\.ModelDecision')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ModelDecision.ModelDecision(int,System.TimeSpan,System.Collections.Immutable.ImmutableArray_CoAgentLib.BoundAction_)'></a>

### ModelDecision\(int, TimeSpan, ImmutableArray&lt;BoundAction\>\) Constructor

The eligible actions in selection order for one decision, independent of future model edits\.

```csharp
public ModelDecision(int Revision, System.TimeSpan Time, System.Collections.Immutable.ImmutableArray<CoAgentLib.BoundAction> Actions);
```

**Parameters**

<a name='CoAgentLib.ModelDecision.ModelDecision(int,System.TimeSpan,System.Collections.Immutable.ImmutableArray_CoAgentLib.BoundAction_).Revision'></a>

`Revision` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The DeCo model revision used\.

<a name='CoAgentLib.ModelDecision.ModelDecision(int,System.TimeSpan,System.Collections.Immutable.ImmutableArray_CoAgentLib.BoundAction_).Time'></a>

`Time` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The simulation time of the decision\.

<a name='CoAgentLib.ModelDecision.ModelDecision(int,System.TimeSpan,System.Collections.Immutable.ImmutableArray_CoAgentLib.BoundAction_).Actions'></a>

`Actions` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[BoundAction](CoAgentLib.BoundAction.md 'CoAgentLib\.BoundAction')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The ranked actions, highest activation first\.

## Properties

<a name='CoAgentLib.ModelDecision.Actions'></a>

### ModelDecision\.Actions Property

The ranked actions, highest activation first\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.BoundAction> Actions { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[BoundAction](CoAgentLib.BoundAction.md 'CoAgentLib\.BoundAction')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.ModelDecision.Revision'></a>

### ModelDecision\.Revision Property

The DeCo model revision used\.

```csharp
public int Revision { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.ModelDecision.Selected'></a>

### ModelDecision\.Selected Property

The highest\-ranked accepted action, or null if none was accepted\.

```csharp
public CoAgentLib.BoundAction? Selected { get; }
```

**Property Value**

[BoundAction](CoAgentLib.BoundAction.md 'CoAgentLib\.BoundAction')

<a name='CoAgentLib.ModelDecision.Time'></a>

### ModelDecision\.Time Property

The simulation time of the decision\.

```csharp
public System.TimeSpan Time { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.ModelDecision.UnavailableActions'></a>

### ModelDecision\.UnavailableActions Property

Actions removed because their executable plans were absent or disabled at ranking time\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> UnavailableActions { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')
