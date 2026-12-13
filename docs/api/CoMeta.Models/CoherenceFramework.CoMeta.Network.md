---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# Network Class

The default implementation of the Network class

```csharp
public class Network : NMF.Models.ModelElement, CoherenceFramework.CoMeta.INetwork, NMF.Models.IModelElement, System.ComponentModel.INotifyPropertyChanged, System.ComponentModel.INotifyPropertyChanging
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [NMF\.Models\.ModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.modelelement 'NMF\.Models\.ModelElement') → Network

Implements [INetwork](CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork'), [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement'), [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged'), [System\.ComponentModel\.INotifyPropertyChanging](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanging 'System\.ComponentModel\.INotifyPropertyChanging')

## Constructors

<a name='CoherenceFramework.CoMeta.Network.Network()'></a>

### Network\(\) Constructor

Creates a new instance

```csharp
public Network();
```

## Properties

<a name='CoherenceFramework.CoMeta.Network.AcceptanceThreshold'></a>

### Network\.AcceptanceThreshold Property

The acceptanceThreshold property

```csharp
public double AcceptanceThreshold { get; set; }
```

Implements [AcceptanceThreshold](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.AcceptanceThreshold 'CoherenceFramework\.CoMeta\.INetwork\.AcceptanceThreshold')

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoherenceFramework.CoMeta.Network.Children'></a>

### Network\.Children Property

Gets the child model elements of this model element

```csharp
public override NMF.Expressions.IEnumerableExpression<NMF.Models.IModelElement> Children { get; }
```

Implements [Children](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.children 'NMF\.Models\.IModelElement\.Children')

**Property Value**

[NMF\.Expressions\.IEnumerableExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.ienumerableexpression-1 'NMF\.Expressions\.IEnumerableExpression\`1')[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.ienumerableexpression-1 'NMF\.Expressions\.IEnumerableExpression\`1')

<a name='CoherenceFramework.CoMeta.Network.ClassInstance'></a>

### Network\.ClassInstance Property

Gets the Class model for this type

```csharp
public static NMF.Models.Meta.IClass ClassInstance { get; }
```

**Property Value**

[NMF\.Models\.Meta\.IClass](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.meta.iclass 'NMF\.Models\.Meta\.IClass')

<a name='CoherenceFramework.CoMeta.Network.Decay'></a>

### Network\.Decay Property

The decay property

```csharp
public System.Nullable<double> Decay { get; set; }
```

Implements [Decay](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.Decay 'CoherenceFramework\.CoMeta\.INetwork\.Decay')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Network.DisplayName'></a>

### Network\.DisplayName Property

The displayName property

```csharp
public string DisplayName { get; set; }
```

Implements [DisplayName](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.DisplayName 'CoherenceFramework\.CoMeta\.INetwork\.DisplayName')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Network.Id'></a>

### Network\.Id Property

The id property

```csharp
public string Id { get; set; }
```

Implements [Id](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.Id 'CoherenceFramework\.CoMeta\.INetwork\.Id')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Network.IsIdentified'></a>

### Network\.IsIdentified Property

Gets a value indicating whether the current model element can be identified by an attribute value

```csharp
public override bool IsIdentified { get; }
```

Implements [IsIdentified](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.isidentified 'NMF\.Models\.IModelElement\.IsIdentified')

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.Network.Kind'></a>

### Network\.Kind Property

The kind property

```csharp
public CoherenceFramework.CoMeta.NetworkKind Kind { get; set; }
```

Implements [Kind](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.Kind 'CoherenceFramework\.CoMeta\.INetwork\.Kind')

**Property Value**

[NetworkKind](CoherenceFramework.CoMeta.NetworkKind.md 'CoherenceFramework\.CoMeta\.NetworkKind')

<a name='CoherenceFramework.CoMeta.Network.Links'></a>

### Network\.Links Property

The links property

```csharp
public NMF.Collections.Generic.IOrderedSetExpression<CoherenceFramework.CoMeta.ILink> Links { get; }
```

Implements [Links](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.Links 'CoherenceFramework\.CoMeta\.INetwork\.Links')

**Property Value**

[NMF\.Collections\.Generic\.IOrderedSetExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')[ILink](CoherenceFramework.CoMeta.ILink.md 'CoherenceFramework\.CoMeta\.ILink')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')

<a name='CoherenceFramework.CoMeta.Network.MaximumPositionDifference'></a>

### Network\.MaximumPositionDifference Property

The maximumPositionDifference property

```csharp
public System.Nullable<double> MaximumPositionDifference { get; set; }
```

Implements [MaximumPositionDifference](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.MaximumPositionDifference 'CoherenceFramework\.CoMeta\.INetwork\.MaximumPositionDifference')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Network.MaximumVelocityDifference'></a>

### Network\.MaximumVelocityDifference Property

The maximumVelocityDifference property

```csharp
public System.Nullable<double> MaximumVelocityDifference { get; set; }
```

Implements [MaximumVelocityDifference](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.MaximumVelocityDifference 'CoherenceFramework\.CoMeta\.INetwork\.MaximumVelocityDifference')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Network.MaxIterations'></a>

### Network\.MaxIterations Property

The maxIterations property

```csharp
public System.Nullable<int> MaxIterations { get; set; }
```

Implements [MaxIterations](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.MaxIterations 'CoherenceFramework\.CoMeta\.INetwork\.MaxIterations')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Network.Name'></a>

### Network\.Name Property

The name property

```csharp
public string Name { get; set; }
```

Implements [Name](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.Name 'CoherenceFramework\.CoMeta\.INetwork\.Name')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Network.Purpose'></a>

### Network\.Purpose Property

The purpose property

```csharp
public string Purpose { get; set; }
```

Implements [Purpose](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.Purpose 'CoherenceFramework\.CoMeta\.INetwork\.Purpose')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Network.ReferencedElements'></a>

### Network\.ReferencedElements Property

Gets the referenced model elements of this model element

```csharp
public override NMF.Expressions.IEnumerableExpression<NMF.Models.IModelElement> ReferencedElements { get; }
```

Implements [ReferencedElements](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.referencedelements 'NMF\.Models\.IModelElement\.ReferencedElements')

**Property Value**

[NMF\.Expressions\.IEnumerableExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.ienumerableexpression-1 'NMF\.Expressions\.IEnumerableExpression\`1')[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.ienumerableexpression-1 'NMF\.Expressions\.IEnumerableExpression\`1')

<a name='CoherenceFramework.CoMeta.Network.StopValue'></a>

### Network\.StopValue Property

The stopValue property

```csharp
public System.Nullable<double> StopValue { get; set; }
```

Implements [StopValue](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.StopValue 'CoherenceFramework\.CoMeta\.INetwork\.StopValue')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Network.SupportGroups'></a>

### Network\.SupportGroups Property

The supportGroups property

```csharp
public NMF.Collections.Generic.IOrderedSetExpression<CoherenceFramework.CoMeta.ISupportGroup> SupportGroups { get; }
```

Implements [SupportGroups](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.SupportGroups 'CoherenceFramework\.CoMeta\.INetwork\.SupportGroups')

**Property Value**

[NMF\.Collections\.Generic\.IOrderedSetExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')[ISupportGroup](CoherenceFramework.CoMeta.ISupportGroup.md 'CoherenceFramework\.CoMeta\.ISupportGroup')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')

<a name='CoherenceFramework.CoMeta.Network.Units'></a>

### Network\.Units Property

The units property

```csharp
public NMF.Collections.Generic.IOrderedSetExpression<CoherenceFramework.CoMeta.IUnit> Units { get; }
```

Implements [Units](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.Units 'CoherenceFramework\.CoMeta\.INetwork\.Units')

**Property Value**

[NMF\.Collections\.Generic\.IOrderedSetExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')

<a name='CoherenceFramework.CoMeta.Network.WinnerMargin'></a>

### Network\.WinnerMargin Property

The winnerMargin property

```csharp
public System.Nullable<double> WinnerMargin { get; set; }
```

Implements [WinnerMargin](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.WinnerMargin 'CoherenceFramework\.CoMeta\.INetwork\.WinnerMargin')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

## Methods

<a name='CoherenceFramework.CoMeta.Network.CreateUriWithFragment(string,bool,NMF.Models.IModelElement)'></a>

### Network\.CreateUriWithFragment\(string, bool, IModelElement\) Method

Creates the uri with the given fragment starting from the current model element

```csharp
protected override System.Uri CreateUriWithFragment(string fragment, bool absolute, NMF.Models.IModelElement baseElement);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).fragment'></a>

