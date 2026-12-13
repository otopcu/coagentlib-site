---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# INetwork Interface

The public interface for Network

```csharp
public interface INetwork : NMF.Models.IModelElement, System.ComponentModel.INotifyPropertyChanged, System.ComponentModel.INotifyPropertyChanging
```

Derived<br>
↳ [Network](CoherenceFramework.CoMeta.Network.md 'CoherenceFramework\.CoMeta\.Network')

Implements [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement'), [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged'), [System\.ComponentModel\.INotifyPropertyChanging](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanging 'System\.ComponentModel\.INotifyPropertyChanging')

## Properties

<a name='CoherenceFramework.CoMeta.INetwork.AcceptanceThreshold'></a>

### INetwork\.AcceptanceThreshold Property

The acceptanceThreshold property

```csharp
double AcceptanceThreshold { get; set; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoherenceFramework.CoMeta.INetwork.Decay'></a>

### INetwork\.Decay Property

The decay property

```csharp
System.Nullable<double> Decay { get; set; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.INetwork.DisplayName'></a>

### INetwork\.DisplayName Property

The displayName property

```csharp
string DisplayName { get; set; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.INetwork.Id'></a>

### INetwork\.Id Property

The id property

```csharp
string Id { get; set; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.INetwork.Kind'></a>

### INetwork\.Kind Property

The kind property

```csharp
CoherenceFramework.CoMeta.NetworkKind Kind { get; set; }
```

**Property Value**

[NetworkKind](CoherenceFramework.CoMeta.NetworkKind.md 'CoherenceFramework\.CoMeta\.NetworkKind')

<a name='CoherenceFramework.CoMeta.INetwork.Links'></a>

### INetwork\.Links Property

The links property

```csharp
NMF.Collections.Generic.IOrderedSetExpression<CoherenceFramework.CoMeta.ILink> Links { get; }
```

**Property Value**

[NMF\.Collections\.Generic\.IOrderedSetExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')[ILink](CoherenceFramework.CoMeta.ILink.md 'CoherenceFramework\.CoMeta\.ILink')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')

<a name='CoherenceFramework.CoMeta.INetwork.MaximumPositionDifference'></a>

### INetwork\.MaximumPositionDifference Property

The maximumPositionDifference property

```csharp
System.Nullable<double> MaximumPositionDifference { get; set; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.INetwork.MaximumVelocityDifference'></a>

### INetwork\.MaximumVelocityDifference Property

The maximumVelocityDifference property

```csharp
System.Nullable<double> MaximumVelocityDifference { get; set; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.INetwork.MaxIterations'></a>

### INetwork\.MaxIterations Property

The maxIterations property

```csharp
System.Nullable<int> MaxIterations { get; set; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.INetwork.Name'></a>

### INetwork\.Name Property

The name property

```csharp
string Name { get; set; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.INetwork.Purpose'></a>

### INetwork\.Purpose Property

The purpose property

```csharp
string Purpose { get; set; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.INetwork.StopValue'></a>

### INetwork\.StopValue Property

The stopValue property

```csharp
System.Nullable<double> StopValue { get; set; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.INetwork.SupportGroups'></a>

### INetwork\.SupportGroups Property

The supportGroups property

```csharp
NMF.Collections.Generic.IOrderedSetExpression<CoherenceFramework.CoMeta.ISupportGroup> SupportGroups { get; }
```

**Property Value**

[NMF\.Collections\.Generic\.IOrderedSetExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')[ISupportGroup](CoherenceFramework.CoMeta.ISupportGroup.md 'CoherenceFramework\.CoMeta\.ISupportGroup')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')

<a name='CoherenceFramework.CoMeta.INetwork.Units'></a>

### INetwork\.Units Property

The units property

```csharp
NMF.Collections.Generic.IOrderedSetExpression<CoherenceFramework.CoMeta.IUnit> Units { get; }
```

**Property Value**

[NMF\.Collections\.Generic\.IOrderedSetExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')

<a name='CoherenceFramework.CoMeta.INetwork.WinnerMargin'></a>

### INetwork\.WinnerMargin Property

The winnerMargin property

```csharp
System.Nullable<double> WinnerMargin { get; set; }
```

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

## Events

<a name='CoherenceFramework.CoMeta.INetwork.AcceptanceThresholdChanged'></a>

### INetwork\.AcceptanceThresholdChanged Event

Gets fired when the AcceptanceThreshold property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> AcceptanceThresholdChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.AcceptanceThresholdChanging'></a>

### INetwork\.AcceptanceThresholdChanging Event

Gets fired before the AcceptanceThreshold property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> AcceptanceThresholdChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.DecayChanged'></a>

### INetwork\.DecayChanged Event

Gets fired when the Decay property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> DecayChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.DecayChanging'></a>

### INetwork\.DecayChanging Event

Gets fired before the Decay property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> DecayChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.DisplayNameChanged'></a>

### INetwork\.DisplayNameChanged Event

Gets fired when the DisplayName property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> DisplayNameChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.DisplayNameChanging'></a>

### INetwork\.DisplayNameChanging Event

Gets fired before the DisplayName property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> DisplayNameChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.IdChanged'></a>

### INetwork\.IdChanged Event

Gets fired when the Id property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> IdChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.IdChanging'></a>

### INetwork\.IdChanging Event

Gets fired before the Id property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> IdChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.KindChanged'></a>

### INetwork\.KindChanged Event

Gets fired when the Kind property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> KindChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.KindChanging'></a>

### INetwork\.KindChanging Event

Gets fired before the Kind property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> KindChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.MaximumPositionDifferenceChanged'></a>

### INetwork\.MaximumPositionDifferenceChanged Event

Gets fired when the MaximumPositionDifference property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> MaximumPositionDifferenceChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.MaximumPositionDifferenceChanging'></a>

### INetwork\.MaximumPositionDifferenceChanging Event

Gets fired before the MaximumPositionDifference property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> MaximumPositionDifferenceChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.MaximumVelocityDifferenceChanged'></a>

### INetwork\.MaximumVelocityDifferenceChanged Event

Gets fired when the MaximumVelocityDifference property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> MaximumVelocityDifferenceChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.MaximumVelocityDifferenceChanging'></a>

### INetwork\.MaximumVelocityDifferenceChanging Event

Gets fired before the MaximumVelocityDifference property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> MaximumVelocityDifferenceChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.MaxIterationsChanged'></a>

### INetwork\.MaxIterationsChanged Event

Gets fired when the MaxIterations property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> MaxIterationsChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.MaxIterationsChanging'></a>

### INetwork\.MaxIterationsChanging Event

Gets fired before the MaxIterations property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> MaxIterationsChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.NameChanged'></a>

### INetwork\.NameChanged Event

Gets fired when the Name property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> NameChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.NameChanging'></a>

### INetwork\.NameChanging Event

Gets fired before the Name property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> NameChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.PurposeChanged'></a>

### INetwork\.PurposeChanged Event

Gets fired when the Purpose property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> PurposeChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.PurposeChanging'></a>

### INetwork\.PurposeChanging Event

Gets fired before the Purpose property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> PurposeChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.StopValueChanged'></a>

### INetwork\.StopValueChanged Event

Gets fired when the StopValue property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> StopValueChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.StopValueChanging'></a>

### INetwork\.StopValueChanging Event

Gets fired before the StopValue property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> StopValueChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.WinnerMarginChanged'></a>

### INetwork\.WinnerMarginChanged Event

Gets fired when the WinnerMargin property changed its value

```csharp
event EventHandler<ValueChangedEventArgs> WinnerMarginChanged;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.INetwork.WinnerMarginChanging'></a>

### INetwork\.WinnerMarginChanging Event

Gets fired before the WinnerMargin property changes its value

```csharp
event EventHandler<ValueChangedEventArgs> WinnerMarginChanging;
```

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')
