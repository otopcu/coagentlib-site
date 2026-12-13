---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PersistenceAlarm Class

One large loss or, optionally, two successive elevated losses under the same estimate\.

```csharp
public sealed record PersistenceAlarm : System.IEquatable<CoAgentLib.PersistenceAlarm>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PersistenceAlarm

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PersistenceAlarm](CoAgentLib.PersistenceAlarm.md 'CoAgentLib\.PersistenceAlarm')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PersistenceAlarm.PersistenceAlarm(double,System.Nullable_double_)'></a>

### PersistenceAlarm\(double, Nullable&lt;double\>\) Constructor

Creates an alarm rule\.

```csharp
public PersistenceAlarm(double threshold, System.Nullable<double> repeatedThreshold=null);
```

**Parameters**

<a name='CoAgentLib.PersistenceAlarm.PersistenceAlarm(double,System.Nullable_double_).threshold'></a>

`threshold` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The single\-block threshold, from 0 to 1\.

<a name='CoAgentLib.PersistenceAlarm.PersistenceAlarm(double,System.Nullable_double_).repeatedThreshold'></a>

`repeatedThreshold` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The optional two\-block threshold, from 0 to the single\-block threshold\.

## Properties

<a name='CoAgentLib.PersistenceAlarm.RepeatedThreshold'></a>

### PersistenceAlarm\.RepeatedThreshold Property

The loss that two successive blocks must exceed to raise an alarm, or null if unused\.

```csharp
public System.Nullable<double> RepeatedThreshold { get; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoAgentLib.PersistenceAlarm.Threshold'></a>

### PersistenceAlarm\.Threshold Property

The loss above which a single block raises an alarm\.

```csharp
public double Threshold { get; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

## Methods

<a name='CoAgentLib.PersistenceAlarm.Fires(double,System.Nullable_double_)'></a>

### PersistenceAlarm\.Fires\(double, Nullable&lt;double\>\) Method

Checks whether the latest losses raise an alarm\.

```csharp
public bool Fires(double loss, System.Nullable<double> previousLoss);
```

**Parameters**

<a name='CoAgentLib.PersistenceAlarm.Fires(double,System.Nullable_double_).loss'></a>

`loss` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The loss of the current block\.

<a name='CoAgentLib.PersistenceAlarm.Fires(double,System.Nullable_double_).previousLoss'></a>

`previousLoss` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The loss of the previous block, or null if it does not count\.

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')
