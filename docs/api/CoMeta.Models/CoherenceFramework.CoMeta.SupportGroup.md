---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# SupportGroup Class

The default implementation of the SupportGroup class

```csharp
public class SupportGroup : NMF.Models.ModelElement, CoherenceFramework.CoMeta.ISupportGroup, NMF.Models.IModelElement, System.ComponentModel.INotifyPropertyChanged, System.ComponentModel.INotifyPropertyChanging
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [NMF\.Models\.ModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.modelelement 'NMF\.Models\.ModelElement') → SupportGroup

Implements [ISupportGroup](CoherenceFramework.CoMeta.ISupportGroup.md 'CoherenceFramework\.CoMeta\.ISupportGroup'), [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement'), [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged'), [System\.ComponentModel\.INotifyPropertyChanging](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanging 'System\.ComponentModel\.INotifyPropertyChanging')

## Constructors

<a name='CoherenceFramework.CoMeta.SupportGroup.SupportGroup()'></a>

### SupportGroup\(\) Constructor

Creates a new instance

```csharp
public SupportGroup();
```

## Properties

<a name='CoherenceFramework.CoMeta.SupportGroup.Actions'></a>

### SupportGroup\.Actions Property

The actions property

```csharp
public NMF.Collections.Generic.IOrderedSetExpression<CoherenceFramework.CoMeta.IUnit> Actions { get; }
```

Implements [Actions](CoherenceFramework.CoMeta.ISupportGroup.md#CoherenceFramework.CoMeta.ISupportGroup.Actions 'CoherenceFramework\.CoMeta\.ISupportGroup\.Actions')

**Property Value**

[NMF\.Collections\.Generic\.IOrderedSetExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.collections.generic.iorderedsetexpression-1 'NMF\.Collections\.Generic\.IOrderedSetExpression\`1')

<a name='CoherenceFramework.CoMeta.SupportGroup.ClassInstance'></a>

### SupportGroup\.ClassInstance Property

Gets the Class model for this type

```csharp
public static NMF.Models.Meta.IClass ClassInstance { get; }
```

**Property Value**

[NMF\.Models\.Meta\.IClass](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.meta.iclass 'NMF\.Models\.Meta\.IClass')

<a name='CoherenceFramework.CoMeta.SupportGroup.Goal'></a>

### SupportGroup\.Goal Property

The goal property

```csharp
public CoherenceFramework.CoMeta.IUnit Goal { get; set; }
```

Implements [Goal](CoherenceFramework.CoMeta.ISupportGroup.md#CoherenceFramework.CoMeta.ISupportGroup.Goal 'CoherenceFramework\.CoMeta\.ISupportGroup\.Goal')

**Property Value**

[IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit')

<a name='CoherenceFramework.CoMeta.SupportGroup.Id'></a>

### SupportGroup\.Id Property

The id property

```csharp
public string Id { get; set; }
```

Implements [Id](CoherenceFramework.CoMeta.ISupportGroup.md#CoherenceFramework.CoMeta.ISupportGroup.Id 'CoherenceFramework\.CoMeta\.ISupportGroup\.Id')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.SupportGroup.IsIdentified'></a>

### SupportGroup\.IsIdentified Property

Gets a value indicating whether the current model element can be identified by an attribute value

```csharp
public override bool IsIdentified { get; }
```

Implements [IsIdentified](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.isidentified 'NMF\.Models\.IModelElement\.IsIdentified')

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.SupportGroup.ReferencedElements'></a>

### SupportGroup\.ReferencedElements Property

Gets the referenced model elements of this model element

```csharp
public override NMF.Expressions.IEnumerableExpression<NMF.Models.IModelElement> ReferencedElements { get; }
```

Implements [ReferencedElements](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.referencedelements 'NMF\.Models\.IModelElement\.ReferencedElements')

**Property Value**

[NMF\.Expressions\.IEnumerableExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.ienumerableexpression-1 'NMF\.Expressions\.IEnumerableExpression\`1')[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.ienumerableexpression-1 'NMF\.Expressions\.IEnumerableExpression\`1')

## Methods

<a name='CoherenceFramework.CoMeta.SupportGroup.CreateUriWithFragment(string,bool,NMF.Models.IModelElement)'></a>

### SupportGroup\.CreateUriWithFragment\(string, bool, IModelElement\) Method

Creates the uri with the given fragment starting from the current model element

```csharp
protected override System.Uri CreateUriWithFragment(string fragment, bool absolute, NMF.Models.IModelElement baseElement);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).fragment'></a>

