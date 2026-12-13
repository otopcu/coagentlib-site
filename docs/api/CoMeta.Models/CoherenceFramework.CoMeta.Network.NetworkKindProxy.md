---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta').[Network](CoherenceFramework.CoMeta.Network.md 'CoherenceFramework\.CoMeta\.Network')

# Network\.NetworkKindProxy Class

Represents a proxy to represent an incremental access to the kind property

```csharp
protected sealed class Network.NetworkKindProxy : NMF.Models.Expressions.ModelPropertyChange<CoherenceFramework.CoMeta.INetwork, CoherenceFramework.CoMeta.NetworkKind>
```

Inheritance [System\.Linq\.Expressions\.Expression](https://learn.microsoft.com/en-us/dotnet/api/system.linq.expressions.expression 'System\.Linq\.Expressions\.Expression') → [NMF\.Expressions\.NotifyExpressionBase](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpressionbase 'NMF\.Expressions\.NotifyExpressionBase') → [NMF\.Expressions\.NotifyExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpression-1 'NMF\.Expressions\.NotifyExpression\`1')[NetworkKind](CoherenceFramework.CoMeta.NetworkKind.md 'CoherenceFramework\.CoMeta\.NetworkKind')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.notifyexpression-1 'NMF\.Expressions\.NotifyExpression\`1') → [NMF\.Models\.Expressions\.ModelPropertyChange&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2')[INetwork](CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')[,](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2')[NetworkKind](CoherenceFramework.CoMeta.NetworkKind.md 'CoherenceFramework\.CoMeta\.NetworkKind')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.expressions.modelpropertychange-2 'NMF\.Models\.Expressions\.ModelPropertyChange\`2') → NetworkKindProxy

## Constructors

<a name='CoherenceFramework.CoMeta.Network.NetworkKindProxy.NetworkKindProxy(CoherenceFramework.CoMeta.INetwork)'></a>

### NetworkKindProxy\(INetwork\) Constructor

Creates a new observable property access proxy

```csharp
public NetworkKindProxy(CoherenceFramework.CoMeta.INetwork modelElement);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.NetworkKindProxy.NetworkKindProxy(CoherenceFramework.CoMeta.INetwork).modelElement'></a>

`modelElement` [INetwork](CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

The model instance element for which to create the property access proxy

## Properties

<a name='CoherenceFramework.CoMeta.Network.NetworkKindProxy.Value'></a>

### Network\.NetworkKindProxy\.Value Property

Gets or sets the value of this expression

```csharp
public override CoherenceFramework.CoMeta.NetworkKind Value { get; set; }
```

Implements [Value](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyreversablevalue-1.value 'NMF\.Expressions\.INotifyReversableValue\`1\.Value'), [Value](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyvalue-1.value 'NMF\.Expressions\.INotifyValue\`1\.Value')

**Property Value**

[NetworkKind](CoherenceFramework.CoMeta.NetworkKind.md 'CoherenceFramework\.CoMeta\.NetworkKind')
