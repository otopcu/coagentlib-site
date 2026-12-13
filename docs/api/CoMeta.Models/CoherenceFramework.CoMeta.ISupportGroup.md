---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# ISupportGroup Interface

The public interface for SupportGroup

```csharp
public interface ISupportGroup : NMF.Models.IModelElement, System.ComponentModel.INotifyPropertyChanged, System.ComponentModel.INotifyPropertyChanging
```

Derived<br>
↳ [SupportGroup](CoherenceFramework.CoMeta.SupportGroup.md 'CoherenceFramework\.CoMeta\.SupportGroup')

Implements [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement'), [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged'), [System\.ComponentModel\.INotifyPropertyChanging](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanging 'System\.ComponentModel\.INotifyPropertyChanging')

## Properties

<a name='CoherenceFramework.CoMeta.ISupportGroup.Actions'></a>

### ISupportGroup\.Actions Property

The actions property

```csharp
NMF.Collections.Generic.IOrderedSetExpression<CoherenceFramework.CoMeta.IUnit> Actions { get; }
```

**Property Value**

[NMF\.Collections\.Generic\.IOrderedSetExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')

<a name='CoherenceFramework.CoMeta.ISupportGroup.Goal'></a>

### ISupportGroup\.Goal Property

The goal property

```csharp
CoherenceFramework.CoMeta.IUnit Goal { get; set; }
```

**Property Value**

[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

<a name='CoherenceFramework.CoMeta.ISupportGroup.Id'></a>

### ISupportGroup\.Id Property

The id property

```csharp
string Id { get; set; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Events

<a name='CoherenceFramework.CoMeta.ISupportGroup.GoalChanged'></a>

### ISupportGroup\.GoalChanged Event

Gets fired when the Goal property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> GoalChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ISupportGroup.GoalChanging'></a>

### ISupportGroup\.GoalChanging Event

Gets fired before the Goal property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> GoalChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ISupportGroup.IdChanged'></a>

### ISupportGroup\.IdChanged Event

Gets fired when the Id property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> IdChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ISupportGroup.IdChanging'></a>

### ISupportGroup\.IdChanging Event

Gets fired before the Id property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> IdChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')
