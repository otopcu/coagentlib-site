---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ISensor&lt;TMeasurement\> Interface

Provides measurements that the agent can interpret or combine into percepts\.

```csharp
public interface ISensor<TMeasurement> : CoAgentLib.ISensor
```

**Type parameters**

<a name='CoAgentLib.ISensor_TMeasurement_.TMeasurement'></a>

`TMeasurement`

The type of measurement supplied by the sensor\.

Implements [ISensor](CoAgentLib.ISensor.md 'CoAgentLib\.ISensor')

## Properties

<a name='CoAgentLib.ISensor_TMeasurement_.Id'></a>

### ISensor&lt;TMeasurement\>\.Id Property

Gets the stable identifier of the sensor within the agent\.

```csharp
string Id { get; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoAgentLib.ISensor_TMeasurement_.Read(System.TimeSpan)'></a>

### ISensor&lt;TMeasurement\>\.Read\(TimeSpan\) Method

Reads the sensor and reports when the measurement was observed\.

```csharp
CoAgentLib.SensorReading<TMeasurement> Read(System.TimeSpan samplingTime);
```

**Parameters**

<a name='CoAgentLib.ISensor_TMeasurement_.Read(System.TimeSpan).samplingTime'></a>

`samplingTime` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The requested sampling time on the agent's clock\.

**Returns**

[CoAgentLib\.SensorReading&lt;](CoAgentLib.SensorReading_TMeasurement_.md 'CoAgentLib\.SensorReading&lt;TMeasurement\>')[TMeasurement](CoAgentLib.ISensor_TMeasurement_.md#CoAgentLib.ISensor_TMeasurement_.TMeasurement 'CoAgentLib\.ISensor&lt;TMeasurement\>\.TMeasurement')[&gt;](CoAgentLib.SensorReading_TMeasurement_.md 'CoAgentLib\.SensorReading&lt;TMeasurement\>')<br>
A measurement with its source and observation time\.
