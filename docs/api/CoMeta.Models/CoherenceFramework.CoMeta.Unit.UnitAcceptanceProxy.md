---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta').[Unit](CoherenceFramework.CoMeta.Unit.md 'CoherenceFramework\.CoMeta\.Unit')

# Unit\.UnitAcceptanceProxy Class

Represents a proxy to represent an incremental access to the acceptance property

```csharp
protected sealed class Unit.UnitAcceptanceProxy : NMF.Models.Expressions.ModelPropertyChange<CoherenceFramework.CoMeta.IUnit, System.Nullable<double>>
```

Inheritance [System\.Linq\.Expressions\.Expression](https://learn.microsoft.com/en-us/dotnet/api/system.linq.expressions.expression 'System\.Linq\.Expressions\.Expression') → [NMF\.Expressions\.NotifyExpressionBase](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpressionbase 'NMF\.Expressions\.NotifyExpressionBase') → [NMF\.Expressions\.NotifyExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpression-1 'NMF\.Expressions\.NotifyExpression\`1')[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpression-1 'NMF\.Expressions\.NotifyExpression\`1') → [NMF\.Models\.Expressions\.ModelPropertyChange&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2')[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')[,](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2')[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2') → UnitAcceptanceProxy

## Constructors

<a name='CoherenceFramework.CoMeta.Unit.UnitAcceptanceProxy.UnitAcceptanceProxy(CoherenceFramework.CoMeta.IUnit)'></a>

### UnitAcceptanceProxy\(IUnit\) Constructor

Creates a new observable property access proxy

```csharp
public UnitAcceptanceProxy(CoherenceFramework.CoMeta.IUnit modelElement);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.UnitAcceptanceProxy.UnitAcceptanceProxy(CoherenceFramework.CoMeta.IUnit).modelElement'></a>

`modelElement` [IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

The model instance element for which to create the property access proxy

## Properties

<a name='CoherenceFramework.CoMeta.Unit.UnitAcceptanceProxy.Value'></a>

### Unit\.UnitAcceptanceProxy\.Value Property

Gets or sets the value of this expression

```csharp
public override System.Nullable<double> Value { get; set; }
```

Implements [Value](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyreversablevalue-1.value 'NMF\.Expressions\.INotifyReversableValue\`1\.Value'), [Value](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyvalue-1.value 'NMF\.Expressions\.INotifyValue\`1\.Value')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')
