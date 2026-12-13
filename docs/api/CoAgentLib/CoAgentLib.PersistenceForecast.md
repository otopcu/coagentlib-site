---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PersistenceForecast Class

Forecast issued before the next verified continuation is available\.

```csharp
public sealed record PersistenceForecast : System.IEquatable<CoAgentLib.PersistenceForecast>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PersistenceForecast

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PersistenceForecast](CoAgentLib.PersistenceForecast.md 'CoAgentLib\.PersistenceForecast')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PersistenceForecast.PersistenceForecast(int,int,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_,bool)'></a>

### PersistenceForecast\(int, int, PersistenceEstimate, Nullable&lt;PersistenceEstimate\>, bool\) Constructor

Forecast issued before the next verified continuation is available\.

```csharp
public PersistenceForecast(int Block, int Position, CoAgentLib.PersistenceEstimate Installed, System.Nullable<CoAgentLib.PersistenceEstimate> Candidate, bool RequireConfirmation);
```

**Parameters**

<a name='CoAgentLib.PersistenceForecast.PersistenceForecast(int,int,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_,bool).Block'></a>

`Block` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The block number, starting at 1\.

<a name='CoAgentLib.PersistenceForecast.PersistenceForecast(int,int,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_,bool).Position'></a>

`Position` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The position within the block, starting at 1\.

<a name='CoAgentLib.PersistenceForecast.PersistenceForecast(int,int,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_,bool).Installed'></a>

`Installed` [PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')

The installed estimate\.

<a name='CoAgentLib.PersistenceForecast.PersistenceForecast(int,int,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_,bool).Candidate'></a>

`Candidate` [System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

The estimate under review, if any\.

<a name='CoAgentLib.PersistenceForecast.PersistenceForecast(int,int,CoAgentLib.PersistenceEstimate,System.Nullable_CoAgentLib.PersistenceEstimate_,bool).RequireConfirmation'></a>

`RequireConfirmation` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether the host should confirm the continuation before relying on it\.

## Properties

<a name='CoAgentLib.PersistenceForecast.Block'></a>

### PersistenceForecast\.Block Property

The block number, starting at 1\.

```csharp
public int Block { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.PersistenceForecast.Candidate'></a>

### PersistenceForecast\.Candidate Property

The estimate under review, if any\.

```csharp
public System.Nullable<CoAgentLib.PersistenceEstimate> Candidate { get; init; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoAgentLib.PersistenceForecast.Installed'></a>

### PersistenceForecast\.Installed Property

The installed estimate\.

```csharp
public CoAgentLib.PersistenceEstimate Installed { get; init; }
```

**Property Value**

[PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')

<a name='CoAgentLib.PersistenceForecast.Position'></a>

### PersistenceForecast\.Position Property

The position within the block, starting at 1\.

```csharp
public int Position { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.PersistenceForecast.RequireConfirmation'></a>

### PersistenceForecast\.RequireConfirmation Property

Whether the host should confirm the continuation before relying on it\.

```csharp
public bool RequireConfirmation { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')