`fragment` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Network.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).absolute'></a>

`absolute` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.Network.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).baseElement'></a>

`baseElement` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

**Returns**

[System\.Uri](https://learn.microsoft.com/en-us/dotnet/api/system.uri 'System\.Uri')

<a name='CoherenceFramework.CoMeta.Network.GetAttributeValue(string,int)'></a>

### Network\.GetAttributeValue\(string, int\) Method

Resolves the given attribute name

```csharp
protected override object GetAttributeValue(string attribute, int index);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.GetAttributeValue(string,int).attribute'></a>

`attribute` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested attribute name

<a name='CoherenceFramework.CoMeta.Network.GetAttributeValue(string,int).index'></a>

`index` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The index of this attribute

**Returns**

[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')<br>
The attribute value or null if it could not be found

<a name='CoherenceFramework.CoMeta.Network.GetClass()'></a>

### Network\.GetClass\(\) Method

Gets the Class for this model element

```csharp
public override NMF.Models.Meta.IClass GetClass();
```

Implements [GetClass\(\)](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.getclass 'NMF\.Models\.IModelElement\.GetClass')

**Returns**

[NMF\.Models\.Meta\.IClass](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.meta.iclass 'NMF\.Models\.Meta\.IClass')

<a name='CoherenceFramework.CoMeta.Network.GetCollectionForFeature(string)'></a>

### Network\.GetCollectionForFeature\(string\) Method

Gets the Model element collection for the given feature

```csharp
protected override System.Collections.IList GetCollectionForFeature(string feature);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.GetCollectionForFeature(string).feature'></a>

`feature` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested feature

**Returns**

[System\.Collections\.IList](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ilist 'System\.Collections\.IList')<br>
A non\-generic list of elements

<a name='CoherenceFramework.CoMeta.Network.GetCompositionName(object)'></a>

### Network\.GetCompositionName\(object\) Method

Gets the property name for the given container

```csharp
protected override string GetCompositionName(object container);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.GetCompositionName(object).container'></a>

`container` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The container object

**Returns**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')<br>
The name of the respective container reference

<a name='CoherenceFramework.CoMeta.Network.GetExpressionForAttribute(string)'></a>

### Network\.GetExpressionForAttribute\(string\) Method

Gets the property expression for the given attribute

```csharp
protected override NMF.Expressions.INotifyExpression<object> GetExpressionForAttribute(string attribute);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.GetExpressionForAttribute(string).attribute'></a>

`attribute` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested attribute in upper case

**Returns**

[NMF\.Expressions\.INotifyExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')<br>
An incremental property expression

<a name='CoherenceFramework.CoMeta.Network.GetModelElementForReference(string,int)'></a>

### Network\.GetModelElementForReference\(string, int\) Method

Resolves the given URI to a child model element

```csharp
protected override NMF.Models.IModelElement GetModelElementForReference(string reference, int index);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.GetModelElementForReference(string,int).reference'></a>

`reference` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested reference name

<a name='CoherenceFramework.CoMeta.Network.GetModelElementForReference(string,int).index'></a>

`index` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The index of this reference

**Returns**

[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')<br>
The model element or null if it could not be found

<a name='CoherenceFramework.CoMeta.Network.GetRelativePathForNonIdentifiedChild(NMF.Models.IModelElement)'></a>

### Network\.GetRelativePathForNonIdentifiedChild\(IModelElement\) Method

Gets the relative URI fragment for the given child model element

```csharp
protected override string GetRelativePathForNonIdentifiedChild(NMF.Models.IModelElement element);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.GetRelativePathForNonIdentifiedChild(NMF.Models.IModelElement).element'></a>

`element` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

The element that should be looked for

**Returns**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')<br>
A fragment of the relative URI

<a name='CoherenceFramework.CoMeta.Network.OnAcceptanceThresholdChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnAcceptanceThresholdChanged\(ValueChangedEventArgs\) Method

Raises the AcceptanceThresholdChanged event

```csharp
protected virtual void OnAcceptanceThresholdChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnAcceptanceThresholdChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnAcceptanceThresholdChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnAcceptanceThresholdChanging\(ValueChangedEventArgs\) Method

Raises the AcceptanceThresholdChanging event

```csharp
protected virtual void OnAcceptanceThresholdChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnAcceptanceThresholdChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnDecayChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnDecayChanged\(ValueChangedEventArgs\) Method

Raises the DecayChanged event

```csharp
protected virtual void OnDecayChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnDecayChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnDecayChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnDecayChanging\(ValueChangedEventArgs\) Method

Raises the DecayChanging event

```csharp
protected virtual void OnDecayChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnDecayChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnDisplayNameChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnDisplayNameChanged\(ValueChangedEventArgs\) Method

Raises the DisplayNameChanged event

```csharp
protected virtual void OnDisplayNameChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnDisplayNameChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnDisplayNameChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnDisplayNameChanging\(ValueChangedEventArgs\) Method

Raises the DisplayNameChanging event

```csharp
protected virtual void OnDisplayNameChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnDisplayNameChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnIdChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnIdChanged\(ValueChangedEventArgs\) Method

Raises the IdChanged event

```csharp
protected virtual void OnIdChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnIdChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnIdChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnIdChanging\(ValueChangedEventArgs\) Method

Raises the IdChanging event

```csharp
protected virtual void OnIdChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnIdChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnKeyChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnKeyChanged\(ValueChangedEventArgs\) Method

Notifies clients that the identifier changed

```csharp
protected override void OnKeyChanged(NMF.Expressions.ValueChangedEventArgs e);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnKeyChanged(NMF.Expressions.ValueChangedEventArgs).e'></a>

`e` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

<a name='CoherenceFramework.CoMeta.Network.OnKindChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnKindChanged\(ValueChangedEventArgs\) Method

Raises the KindChanged event

```csharp
protected virtual void OnKindChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnKindChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnKindChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnKindChanging\(ValueChangedEventArgs\) Method

Raises the KindChanging event

```csharp
protected virtual void OnKindChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnKindChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnMaximumPositionDifferenceChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnMaximumPositionDifferenceChanged\(ValueChangedEventArgs\) Method

Raises the MaximumPositionDifferenceChanged event

```csharp
protected virtual void OnMaximumPositionDifferenceChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnMaximumPositionDifferenceChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnMaximumPositionDifferenceChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnMaximumPositionDifferenceChanging\(ValueChangedEventArgs\) Method

Raises the MaximumPositionDifferenceChanging event

```csharp
protected virtual void OnMaximumPositionDifferenceChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnMaximumPositionDifferenceChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnMaximumVelocityDifferenceChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnMaximumVelocityDifferenceChanged\(ValueChangedEventArgs\) Method

Raises the MaximumVelocityDifferenceChanged event

```csharp
protected virtual void OnMaximumVelocityDifferenceChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnMaximumVelocityDifferenceChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnMaximumVelocityDifferenceChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnMaximumVelocityDifferenceChanging\(ValueChangedEventArgs\) Method

Raises the MaximumVelocityDifferenceChanging event

```csharp
protected virtual void OnMaximumVelocityDifferenceChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnMaximumVelocityDifferenceChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnMaxIterationsChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnMaxIterationsChanged\(ValueChangedEventArgs\) Method

Raises the MaxIterationsChanged event

```csharp
protected virtual void OnMaxIterationsChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnMaxIterationsChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnMaxIterationsChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnMaxIterationsChanging\(ValueChangedEventArgs\) Method

Raises the MaxIterationsChanging event

```csharp
protected virtual void OnMaxIterationsChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnMaxIterationsChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnNameChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnNameChanged\(ValueChangedEventArgs\) Method

Raises the NameChanged event

```csharp
protected virtual void OnNameChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnNameChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnNameChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnNameChanging\(ValueChangedEventArgs\) Method

Raises the NameChanging event

```csharp
protected virtual void OnNameChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnNameChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnPurposeChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnPurposeChanged\(ValueChangedEventArgs\) Method

Raises the PurposeChanged event

```csharp
protected virtual void OnPurposeChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnPurposeChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnPurposeChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnPurposeChanging\(ValueChangedEventArgs\) Method

Raises the PurposeChanging event

```csharp
protected virtual void OnPurposeChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnPurposeChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnStopValueChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnStopValueChanged\(ValueChangedEventArgs\) Method

Raises the StopValueChanged event

```csharp
protected virtual void OnStopValueChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnStopValueChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnStopValueChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnStopValueChanging\(ValueChangedEventArgs\) Method

Raises the StopValueChanging event

```csharp
protected virtual void OnStopValueChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnStopValueChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnWinnerMarginChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnWinnerMarginChanged\(ValueChangedEventArgs\) Method

Raises the WinnerMarginChanged event

```csharp
protected virtual void OnWinnerMarginChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnWinnerMarginChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.OnWinnerMarginChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Network\.OnWinnerMarginChanging\(ValueChangedEventArgs\) Method

Raises the WinnerMarginChanging event

```csharp
protected virtual void OnWinnerMarginChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.OnWinnerMarginChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Network.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement)'></a>

### Network\.PropagateNewModel\(Model, Model, IModelElement\) Method

Propagates through the composition hierarchy that an entire subtree has been added to a new model

```csharp
protected override void PropagateNewModel(NMF.Models.Model newModel, NMF.Models.Model oldModel, NMF.Models.IModelElement subtreeRoot);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).newModel'></a>

`newModel` [NMF\.Models\.Model](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.model 'NMF\.Models\.Model')

<a name='CoherenceFramework.CoMeta.Network.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).oldModel'></a>

`oldModel` [NMF\.Models\.Model](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.model 'NMF\.Models\.Model')

<a name='CoherenceFramework.CoMeta.Network.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).subtreeRoot'></a>

`subtreeRoot` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

<a name='CoherenceFramework.CoMeta.Network.SetFeature(string,object)'></a>

### Network\.SetFeature\(string, object\) Method

Sets a value to the given feature

```csharp
protected override void SetFeature(string feature, object value);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.SetFeature(string,object).feature'></a>

`feature` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested feature

<a name='CoherenceFramework.CoMeta.Network.SetFeature(string,object).value'></a>

`value` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The value that should be set to that feature

<a name='CoherenceFramework.CoMeta.Network.ToIdentifierString()'></a>

### Network\.ToIdentifierString\(\) Method

Gets the identifier string for this model element

```csharp
public override string ToIdentifierString();
```

Implements [ToIdentifierString\(\)](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.toidentifierstring 'NMF\.Models\.IModelElement\.ToIdentifierString')

**Returns**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')<br>
The identifier string

## Events

<a name='CoherenceFramework.CoMeta.Network.AcceptanceThresholdChanged'></a>

### Network\.AcceptanceThresholdChanged Event

Gets fired when the AcceptanceThreshold property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> AcceptanceThresholdChanged;
```

Implements [AcceptanceThresholdChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.AcceptanceThresholdChanged 'CoherenceFramework\.CoMeta\.INetwork\.AcceptanceThresholdChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.AcceptanceThresholdChanging'></a>

### Network\.AcceptanceThresholdChanging Event

Gets fired before the AcceptanceThreshold property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> AcceptanceThresholdChanging;
```

Implements [AcceptanceThresholdChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.AcceptanceThresholdChanging 'CoherenceFramework\.CoMeta\.INetwork\.AcceptanceThresholdChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.DecayChanged'></a>

### Network\.DecayChanged Event

Gets fired when the Decay property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> DecayChanged;
```

Implements [DecayChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.DecayChanged 'CoherenceFramework\.CoMeta\.INetwork\.DecayChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.DecayChanging'></a>

### Network\.DecayChanging Event

Gets fired before the Decay property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> DecayChanging;
```

Implements [DecayChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.DecayChanging 'CoherenceFramework\.CoMeta\.INetwork\.DecayChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.DisplayNameChanged'></a>

### Network\.DisplayNameChanged Event

Gets fired when the DisplayName property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> DisplayNameChanged;
```

Implements [DisplayNameChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.DisplayNameChanged 'CoherenceFramework\.CoMeta\.INetwork\.DisplayNameChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.DisplayNameChanging'></a>

### Network\.DisplayNameChanging Event

Gets fired before the DisplayName property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> DisplayNameChanging;
```

Implements [DisplayNameChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.DisplayNameChanging 'CoherenceFramework\.CoMeta\.INetwork\.DisplayNameChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.IdChanged'></a>

### Network\.IdChanged Event

Gets fired when the Id property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> IdChanged;
```

Implements [IdChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.IdChanged 'CoherenceFramework\.CoMeta\.INetwork\.IdChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.IdChanging'></a>

### Network\.IdChanging Event

Gets fired before the Id property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> IdChanging;
```

Implements [IdChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.IdChanging 'CoherenceFramework\.CoMeta\.INetwork\.IdChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.KindChanged'></a>

### Network\.KindChanged Event

Gets fired when the Kind property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> KindChanged;
```

Implements [KindChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.KindChanged 'CoherenceFramework\.CoMeta\.INetwork\.KindChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.KindChanging'></a>

### Network\.KindChanging Event

Gets fired before the Kind property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> KindChanging;
```

Implements [KindChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.KindChanging 'CoherenceFramework\.CoMeta\.INetwork\.KindChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.MaximumPositionDifferenceChanged'></a>

### Network\.MaximumPositionDifferenceChanged Event

Gets fired when the MaximumPositionDifference property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> MaximumPositionDifferenceChanged;
```

Implements [MaximumPositionDifferenceChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.MaximumPositionDifferenceChanged 'CoherenceFramework\.CoMeta\.INetwork\.MaximumPositionDifferenceChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.MaximumPositionDifferenceChanging'></a>

### Network\.MaximumPositionDifferenceChanging Event

Gets fired before the MaximumPositionDifference property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> MaximumPositionDifferenceChanging;
```

Implements [MaximumPositionDifferenceChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.MaximumPositionDifferenceChanging 'CoherenceFramework\.CoMeta\.INetwork\.MaximumPositionDifferenceChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.MaximumVelocityDifferenceChanged'></a>

### Network\.MaximumVelocityDifferenceChanged Event

Gets fired when the MaximumVelocityDifference property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> MaximumVelocityDifferenceChanged;
```

Implements [MaximumVelocityDifferenceChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.MaximumVelocityDifferenceChanged 'CoherenceFramework\.CoMeta\.INetwork\.MaximumVelocityDifferenceChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.MaximumVelocityDifferenceChanging'></a>

### Network\.MaximumVelocityDifferenceChanging Event

Gets fired before the MaximumVelocityDifference property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> MaximumVelocityDifferenceChanging;
```

Implements [MaximumVelocityDifferenceChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.MaximumVelocityDifferenceChanging 'CoherenceFramework\.CoMeta\.INetwork\.MaximumVelocityDifferenceChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.MaxIterationsChanged'></a>

### Network\.MaxIterationsChanged Event

Gets fired when the MaxIterations property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> MaxIterationsChanged;
```

Implements [MaxIterationsChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.MaxIterationsChanged 'CoherenceFramework\.CoMeta\.INetwork\.MaxIterationsChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.MaxIterationsChanging'></a>

### Network\.MaxIterationsChanging Event

Gets fired before the MaxIterations property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> MaxIterationsChanging;
```

Implements [MaxIterationsChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.MaxIterationsChanging 'CoherenceFramework\.CoMeta\.INetwork\.MaxIterationsChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.NameChanged'></a>

### Network\.NameChanged Event

Gets fired when the Name property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> NameChanged;
```

Implements [NameChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.NameChanged 'CoherenceFramework\.CoMeta\.INetwork\.NameChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.NameChanging'></a>

### Network\.NameChanging Event

Gets fired before the Name property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> NameChanging;
```

Implements [NameChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.NameChanging 'CoherenceFramework\.CoMeta\.INetwork\.NameChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.PurposeChanged'></a>

### Network\.PurposeChanged Event

Gets fired when the Purpose property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> PurposeChanged;
```

Implements [PurposeChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.PurposeChanged 'CoherenceFramework\.CoMeta\.INetwork\.PurposeChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.PurposeChanging'></a>

### Network\.PurposeChanging Event

Gets fired before the Purpose property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> PurposeChanging;
```

Implements [PurposeChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.PurposeChanging 'CoherenceFramework\.CoMeta\.INetwork\.PurposeChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.StopValueChanged'></a>

### Network\.StopValueChanged Event

Gets fired when the StopValue property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> StopValueChanged;
```

Implements [StopValueChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.StopValueChanged 'CoherenceFramework\.CoMeta\.INetwork\.StopValueChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.StopValueChanging'></a>

### Network\.StopValueChanging Event

Gets fired before the StopValue property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> StopValueChanging;
```

Implements [StopValueChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.StopValueChanging 'CoherenceFramework\.CoMeta\.INetwork\.StopValueChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.WinnerMarginChanged'></a>

### Network\.WinnerMarginChanged Event

Gets fired when the WinnerMargin property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> WinnerMarginChanged;
```

Implements [WinnerMarginChanged](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.WinnerMarginChanged 'CoherenceFramework\.CoMeta\.INetwork\.WinnerMarginChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Network.WinnerMarginChanging'></a>

### Network\.WinnerMarginChanging Event

Gets fired before the WinnerMargin property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> WinnerMarginChanging;
```

Implements [WinnerMarginChanging](CoherenceFramework.CoMeta.INetwork.md#CoherenceFramework.CoMeta.INetwork.WinnerMarginChanging 'CoherenceFramework\.CoMeta\.INetwork\.WinnerMarginChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')
