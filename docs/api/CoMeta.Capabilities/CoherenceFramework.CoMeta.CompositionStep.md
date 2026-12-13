---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# CompositionStep Class

The result of one composed input in a decision\.

```csharp
public sealed record CompositionStep : System.IEquatable<CoherenceFramework.CoMeta.CompositionStep>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CompositionStep

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[CompositionStep](CoherenceFramework.CoMeta.CompositionStep.md 'CoherenceFramework\.CoMeta\.CompositionStep')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.CompositionStep.CompositionStep(string,string,string,string,bool,System.Collections.Immutable.ImmutableArray_string_,System.Nullable_double_)'></a>

### CompositionStep\(string, string, string, string, bool, ImmutableArray&lt;string\>, Nullable&lt;double\>\) Constructor

The result of one composed input in a decision\.

```csharp
public CompositionStep(string Kind, string Input, string Target, string Result, bool Applied, System.Collections.Immutable.ImmutableArray<string> EvidenceIds, System.Nullable<double> Priority=null);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.CompositionStep.CompositionStep(string,string,string,string,bool,System.Collections.Immutable.ImmutableArray_string_,System.Nullable_double_).Kind'></a>

`Kind` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The coherence type, such as PeCo or EmCo\.

<a name='CoherenceFramework.CoMeta.CompositionStep.CompositionStep(string,string,string,string,bool,System.Collections.Immutable.ImmutableArray_string_,System.Nullable_double_).Input'></a>

`Input` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The observation ID that activates the input\.

<a name='CoherenceFramework.CoMeta.CompositionStep.CompositionStep(string,string,string,string,bool,System.Collections.Immutable.ImmutableArray_string_,System.Nullable_double_).Target'></a>

`Target` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The claim, goal or action that the input affects\.

<a name='CoherenceFramework.CoMeta.CompositionStep.CompositionStep(string,string,string,string,bool,System.Collections.Immutable.ImmutableArray_string_,System.Nullable_double_).Result'></a>

`Result` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

A short description of the result\.

<a name='CoherenceFramework.CoMeta.CompositionStep.CompositionStep(string,string,string,string,bool,System.Collections.Immutable.ImmutableArray_string_,System.Nullable_double_).Applied'></a>

`Applied` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether the result affected the decision\.

<a name='CoherenceFramework.CoMeta.CompositionStep.CompositionStep(string,string,string,string,bool,System.Collections.Immutable.ImmutableArray_string_,System.Nullable_double_).EvidenceIds'></a>

`EvidenceIds` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

IDs of the supporting evidence\.

<a name='CoherenceFramework.CoMeta.CompositionStep.CompositionStep(string,string,string,string,bool,System.Collections.Immutable.ImmutableArray_string_,System.Nullable_double_).Priority'></a>

`Priority` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The goal priority computed by EmCo, otherwise null\.

## Properties

<a name='CoherenceFramework.CoMeta.CompositionStep.Applied'></a>

### CompositionStep\.Applied Property

Whether the result affected the decision\.

```csharp
public bool Applied { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.CompositionStep.EvidenceIds'></a>

### CompositionStep\.EvidenceIds Property

IDs of the supporting evidence\.

```csharp
public System.Collections.Immutable.ImmutableArray<string> EvidenceIds { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoherenceFramework.CoMeta.CompositionStep.Input'></a>

### CompositionStep\.Input Property

The observation ID that activates the input\.

```csharp
public string Input { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.CompositionStep.Kind'></a>

### CompositionStep\.Kind Property

The coherence type, such as PeCo or EmCo\.

```csharp
public string Kind { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.CompositionStep.Priority'></a>

### CompositionStep\.Priority Property

The goal priority computed by EmCo, otherwise null\.

```csharp
public System.Nullable<double> Priority { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.CompositionStep.Result'></a>

### CompositionStep\.Result Property

A short description of the result\.

```csharp
public string Result { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.CompositionStep.Target'></a>

### CompositionStep\.Target Property

The claim, goal or action that the input affects\.

```csharp
public string Target { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
