---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ObservationOption Class

An available observation, its cost and the questions its readings could resolve\.

```csharp
public sealed record ObservationOption : System.IEquatable<CoAgentLib.ObservationOption>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ObservationOption

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ObservationOption](CoAgentLib.ObservationOption.md 'CoAgentLib\.ObservationOption')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.ObservationOption.ObservationOption(string,int,System.Collections.Immutable.ImmutableArray_string_)'></a>

### ObservationOption\(string, int, ImmutableArray&lt;string\>\) Constructor

An available observation, its cost and the questions its readings could resolve\.

```csharp
public ObservationOption(string Id, int Cost, System.Collections.Immutable.ImmutableArray<string> Questions);
```

**Parameters**

<a name='CoAgentLib.ObservationOption.ObservationOption(string,int,System.Collections.Immutable.ImmutableArray_string_).Id'></a>

`Id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The unique option ID\.

<a name='CoAgentLib.ObservationOption.ObservationOption(string,int,System.Collections.Immutable.ImmutableArray_string_).Cost'></a>

`Cost` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The positive cost of taking the observation\.

<a name='CoAgentLib.ObservationOption.ObservationOption(string,int,System.Collections.Immutable.ImmutableArray_string_).Questions'></a>

`Questions` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

IDs of the questions the observation could resolve\.

## Properties

<a name='CoAgentLib.ObservationOption.Cost'></a>

### ObservationOption\.Cost Property

The positive cost of taking the observation\.

```csharp
public int Cost { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.ObservationOption.Id'></a>

### ObservationOption\.Id Property

The unique option ID\.

```csharp
public string Id { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.ObservationOption.Questions'></a>

### ObservationOption\.Questions Property

IDs of the questions the observation could resolve\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> Questions { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')
