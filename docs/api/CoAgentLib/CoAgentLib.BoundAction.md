---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# BoundAction Class

A scored model action and its binding to the host's executable plan registry\.

```csharp
public sealed record BoundAction : System.IEquatable<CoAgentLib.BoundAction>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → BoundAction

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[BoundAction](CoAgentLib.BoundAction.md 'CoAgentLib\.BoundAction')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.BoundAction.BoundAction(string,string,double,bool)'></a>

### BoundAction\(string, string, double, bool\) Constructor

A scored model action and its binding to the host's executable plan registry\.

```csharp
public BoundAction(string ActionId, string PlanId, double Activation, bool Accepted);
```

**Parameters**

<a name='CoAgentLib.BoundAction.BoundAction(string,string,double,bool).ActionId'></a>

`ActionId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The DeCo action ID\.

<a name='CoAgentLib.BoundAction.BoundAction(string,string,double,bool).PlanId'></a>

`PlanId` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The key of the registered plan\.

<a name='CoAgentLib.BoundAction.BoundAction(string,string,double,bool).Activation'></a>

`Activation` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The activation computed for the action\.

<a name='CoAgentLib.BoundAction.BoundAction(string,string,double,bool).Accepted'></a>

`Accepted` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether the model accepted the action\.

## Properties

<a name='CoAgentLib.BoundAction.Accepted'></a>

### BoundAction\.Accepted Property

Whether the model accepted the action\.

```csharp
public bool Accepted { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.BoundAction.ActionId'></a>

### BoundAction\.ActionId Property

The DeCo action ID\.

```csharp
public string ActionId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.BoundAction.Activation'></a>

### BoundAction\.Activation Property

The activation computed for the action\.

```csharp
public double Activation { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.BoundAction.PlanId'></a>

### BoundAction\.PlanId Property

The key of the registered plan\.

```csharp
public string PlanId { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
