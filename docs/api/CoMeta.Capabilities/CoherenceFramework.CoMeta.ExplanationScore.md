---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# ExplanationScore Class

The score of an ExCo hypothesis\.

```csharp
public sealed record ExplanationScore : System.IEquatable<CoherenceFramework.CoMeta.ExplanationScore>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExplanationScore

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[ExplanationScore](CoherenceFramework.CoMeta.ExplanationScore.md 'CoherenceFramework\.CoMeta\.ExplanationScore')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.ExplanationScore.ExplanationScore(string,double,string)'></a>

### ExplanationScore\(string, double, string\) Constructor

The score of an ExCo hypothesis\.

```csharp
public ExplanationScore(string Id, double Activation, string? GoalId);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.ExplanationScore.ExplanationScore(string,double,string).Id'></a>

`Id` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The hypothesis ID\.

<a name='CoherenceFramework.CoMeta.ExplanationScore.ExplanationScore(string,double,string).Activation'></a>

`Activation` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The computed activation\.

<a name='CoherenceFramework.CoMeta.ExplanationScore.ExplanationScore(string,double,string).GoalId'></a>

`GoalId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The bound DeCo goal ID, if any\.

## Properties

<a name='CoherenceFramework.CoMeta.ExplanationScore.Activation'></a>

### ExplanationScore\.Activation Property

The computed activation\.

```csharp
public double Activation { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoherenceFramework.CoMeta.ExplanationScore.GoalId'></a>

### ExplanationScore\.GoalId Property

The bound DeCo goal ID, if any\.

```csharp
public string? GoalId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ExplanationScore.Id'></a>

### ExplanationScore\.Id Property

The hypothesis ID\.

```csharp
public string Id { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
