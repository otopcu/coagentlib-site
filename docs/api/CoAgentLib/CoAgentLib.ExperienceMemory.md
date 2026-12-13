---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ExperienceMemory Class

Session\-local experience memory\. Supply independent outcomes once, possibly out of order\.

```csharp
public sealed class ExperienceMemory
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExperienceMemory

## Properties

<a name='CoAgentLib.ExperienceMemory.Reliability'></a>

### ExperienceMemory\.Reliability Property

Correct and wrong counts over all verified experiences\.

```csharp
public CoAgentLib.ReliabilityCounts Reliability { get; }
```

**Property Value**

[ReliabilityCounts](CoAgentLib.ReliabilityCounts.md 'CoAgentLib\.ReliabilityCounts')

## Methods

<a name='CoAgentLib.ExperienceMemory.FindErrorPatterns(int,double,double)'></a>

### ExperienceMemory\.FindErrorPatterns\(int, double, double\) Method

Enumerate supported single facts and pairs whose empirical error exceeds the complement\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.ErrorPattern> FindErrorPatterns(int minimumSupport, double minimumError, double minimumGap);
```

**Parameters**

<a name='CoAgentLib.ExperienceMemory.FindErrorPatterns(int,double,double).minimumSupport'></a>

`minimumSupport` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.ExperienceMemory.FindErrorPatterns(int,double,double).minimumError'></a>

`minimumError` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.ExperienceMemory.FindErrorPatterns(int,double,double).minimumGap'></a>

`minimumGap` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[ErrorPattern](CoAgentLib.ErrorPattern.md 'CoAgentLib\.ErrorPattern')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.ExperienceMemory.Record(string,bool,System.Collections.Generic.IEnumerable_string_,string,string)'></a>

### ExperienceMemory\.Record\(string, bool, IEnumerable&lt;string\>, string, string\) Method

Records a prediction before its outcome is known\.

```csharp
public void Record(string id, bool prediction, System.Collections.Generic.IEnumerable<string> features, string modelVersion, string operation);
```

**Parameters**

<a name='CoAgentLib.ExperienceMemory.Record(string,bool,System.Collections.Generic.IEnumerable_string_,string,string).id'></a>

`id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The unique experience ID\.

<a name='CoAgentLib.ExperienceMemory.Record(string,bool,System.Collections.Generic.IEnumerable_string_,string,string).prediction'></a>

`prediction` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

The predicted outcome\.

<a name='CoAgentLib.ExperienceMemory.Record(string,bool,System.Collections.Generic.IEnumerable_string_,string,string).features'></a>

`features` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The facts present when the prediction was made\.

<a name='CoAgentLib.ExperienceMemory.Record(string,bool,System.Collections.Generic.IEnumerable_string_,string,string).modelVersion'></a>

`modelVersion` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The version of the model that made the prediction\.

<a name='CoAgentLib.ExperienceMemory.Record(string,bool,System.Collections.Generic.IEnumerable_string_,string,string).operation'></a>

`operation` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The operation for which the prediction was made\.

<a name='CoAgentLib.ExperienceMemory.Snapshot()'></a>

### ExperienceMemory\.Snapshot\(\) Method

Returns all experiences ordered by ID\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoAgentLib.BinaryExperience> Snapshot();
```

**Returns**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[BinaryExperience](CoAgentLib.BinaryExperience.md 'CoAgentLib\.BinaryExperience')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.ExperienceMemory.Verify(string,bool)'></a>

### ExperienceMemory\.Verify\(string, bool\) Method

Records the verified outcome of an experience once\.

```csharp
public void Verify(string id, bool reference);
```

**Parameters**

<a name='CoAgentLib.ExperienceMemory.Verify(string,bool).id'></a>

`id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The experience ID\.

<a name='CoAgentLib.ExperienceMemory.Verify(string,bool).reference'></a>

`reference` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

The verified outcome\.
