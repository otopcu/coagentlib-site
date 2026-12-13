---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# BinaryExperience Class

An observation recorded before the external outcome becomes known\.

```csharp
public sealed record BinaryExperience : System.IEquatable<CoAgentLib.BinaryExperience>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → BinaryExperience

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[BinaryExperience](CoAgentLib.BinaryExperience.md 'CoAgentLib\.BinaryExperience')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.BinaryExperience.BinaryExperience(string,bool,System.Collections.Immutable.ImmutableArray_string_,string,string,System.Nullable_bool_)'></a>

### BinaryExperience\(string, bool, ImmutableArray&lt;string\>, string, string, Nullable&lt;bool\>\) Constructor

An observation recorded before the external outcome becomes known\.

```csharp
public BinaryExperience(string Id, bool Prediction, System.Collections.Immutable.ImmutableArray<string> Features, string ModelVersion, string Operation, System.Nullable<bool> Reference=null);
```

**Parameters**

<a name='CoAgentLib.BinaryExperience.BinaryExperience(string,bool,System.Collections.Immutable.ImmutableArray_string_,string,string,System.Nullable_bool_).Id'></a>

`Id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The unique experience ID\.

<a name='CoAgentLib.BinaryExperience.BinaryExperience(string,bool,System.Collections.Immutable.ImmutableArray_string_,string,string,System.Nullable_bool_).Prediction'></a>

`Prediction` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

The predicted outcome\.

<a name='CoAgentLib.BinaryExperience.BinaryExperience(string,bool,System.Collections.Immutable.ImmutableArray_string_,string,string,System.Nullable_bool_).Features'></a>

`Features` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

The facts present when the prediction was made\.

<a name='CoAgentLib.BinaryExperience.BinaryExperience(string,bool,System.Collections.Immutable.ImmutableArray_string_,string,string,System.Nullable_bool_).ModelVersion'></a>

`ModelVersion` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The version of the model that made the prediction\.

<a name='CoAgentLib.BinaryExperience.BinaryExperience(string,bool,System.Collections.Immutable.ImmutableArray_string_,string,string,System.Nullable_bool_).Operation'></a>

`Operation` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The operation for which the prediction was made\.

<a name='CoAgentLib.BinaryExperience.BinaryExperience(string,bool,System.Collections.Immutable.ImmutableArray_string_,string,string,System.Nullable_bool_).Reference'></a>

`Reference` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The verified outcome, or null until it is known\.

## Properties

<a name='CoAgentLib.BinaryExperience.Features'></a>

### BinaryExperience\.Features Property

The facts present when the prediction was made\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> Features { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.BinaryExperience.Id'></a>

### BinaryExperience\.Id Property

The unique experience ID\.

```csharp
public string Id { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.BinaryExperience.ModelVersion'></a>

### BinaryExperience\.ModelVersion Property

The version of the model that made the prediction\.

```csharp
public string ModelVersion { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.BinaryExperience.Operation'></a>

### BinaryExperience\.Operation Property

The operation for which the prediction was made\.

```csharp
public string Operation { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.BinaryExperience.Prediction'></a>

### BinaryExperience\.Prediction Property

The predicted outcome\.

```csharp
public bool Prediction { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.BinaryExperience.Reference'></a>

### BinaryExperience\.Reference Property

The verified outcome, or null until it is known\.

```csharp
public System.Nullable<bool> Reference { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')