`fragment` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.SupportGroup.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).absolute'></a>

`absolute` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.SupportGroup.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).baseElement'></a>

`baseElement` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

**Returns**

[System\.Uri](https://learn.microsoft.com/en-us/dotnet/api/system.uri 'System\.Uri')

<a name='CoherenceFramework.CoMeta.SupportGroup.GetAttributeValue(string,int)'></a>

### SupportGroup\.GetAttributeValue\(string, int\) Method

Resolves the given attribute name

```csharp
protected override object GetAttributeValue(string attribute, int index);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.GetAttributeValue(string,int).attribute'></a>

`attribute` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested attribute name

<a name='CoherenceFramework.CoMeta.SupportGroup.GetAttributeValue(string,int).index'></a>

`index` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The index of this attribute

**Returns**

[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')<br>
The attribute value or null if it could not be found

<a name='CoherenceFramework.CoMeta.SupportGroup.GetClass()'></a>

### SupportGroup\.GetClass\(\) Method

Gets the Class for this model element

```csharp
public override NMF.Models.Meta.IClass GetClass();
```

Implements [GetClass\(\)](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.getclass 'NMF\.Models\.IModelElement\.GetClass')

**Returns**

[NMF\.Models\.Meta\.IClass](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.meta.iclass 'NMF\.Models\.Meta\.IClass')

<a name='CoherenceFramework.CoMeta.SupportGroup.GetCollectionForFeature(string)'></a>

### SupportGroup\.GetCollectionForFeature\(string\) Method

Gets the Model element collection for the given feature

```csharp
protected override System.Collections.IList GetCollectionForFeature(string feature);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.GetCollectionForFeature(string).feature'></a>

`feature` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested feature

**Returns**

[System\.Collections\.IList](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ilist 'System\.Collections\.IList')<br>
A non\-generic list of elements

<a name='CoherenceFramework.CoMeta.SupportGroup.GetExpressionForAttribute(string)'></a>

### SupportGroup\.GetExpressionForAttribute\(string\) Method

Gets the property expression for the given attribute

```csharp
protected override NMF.Expressions.INotifyExpression<object> GetExpressionForAttribute(string attribute);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.GetExpressionForAttribute(string).attribute'></a>

`attribute` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested attribute in upper case

**Returns**

[NMF\.Expressions\.INotifyExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')<br>
An incremental property expression

<a name='CoherenceFramework.CoMeta.SupportGroup.GetExpressionForReference(string)'></a>

### SupportGroup\.GetExpressionForReference\(string\) Method

Gets the property expression for the given reference

```csharp
protected override NMF.Expressions.INotifyExpression<NMF.Models.IModelElement> GetExpressionForReference(string reference);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.GetExpressionForReference(string).reference'></a>

`reference` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested reference in upper case

**Returns**

[NMF\.Expressions\.INotifyExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')<br>
An incremental property expression

<a name='CoherenceFramework.CoMeta.SupportGroup.GetModelElementForReference(string,int)'></a>

### SupportGroup\.GetModelElementForReference\(string, int\) Method

Resolves the given URI to a child model element

```csharp
protected override NMF.Models.IModelElement GetModelElementForReference(string reference, int index);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.GetModelElementForReference(string,int).reference'></a>

`reference` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested reference name

<a name='CoherenceFramework.CoMeta.SupportGroup.GetModelElementForReference(string,int).index'></a>

`index` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The index of this reference

**Returns**

[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')<br>
The model element or null if it could not be found

<a name='CoherenceFramework.CoMeta.SupportGroup.OnGoalChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### SupportGroup\.OnGoalChanged\(ValueChangedEventArgs\) Method

Raises the GoalChanged event

```csharp
protected virtual void OnGoalChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.OnGoalChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.SupportGroup.OnGoalChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### SupportGroup\.OnGoalChanging\(ValueChangedEventArgs\) Method

Raises the GoalChanging event

```csharp
protected virtual void OnGoalChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.OnGoalChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.SupportGroup.OnIdChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### SupportGroup\.OnIdChanged\(ValueChangedEventArgs\) Method

Raises the IdChanged event

```csharp
protected virtual void OnIdChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.OnIdChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.SupportGroup.OnIdChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### SupportGroup\.OnIdChanging\(ValueChangedEventArgs\) Method

Raises the IdChanging event

```csharp
protected virtual void OnIdChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.OnIdChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.SupportGroup.OnKeyChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### SupportGroup\.OnKeyChanged\(ValueChangedEventArgs\) Method

Notifies clients that the identifier changed

```csharp
protected override void OnKeyChanged(NMF.Expressions.ValueChangedEventArgs e);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.OnKeyChanged(NMF.Expressions.ValueChangedEventArgs).e'></a>

`e` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

<a name='CoherenceFramework.CoMeta.SupportGroup.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement)'></a>

### SupportGroup\.PropagateNewModel\(Model, Model, IModelElement\) Method

Propagates through the composition hierarchy that an entire subtree has been added to a new model

```csharp
protected override void PropagateNewModel(NMF.Models.Model newModel, NMF.Models.Model oldModel, NMF.Models.IModelElement subtreeRoot);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).newModel'></a>

`newModel` [NMF\.Models\.Model](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.model 'NMF\.Models\.Model')

<a name='CoherenceFramework.CoMeta.SupportGroup.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).oldModel'></a>

`oldModel` [NMF\.Models\.Model](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.model 'NMF\.Models\.Model')

<a name='CoherenceFramework.CoMeta.SupportGroup.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).subtreeRoot'></a>

`subtreeRoot` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

<a name='CoherenceFramework.CoMeta.SupportGroup.SetFeature(string,object)'></a>

### SupportGroup\.SetFeature\(string, object\) Method

Sets a value to the given feature

```csharp
protected override void SetFeature(string feature, object value);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.SupportGroup.SetFeature(string,object).feature'></a>

`feature` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested feature

<a name='CoherenceFramework.CoMeta.SupportGroup.SetFeature(string,object).value'></a>

`value` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The value that should be set to that feature

<a name='CoherenceFramework.CoMeta.SupportGroup.ToIdentifierString()'></a>

### SupportGroup\.ToIdentifierString\(\) Method

Gets the identifier string for this model element

```csharp
public override string ToIdentifierString();
```

Implements [ToIdentifierString\(\)](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.toidentifierstring 'NMF\.Models\.IModelElement\.ToIdentifierString')

**Returns**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')<br>
The identifier string

## Events

<a name='CoherenceFramework.CoMeta.SupportGroup.GoalChanged'></a>

### SupportGroup\.GoalChanged Event

Gets fired when the Goal property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> GoalChanged;
```

Implements [GoalChanged](CoherenceFramework.CoMeta.ISupportGroup.md#CoherenceFramework.CoMeta.ISupportGroup.GoalChanged 'CoherenceFramework\.CoMeta\.ISupportGroup\.GoalChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.SupportGroup.GoalChanging'></a>

### SupportGroup\.GoalChanging Event

Gets fired before the Goal property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> GoalChanging;
```

Implements [GoalChanging](CoherenceFramework.CoMeta.ISupportGroup.md#CoherenceFramework.CoMeta.ISupportGroup.GoalChanging 'CoherenceFramework\.CoMeta\.ISupportGroup\.GoalChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.SupportGroup.IdChanged'></a>

### SupportGroup\.IdChanged Event

Gets fired when the Id property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> IdChanged;
```

Implements [IdChanged](CoherenceFramework.CoMeta.ISupportGroup.md#CoherenceFramework.CoMeta.ISupportGroup.IdChanged 'CoherenceFramework\.CoMeta\.ISupportGroup\.IdChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.SupportGroup.IdChanging'></a>

### SupportGroup\.IdChanging Event

Gets fired before the Id property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> IdChanging;
```

Implements [IdChanging](CoherenceFramework.CoMeta.ISupportGroup.md#CoherenceFramework.CoMeta.ISupportGroup.IdChanging 'CoherenceFramework\.CoMeta\.ISupportGroup\.IdChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')
