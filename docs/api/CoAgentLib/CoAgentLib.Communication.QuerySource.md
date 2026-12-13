---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# QuerySource Class

A peer authorized to answer one binary question at a positive per\-query cost\.

```csharp
public sealed record QuerySource : System.IEquatable<CoAgentLib.Communication.QuerySource>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → QuerySource

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[QuerySource](CoAgentLib.Communication.QuerySource.md 'CoAgentLib\.Communication\.QuerySource')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.Communication.QuerySource.QuerySource(string,CoAgentLib.Proposition,int)'></a>

### QuerySource\(string, Proposition, int\) Constructor

A peer authorized to answer one binary question at a positive per\-query cost\.

```csharp
public QuerySource(string Peer, CoAgentLib.Proposition Claim, int Cost);
```

**Parameters**

<a name='CoAgentLib.Communication.QuerySource.QuerySource(string,CoAgentLib.Proposition,int).Peer'></a>

`Peer` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The address of the peer\.

<a name='CoAgentLib.Communication.QuerySource.QuerySource(string,CoAgentLib.Proposition,int).Claim'></a>

`Claim` [Proposition](../Agent/CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

The proposition the peer can answer\.

<a name='CoAgentLib.Communication.QuerySource.QuerySource(string,CoAgentLib.Proposition,int).Cost'></a>

`Cost` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The positive cost of one query\.

## Properties

<a name='CoAgentLib.Communication.QuerySource.Claim'></a>

### QuerySource\.Claim Property

The proposition the peer can answer\.

```csharp
public CoAgentLib.Proposition Claim { get; init; }
```

**Property Value**

[Proposition](../Agent/CoAgentLib.Proposition.md 'CoAgentLib\.Proposition')

<a name='CoAgentLib.Communication.QuerySource.Cost'></a>

### QuerySource\.Cost Property

The positive cost of one query\.

```csharp
public int Cost { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.Communication.QuerySource.Peer'></a>

### QuerySource\.Peer Property

The address of the peer\.

```csharp
public string Peer { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
