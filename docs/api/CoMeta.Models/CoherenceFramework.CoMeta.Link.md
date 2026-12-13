---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# Link Class

The default implementation of the Link class

```csharp
public class Link : NMF.Models.ModelElement, CoherenceFramework.CoMeta.ILink, NMF.Models.IModelElement, System.ComponentModel.INotifyPropertyChanged, System.ComponentModel.INotifyPropertyChanging
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [NMF\.Models\.ModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.modelelement 'NMF\.Models\.ModelElement') → Link

Implements [ILink](CoherenceFramework.CoMeta.ILink.md 'CoherenceFramework\.CoMeta\.ILink'), [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement'), [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged'), [System\.ComponentModel\.INotifyPropertyChanging](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanging 'System\.ComponentModel\.INotifyPropertyChanging')

## Properties

<a name='CoherenceFramework.CoMeta.Link.ClassInstance'></a>

### Link\.ClassInstance Property

Gets the Class model for this type

```csharp
public static NMF.Models.Meta.IClass ClassInstance { get; }
```

**Property Value**

[NMF\.Models\.Meta\.IClass](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.meta.iclass 'NMF\.Models\.Meta\.IClass')

<a name='CoherenceFramework.CoMeta.Link.Degree'></a>

### Link\.Degree Property

The degree property

```csharp
public System.Nullable<double> Degree { get; set; }
```

Implements [Degree](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.Degree 'CoherenceFramework\.CoMeta\.ILink\.Degree')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Link.Id'></a>

### Link\.Id Property

The id property

```csharp
public string Id { get; set; }
```

Implements [Id](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.Id 'CoherenceFramework\.CoMeta\.ILink\.Id')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Link.IsIdentified'></a>

### Link\.IsIdentified Property

Gets a value indicating whether the current model element can be identified by an attribute value

```csharp
public override bool IsIdentified { get; }
```

Implements [IsIdentified](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.isidentified 'NMF\.Models\.IModelElement\.IsIdentified')

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.Link.Kind'></a>

### Link\.Kind Property

The kind property

```csharp
public System.Nullable<CoherenceFramework.CoMeta.LinkKind> Kind { get; set; }
```

Implements [Kind](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.Kind 'CoherenceFramework\.CoMeta\.ILink\.Kind')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[LinkKind](CoherenceFramework.CoMeta.LinkKind.md 'CoherenceFramework\.CoMeta\.LinkKind')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Link.Predicate'></a>

### Link\.Predicate Property

The predicate property

```csharp
public string Predicate { get; set; }
```

Implements [Predicate](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.Predicate 'CoherenceFramework\.CoMeta\.ILink\.Predicate')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Link.ReferencedElements'></a>

### Link\.ReferencedElements Property

Gets the referenced model elements of this model element

```csharp
public override NMF.Expressions.IEnumerableExpression<NMF.Models.IModelElement> ReferencedElements { get; }
```

Implements [ReferencedElements](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.referencedelements 'NMF\.Models\.IModelElement\.ReferencedElements')

**Property Value**

[NMF\.Expressions\.IEnumerableExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.ienumerableexpression-1 'NMF\.Expressions\.IEnumerableExpression\`1')[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.ienumerableexpression-1 'NMF\.Expressions\.IEnumerableExpression\`1')

<a name='CoherenceFramework.CoMeta.Link.Source'></a>

### Link\.Source Property

The source property

```csharp
public CoherenceFramework.CoMeta.IUnit Source { get; set; }
```

Implements [Source](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.Source 'CoherenceFramework\.CoMeta\.ILink\.Source')

**Property Value**

[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

<a name='CoherenceFramework.CoMeta.Link.Target'></a>

### Link\.Target Property

The target property

```csharp
public CoherenceFramework.CoMeta.IUnit Target { get; set; }
```

Implements [Target](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.Target 'CoherenceFramework\.CoMeta\.ILink\.Target')

**Property Value**

[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

<a name='CoherenceFramework.CoMeta.Link.TargetMoniker'></a>

### Link\.TargetMoniker Property

The targetMoniker property

```csharp
public string TargetMoniker { get; set; }
```

Implements [TargetMoniker](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.TargetMoniker 'CoherenceFramework\.CoMeta\.ILink\.TargetMoniker')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Link.Weight'></a>

### Link\.Weight Property

The weight property

```csharp
public System.Nullable<double> Weight { get; set; }
```

Implements [Weight](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.Weight 'CoherenceFramework\.CoMeta\.ILink\.Weight')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

## Methods

<a name='CoherenceFramework.CoMeta.Link.CreateUriWithFragment(string,bool,NMF.Models.IModelElement)'></a>

### Link\.CreateUriWithFragment\(string, bool, IModelElement\) Method

Creates the uri with the given fragment starting from the current model element

```csharp
protected override System.Uri CreateUriWithFragment(string fragment, bool absolute, NMF.Models.IModelElement baseElement);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).fragment'></a>

