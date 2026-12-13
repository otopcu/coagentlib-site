---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ExperienceWindows Class

Match delayed audit replies to the model that actually produced each prediction\.
Close even an unaudited window with an empty reply\. Indices within a window start at zero\.

```csharp
public sealed class ExperienceWindows
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExperienceWindows

## Properties

<a name='CoAgentLib.ExperienceWindows.InProgress'></a>

### ExperienceWindows\.InProgress Property

True if the open window contains predictions\.

```csharp
public bool InProgress { get; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.ExperienceWindows.LastSealed'></a>

### ExperienceWindows\.LastSealed Property

The number of the last sealed window, or 0 if none is sealed\.

```csharp
public int LastSealed { get; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

## Methods

<a name='CoAgentLib.ExperienceWindows.Receive(int,System.Collections.Generic.IReadOnlyDictionary_int,bool_)'></a>

### ExperienceWindows\.Receive\(int, IReadOnlyDictionary&lt;int,bool\>\) Method

Applies the audit reply for the oldest sealed window\.

```csharp
public CoAgentLib.ExperienceMemory Receive(int window, System.Collections.Generic.IReadOnlyDictionary<int,bool> references);
```

**Parameters**

<a name='CoAgentLib.ExperienceWindows.Receive(int,System.Collections.Generic.IReadOnlyDictionary_int,bool_).window'></a>

`window` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The number of the oldest pending window\.

<a name='CoAgentLib.ExperienceWindows.Receive(int,System.Collections.Generic.IReadOnlyDictionary_int,bool_).references'></a>

`references` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

Verified outcomes by prediction index\. May be empty\.

**Returns**

[ExperienceMemory](CoAgentLib.ExperienceMemory.md 'CoAgentLib\.ExperienceMemory')<br>
The experiences of the window with the supplied outcomes\.

<a name='CoAgentLib.ExperienceWindows.Record(bool,System.Collections.Generic.IEnumerable_string_,string,string)'></a>

### ExperienceWindows\.Record\(bool, IEnumerable&lt;string\>, string, string\) Method

Adds a prediction to the open window\. All predictions in a window must use the same model version\.

```csharp
public void Record(bool prediction, System.Collections.Generic.IEnumerable<string> features, string modelVersion, string operation);
```

**Parameters**

<a name='CoAgentLib.ExperienceWindows.Record(bool,System.Collections.Generic.IEnumerable_string_,string,string).prediction'></a>

`prediction` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

The predicted outcome\.

<a name='CoAgentLib.ExperienceWindows.Record(bool,System.Collections.Generic.IEnumerable_string_,string,string).features'></a>

`features` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

The facts present when the prediction was made\.

<a name='CoAgentLib.ExperienceWindows.Record(bool,System.Collections.Generic.IEnumerable_string_,string,string).modelVersion'></a>

`modelVersion` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The version of the model that made the prediction\.

<a name='CoAgentLib.ExperienceWindows.Record(bool,System.Collections.Generic.IEnumerable_string_,string,string).operation'></a>

`operation` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The operation for which the prediction was made\.

<a name='CoAgentLib.ExperienceWindows.Seal()'></a>

### ExperienceWindows\.Seal\(\) Method

Closes the open window and queues it for audit replies\.

```csharp
public int Seal();
```

**Returns**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')<br>
The number of the sealed window\.
