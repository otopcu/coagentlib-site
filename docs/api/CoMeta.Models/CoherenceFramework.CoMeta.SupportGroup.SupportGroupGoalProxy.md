---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta').[SupportGroup](CoherenceFramework.CoMeta.SupportGroup.md 'CoherenceFramework\.CoMeta\.SupportGroup')

# SupportGroup\.SupportGroupGoalProxy Class

Represents a proxy to represent an incremental access to the goal property

```csharp
protected sealed class SupportGroup.SupportGroupGoalProxy : NMF.Models.Expressions.ModelPropertyChange<CoherenceFramework.CoMeta.ISupportGroup, CoherenceFramework.CoMeta.IUnit>
```

Inheritance [System\.Linq\.Expressions\.Expression](https://learn.microsoft.com/en-us/dotnet/api/system.linq.expressions.expression 'System\.Linq\.Expressions\.Expression') → [NMF\.Expressions\.NotifyExpressionBase](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpressionbase 'NMF\.Expressions\.NotifyExpressionBase') → [NMF\.Expressions\.NotifyExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpression-1 'NMF\.Expressions\.NotifyExpression\`1')[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpression-1 'NMF\.Expressions\.NotifyExpression\`1') → [NMF\.Models\.Expressions\.ModelPropertyChange&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2')[ISupportGroup](CoherenceFramework.CoMeta.ISupportGroup.md 'CoherenceFramework\.CoMeta\.ISupportGroup')[,](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2')[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2') → SupportGroupGoalProxy

## Constructors

<a name='CoherenceFramework.CoMeta.SupportGroup.SupportGroupGoalProxy.SupportGroupGoalProxy(CoherenceFramework.CoMeta.ISupportGroup)'></a>

### SupportGroupGoalProxy\(ISupportGroup\) Constructor

Creates a new observable property access proxy

```csharp
public SupportGroupGoalProxy(CoherenceFramework.CoMeta.ISupportGroup modelElement);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.SupportGroupGoalProxy.SupportGroupGoalProxy(CoherenceFramework.CoMeta.ISupportGroup).modelElement'></a>

`modelElement` [ISupportGroup](CoherenceFramework.CoMeta.ISupportGroup.md 'CoherenceFramework\.CoMeta\.ISupportGroup')

The model instance element for which to create the property access proxy

## Properties

<a name='CoherenceFramework.CoMeta.SupportGroup.SupportGroupGoalProxy.Value'></a>

### SupportGroup\.SupportGroupGoalProxy\.Value Property

Gets or sets the value of this expression

```csharp
public override CoherenceFramework.CoMeta.IUnit Value { get; set; }
```

Implements [Value](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyreversablevalue-1.value 'NMF\.Expressions\.INotifyReversableValue\`1\.Value'), [Value](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyvalue-1.value 'NMF\.Expressions\.INotifyValue\`1\.Value')

**Property Value**

[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')
