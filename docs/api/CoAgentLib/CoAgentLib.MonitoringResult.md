---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# MonitoringResult Class

The scores and update of a completed monitoring block\.

```csharp
public sealed record MonitoringResult : System.IEquatable<CoAgentLib.MonitoringResult>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → MonitoringResult

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[MonitoringResult](CoAgentLib.MonitoringResult.md 'CoAgentLib\.MonitoringResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.MonitoringResult.MonitoringResult(int,double,System.Nullable_double_,CoAgentLib.MonitoringEvent,bool,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_)'></a>

### MonitoringResult\(int, double, Nullable&lt;double\>, MonitoringEvent, bool, PersistenceEstimate, Nullable&lt;PersistenceEstimate\>\) Constructor

The scores and update of a completed monitoring block\.

```csharp
public MonitoringResult(int Block, double Loss, System.Nullable<double> CandidateLoss, CoAgentLib.MonitoringEvent Event, bool Fitted, CoAgentLib.PersistenceEstimate Installed, System.Nullable<CoAgentLib.PersistenceEstimate> Candidate);
```

**Parameters**

<a name='CoAgentLib.MonitoringResult.MonitoringResult(int,double,System.Nullable_double_,CoAgentLib.MonitoringEvent,bool,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_).Block'></a>

`Block` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The block number\.

<a name='CoAgentLib.MonitoringResult.MonitoringResult(int,double,System.Nullable_double_,CoAgentLib.MonitoringEvent,bool,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_).Loss'></a>

`Loss` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The mean squared error of the installed estimate\.

<a name='CoAgentLib.MonitoringResult.MonitoringResult(int,double,System.Nullable_double_,CoAgentLib.MonitoringEvent,bool,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_).CandidateLoss'></a>

`CandidateLoss` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The mean squared error of the reviewed candidate, if any\.

<a name='CoAgentLib.MonitoringResult.MonitoringResult(int,double,System.Nullable_double_,CoAgentLib.MonitoringEvent,bool,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_).Event'></a>

`Event` [MonitoringEvent](CoAgentLib.MonitoringEvent.md 'CoAgentLib\.MonitoringEvent')

The update made after the block\.

<a name='CoAgentLib.MonitoringResult.MonitoringResult(int,double,System.Nullable_double_,CoAgentLib.MonitoringEvent,bool,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_).Fitted'></a>

`Fitted` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether an estimate was fitted from the block\.

<a name='CoAgentLib.MonitoringResult.MonitoringResult(int,double,System.Nullable_double_,CoAgentLib.MonitoringEvent,bool,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_).Installed'></a>

`Installed` [PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')

The estimate installed after the block\.

<a name='CoAgentLib.MonitoringResult.MonitoringResult(int,double,System.Nullable_double_,CoAgentLib.MonitoringEvent,bool,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_).Candidate'></a>

`Candidate` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The candidate under review after the block, if any\.

## Properties

<a name='CoAgentLib.MonitoringResult.Block'></a>

### MonitoringResult\.Block Property

The block number\.

```csharp
public int Block { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.MonitoringResult.Candidate'></a>

### MonitoringResult\.Candidate Property

The candidate under review after the block, if any\.

```csharp
public System.Nullable<CoAgentLib.PersistenceEstimate> Candidate { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoAgentLib.MonitoringResult.CandidateLoss'></a>

### MonitoringResult\.CandidateLoss Property

The mean squared error of the reviewed candidate, if any\.

```csharp
public System.Nullable<double> CandidateLoss { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoAgentLib.MonitoringResult.Event'></a>

### MonitoringResult\.Event Property

The update made after the block\.

```csharp
public CoAgentLib.MonitoringEvent Event { get; init; }
```

**Property Value**

[MonitoringEvent](CoAgentLib.MonitoringEvent.md 'CoAgentLib\.MonitoringEvent')

<a name='CoAgentLib.MonitoringResult.Fitted'></a>

### MonitoringResult\.Fitted Property

Whether an estimate was fitted from the block\.

```csharp
public bool Fitted { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.MonitoringResult.Installed'></a>

### MonitoringResult\.Installed Property

The estimate installed after the block\.

```csharp
public CoAgentLib.PersistenceEstimate Installed { get; init; }
```

**Property Value**

[PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')

<a name='CoAgentLib.MonitoringResult.Loss'></a>

### MonitoringResult\.Loss Property

The mean squared error of the installed estimate\.

```csharp
public double Loss { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
