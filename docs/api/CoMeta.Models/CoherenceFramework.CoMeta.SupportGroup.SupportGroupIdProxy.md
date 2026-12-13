---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta').[SupportGroup](CoherenceFramework.CoMeta.SupportGroup.md 'CoherenceFramework\.CoMeta\.SupportGroup')

# SupportGroup\.SupportGroupIdProxy Class

Represents a proxy to represent an incremental access to the id property

```csharp
protected sealed class SupportGroup.SupportGroupIdProxy : NMF.Models.Expressions.ModelPropertyChange<CoherenceFramework.CoMeta.ISupportGroup, string>
```

Inheritance [System\.Linq\.Expressions\.Expression](https://learn.microsoft.com/en-us/dotnet/api/system.linq.expressions.expression 'System\.Linq\.Expressions\.Expression') → [NMF\.Expressions\.NotifyExpressionBase](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpressionbase 'NMF\.Expressions\.NotifyExpressionBase') → [NMF\.Expressions\.NotifyExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpression-1 'NMF\.Expressions\.NotifyExpression\`1')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpression-1 'NMF\.Expressions\.NotifyExpression\`1') → [NMF\.Models\.Expressions\.ModelPropertyChange&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2')[ISupportGroup](CoherenceFramework.CoMeta.ISupportGroup.md 'CoherenceFramework\.CoMeta\.ISupportGroup')[,](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2') → SupportGroupIdProxy

## Constructors

<a name='CoherenceFramework.CoMeta.SupportGroup.SupportGroupIdProxy.SupportGroupIdProxy(CoherenceFramework.CoMeta.ISupportGroup)'></a>

### SupportGroupIdProxy\(ISupportGroup\) Constructor

Creates a new observable property access proxy

```csharp
public SupportGroupIdProxy(CoherenceFramework.CoMeta.ISupportGroup modelElement);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.SupportGroupIdProxy.SupportGroupIdProxy(CoherenceFramework.CoMeta.ISupportGroup).modelElement'></a>

`modelElement` [ISupportGroup](CoherenceFramework.CoMeta.ISupportGroup.md 'CoherenceFramework\.CoMeta\.ISupportGroup')

The model instance element for which to create the property access proxy

## Properties

<a name='CoherenceFramework.CoMeta.SupportGroup.SupportGroupIdProxy.Value'></a>

### SupportGroup\.SupportGroupIdProxy\.Value Property

Gets or sets the value of this expression

```csharp
public override string Value { get; set; }
```

Implements [Value](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyreversablevalue-1.value 'NMF\.Expressions\.INotifyReversableValue\`1\.Value'), [Value](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyvalue-1.value 'NMF\.Expressions\.INotifyValue\`1\.Value')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
