---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PlanExpectation Class

A predicted measurement at the end of a plan's observation window\.

```csharp
public sealed class PlanExpectation
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PlanExpectation

## Constructors

<a name='CoAgentLib.PlanExpectation.PlanExpectation(string,System.TimeSpan,System.TimeSpan,double,double)'></a>

### PlanExpectation\(string, TimeSpan, TimeSpan, double, double\) Constructor

Creates an expectation for a started plan\.

```csharp
public PlanExpectation(string planId, System.TimeSpan startedAt, System.TimeSpan window, double target, double tolerance);
```

**Parameters**

<a name='CoAgentLib.PlanExpectation.PlanExpectation(string,System.TimeSpan,System.TimeSpan,double,double).planId'></a>

`planId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The ID of the plan\.

<a name='CoAgentLib.PlanExpectation.PlanExpectation(string,System.TimeSpan,System.TimeSpan,double,double).startedAt'></a>

`startedAt` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The time at which the plan started\.

<a name='CoAgentLib.PlanExpectation.PlanExpectation(string,System.TimeSpan,System.TimeSpan,double,double).window'></a>

`window` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The positive length of the observation window\.

<a name='CoAgentLib.PlanExpectation.PlanExpectation(string,System.TimeSpan,System.TimeSpan,double,double).target'></a>

`target` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The expected measurement\.

<a name='CoAgentLib.PlanExpectation.PlanExpectation(string,System.TimeSpan,System.TimeSpan,double,double).tolerance'></a>

`tolerance` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The largest accepted deviation from the target\.

## Properties

<a name='CoAgentLib.PlanExpectation.Deadline'></a>

### PlanExpectation\.Deadline Property

The end of the observation window\.

```csharp
public System.TimeSpan Deadline { get; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.PlanExpectation.PlanId'></a>

### PlanExpectation\.PlanId Property

The ID of the plan\.

```csharp
public string PlanId { get; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.PlanExpectation.StartedAt'></a>

### PlanExpectation\.StartedAt Property

The time at which the plan started\.

```csharp
public System.TimeSpan StartedAt { get; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.PlanExpectation.Target'></a>

### PlanExpectation\.Target Property

The expected measurement\.

```csharp
public double Target { get; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.PlanExpectation.Tolerance'></a>

### PlanExpectation\.Tolerance Property

The largest accepted deviation from the target\.

```csharp
public double Tolerance { get; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

## Methods

<a name='CoAgentLib.PlanExpectation.Assess_T_(System.TimeSpan,System.Collections.Generic.IEnumerable_T_,System.Func_T,double_)'></a>

### PlanExpectation\.Assess&lt;T\>\(TimeSpan, IEnumerable&lt;T\>, Func&lt;T,double\>\) Method

Returns null before the deadline\. Scores the last finite reading in \(start, deadline\]\.

```csharp
public CoAgentLib.PlanOutcomeAssessment? Assess<T>(System.TimeSpan now, System.Collections.Generic.IEnumerable<T> readings, System.Func<T,double> measure)
    where T : CoAgentLib.Percept;
```

**Type parameters**

<a name='CoAgentLib.PlanExpectation.Assess_T_(System.TimeSpan,System.Collections.Generic.IEnumerable_T_,System.Func_T,double_).T'></a>

`T`

**Parameters**

<a name='CoAgentLib.PlanExpectation.Assess_T_(System.TimeSpan,System.Collections.Generic.IEnumerable_T_,System.Func_T,double_).now'></a>

`now` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.PlanExpectation.Assess_T_(System.TimeSpan,System.Collections.Generic.IEnumerable_T_,System.Func_T,double_).readings'></a>

`readings` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[T](CoAgentLib.PlanExpectation.md#CoAgentLib.PlanExpectation.Assess_T_(System.TimeSpan,System.Collections.Generic.IEnumerable_T_,System.Func_T,double_).T 'CoAgentLib\.PlanExpectation\.Assess&lt;T\>\(System\.TimeSpan, System\.Collections\.Generic\.IEnumerable&lt;T\>, System\.Func&lt;T,double\>\)\.T')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.PlanExpectation.Assess_T_(System.TimeSpan,System.Collections.Generic.IEnumerable_T_,System.Func_T,double_).measure'></a>

`measure` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[T](CoAgentLib.PlanExpectation.md#CoAgentLib.PlanExpectation.Assess_T_(System.TimeSpan,System.Collections.Generic.IEnumerable_T_,System.Func_T,double_).T 'CoAgentLib\.PlanExpectation\.Assess&lt;T\>\(System\.TimeSpan, System\.Collections\.Generic\.IEnumerable&lt;T\>, System\.Func&lt;T,double\>\)\.T')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

**Returns**

[PlanOutcomeAssessment](CoAgentLib.PlanOutcomeAssessment.md 'CoAgentLib\.PlanOutcomeAssessment')
