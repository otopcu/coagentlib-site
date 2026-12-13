---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# Percept Class

Represents an interpreted or fused set of sensor readings\.

```csharp
public abstract record Percept : System.IEquatable<CoAgentLib.Percept>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → Percept

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[Percept](CoAgentLib.Percept.md 'CoAgentLib\.Percept')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Remarks
Applications derive an immutable record with fields appropriate to the source\.

## Constructors

<a name='CoAgentLib.Percept.Percept(string,System.TimeSpan)'></a>

### Percept\(string, TimeSpan\) Constructor

Represents an interpreted or fused set of sensor readings\.

```csharp
protected Percept(string Id, System.TimeSpan ObservedAt);
```

**Parameters**

<a name='CoAgentLib.Percept.Percept(string,System.TimeSpan).Id'></a>

`Id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The identifier of this percept, unique within an agent's world model\.

<a name='CoAgentLib.Percept.Percept(string,System.TimeSpan).ObservedAt'></a>

`ObservedAt` [System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')

The time of the percept on the agent's clock\.

## Remarks
Applications derive an immutable record with fields appropriate to the source\.

## Properties

<a name='CoAgentLib.Percept.Id'></a>

### Percept\.Id Property

The identifier of this percept, unique within an agent's world model\.

```csharp
public string Id { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Percept.ObservedAt'></a>

### Percept\.ObservedAt Property

The time of the percept on the agent's clock\.

```csharp
public System.TimeSpan ObservedAt { get; init; }
```

**Property Value**

[System\.TimeSpan](https://learn.microsoft.com/en-us/dotnet/api/system.timespan 'System\.TimeSpan')
