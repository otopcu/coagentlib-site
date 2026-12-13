---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# SensorReading&lt;TMeasurement\> Class

A measurement received from a sensor\.

```csharp
public sealed record SensorReading<TMeasurement> : System.IEquatable<CoAgentLib.SensorReading<TMeasurement>>
```

**Type parameters**

<a name='CoAgentLib.SensorReading_TMeasurement_.TMeasurement'></a>

`TMeasurement`

The type of the measurement value\.

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → SensorReading&lt;TMeasurement\>

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[CoAgentLib\.SensorReading&lt;](CoAgentLib.SensorReading_TMeasurement_.md 'CoAgentLib\.SensorReading&lt;TMeasurement\>')[TMeasurement](CoAgentLib.SensorReading_TMeasurement_.md#CoAgentLib.SensorReading_TMeasurement_.TMeasurement 'CoAgentLib\.SensorReading&lt;TMeasurement\>\.TMeasurement')[&gt;](CoAgentLib.SensorReading_TMeasurement_.md 'CoAgentLib\.SensorReading&lt;TMeasurement\>')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.SensorReading_TMeasurement_.SensorReading(string,System.TimeSpan,TMeasurement)'></a>

### SensorReading\(string, TimeSpan, TMeasurement\) Constructor

A measurement received from a sensor\.

```csharp
public SensorReading(string SensorId, System.TimeSpan ObservedAt, TMeasurement Value);
```

**Parameters**

<a name='CoAgentLib.SensorReading_TMeasurement_.SensorReading(string,System.TimeSpan,TMeasurement).SensorId'></a>

`SensorId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier of the originating sensor\.

<a name='CoAgentLib.SensorReading_TMeasurement_.SensorReading(string,System.TimeSpan,TMeasurement).ObservedAt'></a>

`ObservedAt` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The time of observation on the agent's clock\.

<a name='CoAgentLib.SensorReading_TMeasurement_.SensorReading(string,System.TimeSpan,TMeasurement).Value'></a>

`Value` [TMeasurement](CoAgentLib.SensorReading_TMeasurement_.md#CoAgentLib.SensorReading_TMeasurement_.TMeasurement 'CoAgentLib\.SensorReading&lt;TMeasurement\>\.TMeasurement')

The measured value\.

## Properties

<a name='CoAgentLib.SensorReading_TMeasurement_.ObservedAt'></a>

### SensorReading&lt;TMeasurement\>\.ObservedAt Property

The time of observation on the agent's clock\.

```csharp
public System.TimeSpan ObservedAt { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

<a name='CoAgentLib.SensorReading_TMeasurement_.SensorId'></a>

### SensorReading&lt;TMeasurement\>\.SensorId Property

The identifier of the originating sensor\.

```csharp
public string SensorId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.SensorReading_TMeasurement_.Value'></a>

### SensorReading&lt;TMeasurement\>\.Value Property

The measured value\.

```csharp
public TMeasurement Value { get; init; }
```

**Property Value**

[TMeasurement](CoAgentLib.SensorReading_TMeasurement_.md#CoAgentLib.SensorReading_TMeasurement_.TMeasurement 'CoAgentLib\.SensorReading&lt;TMeasurement\>\.TMeasurement')
