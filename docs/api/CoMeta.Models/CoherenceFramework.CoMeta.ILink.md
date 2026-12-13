---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# ILink Interface

The public interface for Link

```csharp
public interface ILink : NMF.Models.IModelElement, System.ComponentModel.INotifyPropertyChanged, System.ComponentModel.INotifyPropertyChanging
```

Derived<br>
↳ [Link](CoherenceFramework.CoMeta.Link.md 'CoherenceFramework\.CoMeta\.Link')

Implements [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement'), [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged'), [System\.ComponentModel\.INotifyPropertyChanging](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanging 'System\.ComponentModel\.INotifyPropertyChanging')

## Properties

<a name='CoherenceFramework.CoMeta.ILink.Degree'></a>

### ILink\.Degree Property

The degree property

```csharp
System.Nullable<double> Degree { get; set; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.ILink.Id'></a>

### ILink\.Id Property

The id property

```csharp
string Id { get; set; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ILink.Kind'></a>

### ILink\.Kind Property

The kind property

```csharp
System.Nullable<CoherenceFramework.CoMeta.LinkKind> Kind { get; set; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[LinkKind](CoherenceFramework.CoMeta.LinkKind.md 'CoherenceFramework\.CoMeta\.LinkKind')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.ILink.Predicate'></a>

### ILink\.Predicate Property

The predicate property

```csharp
string Predicate { get; set; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ILink.Source'></a>

### ILink\.Source Property

The source property

```csharp
CoherenceFramework.CoMeta.IUnit Source { get; set; }
```

**Property Value**

[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

<a name='CoherenceFramework.CoMeta.ILink.Target'></a>

### ILink\.Target Property

The target property

```csharp
CoherenceFramework.CoMeta.IUnit Target { get; set; }
```

**Property Value**

[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

<a name='CoherenceFramework.CoMeta.ILink.TargetMoniker'></a>

### ILink\.TargetMoniker Property

The targetMoniker property

```csharp
string TargetMoniker { get; set; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.ILink.Weight'></a>

### ILink\.Weight Property

The weight property

```csharp
System.Nullable<double> Weight { get; set; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

## Events

<a name='CoherenceFramework.CoMeta.ILink.DegreeChanged'></a>

### ILink\.DegreeChanged Event

Gets fired when the Degree property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> DegreeChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.DegreeChanging'></a>

### ILink\.DegreeChanging Event

Gets fired before the Degree property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> DegreeChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.IdChanged'></a>

### ILink\.IdChanged Event

Gets fired when the Id property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> IdChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.IdChanging'></a>

### ILink\.IdChanging Event

Gets fired before the Id property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> IdChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.KindChanged'></a>

### ILink\.KindChanged Event

Gets fired when the Kind property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> KindChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.KindChanging'></a>

### ILink\.KindChanging Event

Gets fired before the Kind property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> KindChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.PredicateChanged'></a>

### ILink\.PredicateChanged Event

Gets fired when the Predicate property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> PredicateChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.PredicateChanging'></a>

### ILink\.PredicateChanging Event

Gets fired before the Predicate property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> PredicateChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.SourceChanged'></a>

### ILink\.SourceChanged Event

Gets fired when the Source property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> SourceChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.SourceChanging'></a>

### ILink\.SourceChanging Event

Gets fired before the Source property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> SourceChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.TargetChanged'></a>

### ILink\.TargetChanged Event

Gets fired when the Target property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> TargetChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.TargetChanging'></a>

### ILink\.TargetChanging Event

Gets fired before the Target property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> TargetChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.TargetMonikerChanged'></a>

### ILink\.TargetMonikerChanged Event

Gets fired when the TargetMoniker property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> TargetMonikerChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.TargetMonikerChanging'></a>

### ILink\.TargetMonikerChanging Event

Gets fired before the TargetMoniker property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> TargetMonikerChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.WeightChanged'></a>

### ILink\.WeightChanged Event

Gets fired when the Weight property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> WeightChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.ILink.WeightChanging'></a>

### ILink\.WeightChanging Event

Gets fired before the Weight property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> WeightChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')
