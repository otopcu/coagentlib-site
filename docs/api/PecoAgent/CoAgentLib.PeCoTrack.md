---
Modified: 2026-12-14
---

[API reference](../index.md) / [PecoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PeCoTrack Struct

A contact observation with position and velocity at a common decision time\.

```csharp
public readonly record struct PeCoTrack : System.IEquatable<CoAgentLib.PeCoTrack>
```

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PeCoTrack](CoAgentLib.PeCoTrack.md 'CoAgentLib\.PeCoTrack')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PeCoTrack.PeCoTrack(CoAgentLib.PeCoVector,CoAgentLib.PeCoVector)'></a>

### PeCoTrack\(PeCoVector, PeCoVector\) Constructor

A contact observation with position and velocity at a common decision time\.

```csharp
public PeCoTrack(CoAgentLib.PeCoVector Position, CoAgentLib.PeCoVector Velocity);
```

**Parameters**

<a name='CoAgentLib.PeCoTrack.PeCoTrack(CoAgentLib.PeCoVector,CoAgentLib.PeCoVector).Position'></a>

`Position` [PeCoVector](CoAgentLib.PeCoVector.md 'CoAgentLib\.PeCoVector')

The contact position\.

<a name='CoAgentLib.PeCoTrack.PeCoTrack(CoAgentLib.PeCoVector,CoAgentLib.PeCoVector).Velocity'></a>

`Velocity` [PeCoVector](CoAgentLib.PeCoVector.md 'CoAgentLib\.PeCoVector')

The contact velocity\.

## Properties

<a name='CoAgentLib.PeCoTrack.Position'></a>

### PeCoTrack\.Position Property

The contact position\.

```csharp
public CoAgentLib.PeCoVector Position { get; init; }
```

**Property Value**

[PeCoVector](CoAgentLib.PeCoVector.md 'CoAgentLib\.PeCoVector')

<a name='CoAgentLib.PeCoTrack.Velocity'></a>

### PeCoTrack\.Velocity Property

The contact velocity\.

```csharp
public CoAgentLib.PeCoVector Velocity { get; init; }
```

**Property Value**

[PeCoVector](CoAgentLib.PeCoVector.md 'CoAgentLib\.PeCoVector')