`fragment` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Link.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).absolute'></a>

`absolute` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.Link.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).baseElement'></a>

`baseElement` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

**Returns**

[System\.Uri](https://learn.microsoft.com/en-us/dotnet/api/system.uri 'System\.Uri')

<a name='CoherenceFramework.CoMeta.Link.GetAttributeValue(string,int)'></a>

### Link\.GetAttributeValue\(string, int\) Method

Resolves the given attribute name

```csharp
protected override object GetAttributeValue(string attribute, int index);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.GetAttributeValue(string,int).attribute'></a>

`attribute` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested attribute name

<a name='CoherenceFramework.CoMeta.Link.GetAttributeValue(string,int).index'></a>

`index` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The index of this attribute

**Returns**

[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')<br>
The attribute value or null if it could not be found

<a name='CoherenceFramework.CoMeta.Link.GetClass()'></a>

### Link\.GetClass\(\) Method

Gets the Class for this model element

```csharp
public override NMF.Models.Meta.IClass GetClass();
```

Implements [GetClass\(\)](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.getclass 'NMF\.Models\.IModelElement\.GetClass')

**Returns**

[NMF\.Models\.Meta\.IClass](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.meta.iclass 'NMF\.Models\.Meta\.IClass')

<a name='CoherenceFramework.CoMeta.Link.GetExpressionForAttribute(string)'></a>

### Link\.GetExpressionForAttribute\(string\) Method

Gets the property expression for the given attribute

```csharp
protected override NMF.Expressions.INotifyExpression<object> GetExpressionForAttribute(string attribute);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.GetExpressionForAttribute(string).attribute'></a>

`attribute` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested attribute in upper case

**Returns**

[NMF\.Expressions\.INotifyExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')<br>
An incremental property expression

<a name='CoherenceFramework.CoMeta.Link.GetExpressionForReference(string)'></a>

### Link\.GetExpressionForReference\(string\) Method

Gets the property expression for the given reference

```csharp
protected override NMF.Expressions.INotifyExpression<NMF.Models.IModelElement> GetExpressionForReference(string reference);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.GetExpressionForReference(string).reference'></a>

`reference` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested reference in upper case

**Returns**

[NMF\.Expressions\.INotifyExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')<br>
An incremental property expression

<a name='CoherenceFramework.CoMeta.Link.GetModelElementForReference(string,int)'></a>

### Link\.GetModelElementForReference\(string, int\) Method

Resolves the given URI to a child model element

```csharp
protected override NMF.Models.IModelElement GetModelElementForReference(string reference, int index);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.GetModelElementForReference(string,int).reference'></a>

`reference` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested reference name

<a name='CoherenceFramework.CoMeta.Link.GetModelElementForReference(string,int).index'></a>

`index` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The index of this reference

**Returns**

[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')<br>
The model element or null if it could not be found

<a name='CoherenceFramework.CoMeta.Link.OnDegreeChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnDegreeChanged\(ValueChangedEventArgs\) Method

Raises the DegreeChanged event

```csharp
protected virtual void OnDegreeChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnDegreeChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnDegreeChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnDegreeChanging\(ValueChangedEventArgs\) Method

Raises the DegreeChanging event

```csharp
protected virtual void OnDegreeChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnDegreeChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnIdChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnIdChanged\(ValueChangedEventArgs\) Method

Raises the IdChanged event

```csharp
protected virtual void OnIdChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnIdChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnIdChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnIdChanging\(ValueChangedEventArgs\) Method

Raises the IdChanging event

```csharp
protected virtual void OnIdChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnIdChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnKeyChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnKeyChanged\(ValueChangedEventArgs\) Method

Notifies clients that the identifier changed

```csharp
protected override void OnKeyChanged(NMF.Expressions.ValueChangedEventArgs e);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnKeyChanged(NMF.Expressions.ValueChangedEventArgs).e'></a>

`e` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

<a name='CoherenceFramework.CoMeta.Link.OnKindChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnKindChanged\(ValueChangedEventArgs\) Method

Raises the KindChanged event

```csharp
protected virtual void OnKindChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnKindChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnKindChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnKindChanging\(ValueChangedEventArgs\) Method

Raises the KindChanging event

```csharp
protected virtual void OnKindChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnKindChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnPredicateChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnPredicateChanged\(ValueChangedEventArgs\) Method

Raises the PredicateChanged event

```csharp
protected virtual void OnPredicateChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnPredicateChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnPredicateChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnPredicateChanging\(ValueChangedEventArgs\) Method

Raises the PredicateChanging event

```csharp
protected virtual void OnPredicateChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnPredicateChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnSourceChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnSourceChanged\(ValueChangedEventArgs\) Method

Raises the SourceChanged event

```csharp
protected virtual void OnSourceChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnSourceChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnSourceChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnSourceChanging\(ValueChangedEventArgs\) Method

Raises the SourceChanging event

```csharp
protected virtual void OnSourceChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnSourceChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnTargetChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnTargetChanged\(ValueChangedEventArgs\) Method

Raises the TargetChanged event

```csharp
protected virtual void OnTargetChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnTargetChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnTargetChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnTargetChanging\(ValueChangedEventArgs\) Method

Raises the TargetChanging event

```csharp
protected virtual void OnTargetChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnTargetChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnTargetMonikerChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnTargetMonikerChanged\(ValueChangedEventArgs\) Method

Raises the TargetMonikerChanged event

```csharp
protected virtual void OnTargetMonikerChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnTargetMonikerChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnTargetMonikerChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnTargetMonikerChanging\(ValueChangedEventArgs\) Method

Raises the TargetMonikerChanging event

```csharp
protected virtual void OnTargetMonikerChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnTargetMonikerChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnWeightChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnWeightChanged\(ValueChangedEventArgs\) Method

Raises the WeightChanged event

```csharp
protected virtual void OnWeightChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnWeightChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.OnWeightChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Link\.OnWeightChanging\(ValueChangedEventArgs\) Method

Raises the WeightChanging event

```csharp
protected virtual void OnWeightChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.OnWeightChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Link.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement)'></a>

### Link\.PropagateNewModel\(Model, Model, IModelElement\) Method

Propagates through the composition hierarchy that an entire subtree has been added to a new model

```csharp
protected override void PropagateNewModel(NMF.Models.Model newModel, NMF.Models.Model oldModel, NMF.Models.IModelElement subtreeRoot);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).newModel'></a>

`newModel` [NMF\.Models\.Model](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.model 'NMF\.Models\.Model')

<a name='CoherenceFramework.CoMeta.Link.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).oldModel'></a>

`oldModel` [NMF\.Models\.Model](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.model 'NMF\.Models\.Model')

<a name='CoherenceFramework.CoMeta.Link.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).subtreeRoot'></a>

`subtreeRoot` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

<a name='CoherenceFramework.CoMeta.Link.SetFeature(string,object)'></a>

### Link\.SetFeature\(string, object\) Method

Sets a value to the given feature

```csharp
protected override void SetFeature(string feature, object value);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Link.SetFeature(string,object).feature'></a>

`feature` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested feature

<a name='CoherenceFramework.CoMeta.Link.SetFeature(string,object).value'></a>

`value` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The value that should be set to that feature

<a name='CoherenceFramework.CoMeta.Link.ToIdentifierString()'></a>

### Link\.ToIdentifierString\(\) Method

Gets the identifier string for this model element

```csharp
public override string ToIdentifierString();
```

Implements [ToIdentifierString\(\)](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.toidentifierstring 'NMF\.Models\.IModelElement\.ToIdentifierString')

**Returns**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')<br>
The identifier string

## Events

<a name='CoherenceFramework.CoMeta.Link.DegreeChanged'></a>

### Link\.DegreeChanged Event

Gets fired when the Degree property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> DegreeChanged;
```

Implements [DegreeChanged](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.DegreeChanged 'CoherenceFramework\.CoMeta\.ILink\.DegreeChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.DegreeChanging'></a>

### Link\.DegreeChanging Event

Gets fired before the Degree property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> DegreeChanging;
```

Implements [DegreeChanging](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.DegreeChanging 'CoherenceFramework\.CoMeta\.ILink\.DegreeChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.IdChanged'></a>

### Link\.IdChanged Event

Gets fired when the Id property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> IdChanged;
```

Implements [IdChanged](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.IdChanged 'CoherenceFramework\.CoMeta\.ILink\.IdChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.IdChanging'></a>

### Link\.IdChanging Event

Gets fired before the Id property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> IdChanging;
```

Implements [IdChanging](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.IdChanging 'CoherenceFramework\.CoMeta\.ILink\.IdChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.KindChanged'></a>

### Link\.KindChanged Event

Gets fired when the Kind property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> KindChanged;
```

Implements [KindChanged](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.KindChanged 'CoherenceFramework\.CoMeta\.ILink\.KindChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.KindChanging'></a>

### Link\.KindChanging Event

Gets fired before the Kind property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> KindChanging;
```

Implements [KindChanging](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.KindChanging 'CoherenceFramework\.CoMeta\.ILink\.KindChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.PredicateChanged'></a>

### Link\.PredicateChanged Event

Gets fired when the Predicate property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> PredicateChanged;
```

Implements [PredicateChanged](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.PredicateChanged 'CoherenceFramework\.CoMeta\.ILink\.PredicateChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.PredicateChanging'></a>

### Link\.PredicateChanging Event

Gets fired before the Predicate property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> PredicateChanging;
```

Implements [PredicateChanging](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.PredicateChanging 'CoherenceFramework\.CoMeta\.ILink\.PredicateChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.SourceChanged'></a>

### Link\.SourceChanged Event

Gets fired when the Source property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> SourceChanged;
```

Implements [SourceChanged](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.SourceChanged 'CoherenceFramework\.CoMeta\.ILink\.SourceChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.SourceChanging'></a>

### Link\.SourceChanging Event

Gets fired before the Source property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> SourceChanging;
```

Implements [SourceChanging](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.SourceChanging 'CoherenceFramework\.CoMeta\.ILink\.SourceChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.TargetChanged'></a>

### Link\.TargetChanged Event

Gets fired when the Target property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> TargetChanged;
```

Implements [TargetChanged](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.TargetChanged 'CoherenceFramework\.CoMeta\.ILink\.TargetChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.TargetChanging'></a>

### Link\.TargetChanging Event

Gets fired before the Target property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> TargetChanging;
```

Implements [TargetChanging](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.TargetChanging 'CoherenceFramework\.CoMeta\.ILink\.TargetChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.TargetMonikerChanged'></a>

### Link\.TargetMonikerChanged Event

Gets fired when the TargetMoniker property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> TargetMonikerChanged;
```

Implements [TargetMonikerChanged](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.TargetMonikerChanged 'CoherenceFramework\.CoMeta\.ILink\.TargetMonikerChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.TargetMonikerChanging'></a>

### Link\.TargetMonikerChanging Event

Gets fired before the TargetMoniker property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> TargetMonikerChanging;
```

Implements [TargetMonikerChanging](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.TargetMonikerChanging 'CoherenceFramework\.CoMeta\.ILink\.TargetMonikerChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.WeightChanged'></a>

### Link\.WeightChanged Event

Gets fired when the Weight property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> WeightChanged;
```

Implements [WeightChanged](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.WeightChanged 'CoherenceFramework\.CoMeta\.ILink\.WeightChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Link.WeightChanging'></a>

### Link\.WeightChanging Event

Gets fired before the Weight property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> WeightChanging;
```

Implements [WeightChanging](CoherenceFramework.CoMeta.ILink.md#CoherenceFramework.CoMeta.ILink.WeightChanging 'CoherenceFramework\.CoMeta\.ILink\.WeightChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')
