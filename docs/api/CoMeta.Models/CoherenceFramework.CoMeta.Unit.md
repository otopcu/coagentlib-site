---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# Unit Class

The default implementation of the Unit class

```csharp
public class Unit : NMF.Models.ModelElement, CoherenceFramework.CoMeta.IUnit, NMF.Models.IModelElement, System.ComponentModel.INotifyPropertyChanged, System.ComponentModel.INotifyPropertyChanging
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [NMF\.Models\.ModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.modelelement 'NMF\.Models\.ModelElement') → Unit

Implements [IUnit](CoherenceFramework.CoMeta.IUnit.md 'CoherenceFramework\.CoMeta\.IUnit'), [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement'), [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged'), [System\.ComponentModel\.INotifyPropertyChanging](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanging 'System\.ComponentModel\.INotifyPropertyChanging')

## Properties

<a name='CoherenceFramework.CoMeta.Unit.Acceptance'></a>

### Unit\.Acceptance Property

The acceptance property

```csharp
public System.Nullable<double> Acceptance { get; set; }
```

Implements [Acceptance](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.Acceptance 'CoherenceFramework\.CoMeta\.IUnit\.Acceptance')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Unit.Activation'></a>

### Unit\.Activation Property

The activation property

```csharp
public System.Nullable<double> Activation { get; set; }
```

Implements [Activation](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.Activation 'CoherenceFramework\.CoMeta\.IUnit\.Activation')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Unit.BaselinePriority'></a>

### Unit\.BaselinePriority Property

The baselinePriority property

```csharp
public System.Nullable<double> BaselinePriority { get; set; }
```

Implements [BaselinePriority](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.BaselinePriority 'CoherenceFramework\.CoMeta\.IUnit\.BaselinePriority')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Unit.CaseId'></a>

### Unit\.CaseId Property

The caseId property

```csharp
public string CaseId { get; set; }
```

Implements [CaseId](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.CaseId 'CoherenceFramework\.CoMeta\.IUnit\.CaseId')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Unit.CasePurpose'></a>

### Unit\.CasePurpose Property

The casePurpose property

```csharp
public string CasePurpose { get; set; }
```

Implements [CasePurpose](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.CasePurpose 'CoherenceFramework\.CoMeta\.IUnit\.CasePurpose')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Unit.ClassInstance'></a>

### Unit\.ClassInstance Property

Gets the Class model for this type

```csharp
public static NMF.Models.Meta.IClass ClassInstance { get; }
```

**Property Value**

[NMF\.Models\.Meta\.IClass](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.meta.iclass 'NMF\.Models\.Meta\.IClass')

<a name='CoherenceFramework.CoMeta.Unit.GoalId'></a>

### Unit\.GoalId Property

The goalId property

```csharp
public string GoalId { get; set; }
```

Implements [GoalId](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.GoalId 'CoherenceFramework\.CoMeta\.IUnit\.GoalId')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Unit.Id'></a>

### Unit\.Id Property

The id property

```csharp
public string Id { get; set; }
```

Implements [Id](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.Id 'CoherenceFramework\.CoMeta\.IUnit\.Id')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Unit.IsIdentified'></a>

### Unit\.IsIdentified Property

Gets a value indicating whether the current model element can be identified by an attribute value

```csharp
public override bool IsIdentified { get; }
```

Implements [IsIdentified](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.isidentified 'NMF\.Models\.IModelElement\.IsIdentified')

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.Unit.Kind'></a>

### Unit\.Kind Property

The kind property

```csharp
public System.Nullable<CoherenceFramework.CoMeta.UnitKind> Kind { get; set; }
```

Implements [Kind](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.Kind 'CoherenceFramework\.CoMeta\.IUnit\.Kind')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[UnitKind](CoherenceFramework.CoMeta.UnitKind.md 'CoherenceFramework\.CoMeta\.UnitKind')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Unit.Name'></a>

### Unit\.Name Property

The name property

```csharp
public string Name { get; set; }
```

Implements [Name](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.Name 'CoherenceFramework\.CoMeta\.IUnit\.Name')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Unit.Observed'></a>

### Unit\.Observed Property

The observed property

```csharp
public bool Observed { get; set; }
```

Implements [Observed](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.Observed 'CoherenceFramework\.CoMeta\.IUnit\.Observed')

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.Unit.PositionX'></a>

### Unit\.PositionX Property

The positionX property

```csharp
public System.Nullable<double> PositionX { get; set; }
```

Implements [PositionX](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.PositionX 'CoherenceFramework\.CoMeta\.IUnit\.PositionX')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Unit.PositionY'></a>

### Unit\.PositionY Property

The positionY property

```csharp
public System.Nullable<double> PositionY { get; set; }
```

Implements [PositionY](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.PositionY 'CoherenceFramework\.CoMeta\.IUnit\.PositionY')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Unit.PriorityInfluence'></a>

### Unit\.PriorityInfluence Property

The priorityInfluence property

```csharp
public System.Nullable<double> PriorityInfluence { get; set; }
```

Implements [PriorityInfluence](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.PriorityInfluence 'CoherenceFramework\.CoMeta\.IUnit\.PriorityInfluence')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Unit.ProposedExplanation'></a>

### Unit\.ProposedExplanation Property

The proposedExplanation property

```csharp
public string ProposedExplanation { get; set; }
```

Implements [ProposedExplanation](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ProposedExplanation 'CoherenceFramework\.CoMeta\.IUnit\.ProposedExplanation')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Unit.ProposedPlan'></a>

### Unit\.ProposedPlan Property

The proposedPlan property

```csharp
public string ProposedPlan { get; set; }
```

Implements [ProposedPlan](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ProposedPlan 'CoherenceFramework\.CoMeta\.IUnit\.ProposedPlan')

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Unit.Valence'></a>

### Unit\.Valence Property

The valence property

```csharp
public System.Nullable<double> Valence { get; set; }
```

Implements [Valence](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.Valence 'CoherenceFramework\.CoMeta\.IUnit\.Valence')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Unit.VelocityX'></a>

### Unit\.VelocityX Property

The velocityX property

```csharp
public System.Nullable<double> VelocityX { get; set; }
```

Implements [VelocityX](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.VelocityX 'CoherenceFramework\.CoMeta\.IUnit\.VelocityX')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

<a name='CoherenceFramework.CoMeta.Unit.VelocityY'></a>

### Unit\.VelocityY Property

The velocityY property

```csharp
public System.Nullable<double> VelocityY { get; set; }
```

Implements [VelocityY](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.VelocityY 'CoherenceFramework\.CoMeta\.IUnit\.VelocityY')

**Property Value**

[System\.Nullable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.nullable-1 'System\.Nullable\`1')

## Methods

<a name='CoherenceFramework.CoMeta.Unit.CreateUriWithFragment(string,bool,NMF.Models.IModelElement)'></a>

### Unit\.CreateUriWithFragment\(string, bool, IModelElement\) Method

Creates the uri with the given fragment starting from the current model element

```csharp
protected override System.Uri CreateUriWithFragment(string fragment, bool absolute, NMF.Models.IModelElement baseElement);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).fragment'></a>

`fragment` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoherenceFramework.CoMeta.Unit.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).absolute'></a>

`absolute` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoherenceFramework.CoMeta.Unit.CreateUriWithFragment(string,bool,NMF.Models.IModelElement).baseElement'></a>

`baseElement` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

**Returns**

[System\.Uri](https://learn.microsoft.com/en-us/dotnet/api/system.uri 'System\.Uri')

<a name='CoherenceFramework.CoMeta.Unit.GetAttributeValue(string,int)'></a>

### Unit\.GetAttributeValue\(string, int\) Method

Resolves the given attribute name

```csharp
protected override object GetAttributeValue(string attribute, int index);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.GetAttributeValue(string,int).attribute'></a>

`attribute` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested attribute name

<a name='CoherenceFramework.CoMeta.Unit.GetAttributeValue(string,int).index'></a>

`index` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The index of this attribute

**Returns**

[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')<br>
The attribute value or null if it could not be found

<a name='CoherenceFramework.CoMeta.Unit.GetClass()'></a>

### Unit\.GetClass\(\) Method

Gets the Class for this model element

```csharp
public override NMF.Models.Meta.IClass GetClass();
```

Implements [GetClass\(\)](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.getclass 'NMF\.Models\.IModelElement\.GetClass')

**Returns**

[NMF\.Models\.Meta\.IClass](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.meta.iclass 'NMF\.Models\.Meta\.IClass')

<a name='CoherenceFramework.CoMeta.Unit.GetExpressionForAttribute(string)'></a>

### Unit\.GetExpressionForAttribute\(string\) Method

Gets the property expression for the given attribute

```csharp
protected override NMF.Expressions.INotifyExpression<object> GetExpressionForAttribute(string attribute);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.GetExpressionForAttribute(string).attribute'></a>

`attribute` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested attribute in upper case

**Returns**

[NMF\.Expressions\.INotifyExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifyexpression-1 'NMF\.Expressions\.INotifyExpression\`1')<br>
An incremental property expression

<a name='CoherenceFramework.CoMeta.Unit.OnAcceptanceChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnAcceptanceChanged\(ValueChangedEventArgs\) Method

Raises the AcceptanceChanged event

```csharp
protected virtual void OnAcceptanceChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnAcceptanceChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnAcceptanceChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnAcceptanceChanging\(ValueChangedEventArgs\) Method

Raises the AcceptanceChanging event

```csharp
protected virtual void OnAcceptanceChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnAcceptanceChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnActivationChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnActivationChanged\(ValueChangedEventArgs\) Method

Raises the ActivationChanged event

```csharp
protected virtual void OnActivationChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnActivationChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnActivationChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnActivationChanging\(ValueChangedEventArgs\) Method

Raises the ActivationChanging event

```csharp
protected virtual void OnActivationChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnActivationChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnBaselinePriorityChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnBaselinePriorityChanged\(ValueChangedEventArgs\) Method

Raises the BaselinePriorityChanged event

```csharp
protected virtual void OnBaselinePriorityChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnBaselinePriorityChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnBaselinePriorityChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnBaselinePriorityChanging\(ValueChangedEventArgs\) Method

Raises the BaselinePriorityChanging event

```csharp
protected virtual void OnBaselinePriorityChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnBaselinePriorityChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnCaseIdChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnCaseIdChanged\(ValueChangedEventArgs\) Method

Raises the CaseIdChanged event

```csharp
protected virtual void OnCaseIdChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnCaseIdChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnCaseIdChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnCaseIdChanging\(ValueChangedEventArgs\) Method

Raises the CaseIdChanging event

```csharp
protected virtual void OnCaseIdChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnCaseIdChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnCasePurposeChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnCasePurposeChanged\(ValueChangedEventArgs\) Method

Raises the CasePurposeChanged event

```csharp
protected virtual void OnCasePurposeChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnCasePurposeChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnCasePurposeChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnCasePurposeChanging\(ValueChangedEventArgs\) Method

Raises the CasePurposeChanging event

```csharp
protected virtual void OnCasePurposeChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnCasePurposeChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnGoalIdChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnGoalIdChanged\(ValueChangedEventArgs\) Method

Raises the GoalIdChanged event

```csharp
protected virtual void OnGoalIdChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnGoalIdChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnGoalIdChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnGoalIdChanging\(ValueChangedEventArgs\) Method

Raises the GoalIdChanging event

```csharp
protected virtual void OnGoalIdChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnGoalIdChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnIdChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnIdChanged\(ValueChangedEventArgs\) Method

Raises the IdChanged event

```csharp
protected virtual void OnIdChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnIdChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnIdChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnIdChanging\(ValueChangedEventArgs\) Method

Raises the IdChanging event

```csharp
protected virtual void OnIdChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnIdChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnKeyChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnKeyChanged\(ValueChangedEventArgs\) Method

Notifies clients that the identifier changed

```csharp
protected override void OnKeyChanged(NMF.Expressions.ValueChangedEventArgs e);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnKeyChanged(NMF.Expressions.ValueChangedEventArgs).e'></a>

`e` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

<a name='CoherenceFramework.CoMeta.Unit.OnKindChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnKindChanged\(ValueChangedEventArgs\) Method

Raises the KindChanged event

```csharp
protected virtual void OnKindChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnKindChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnKindChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnKindChanging\(ValueChangedEventArgs\) Method

Raises the KindChanging event

```csharp
protected virtual void OnKindChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnKindChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnNameChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnNameChanged\(ValueChangedEventArgs\) Method

Raises the NameChanged event

```csharp
protected virtual void OnNameChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnNameChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnNameChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnNameChanging\(ValueChangedEventArgs\) Method

Raises the NameChanging event

```csharp
protected virtual void OnNameChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnNameChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnObservedChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnObservedChanged\(ValueChangedEventArgs\) Method

Raises the ObservedChanged event

```csharp
protected virtual void OnObservedChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnObservedChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnObservedChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnObservedChanging\(ValueChangedEventArgs\) Method

Raises the ObservedChanging event

```csharp
protected virtual void OnObservedChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnObservedChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnPositionXChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnPositionXChanged\(ValueChangedEventArgs\) Method

Raises the PositionXChanged event

```csharp
protected virtual void OnPositionXChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnPositionXChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnPositionXChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnPositionXChanging\(ValueChangedEventArgs\) Method

Raises the PositionXChanging event

```csharp
protected virtual void OnPositionXChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnPositionXChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnPositionYChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnPositionYChanged\(ValueChangedEventArgs\) Method

Raises the PositionYChanged event

```csharp
protected virtual void OnPositionYChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnPositionYChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnPositionYChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnPositionYChanging\(ValueChangedEventArgs\) Method

Raises the PositionYChanging event

```csharp
protected virtual void OnPositionYChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnPositionYChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnPriorityInfluenceChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnPriorityInfluenceChanged\(ValueChangedEventArgs\) Method

Raises the PriorityInfluenceChanged event

```csharp
protected virtual void OnPriorityInfluenceChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnPriorityInfluenceChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnPriorityInfluenceChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnPriorityInfluenceChanging\(ValueChangedEventArgs\) Method

Raises the PriorityInfluenceChanging event

```csharp
protected virtual void OnPriorityInfluenceChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnPriorityInfluenceChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnProposedExplanationChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnProposedExplanationChanged\(ValueChangedEventArgs\) Method

Raises the ProposedExplanationChanged event

```csharp
protected virtual void OnProposedExplanationChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnProposedExplanationChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnProposedExplanationChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnProposedExplanationChanging\(ValueChangedEventArgs\) Method

Raises the ProposedExplanationChanging event

```csharp
protected virtual void OnProposedExplanationChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnProposedExplanationChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnProposedPlanChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnProposedPlanChanged\(ValueChangedEventArgs\) Method

Raises the ProposedPlanChanged event

```csharp
protected virtual void OnProposedPlanChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnProposedPlanChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnProposedPlanChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnProposedPlanChanging\(ValueChangedEventArgs\) Method

Raises the ProposedPlanChanging event

```csharp
protected virtual void OnProposedPlanChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnProposedPlanChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnValenceChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnValenceChanged\(ValueChangedEventArgs\) Method

Raises the ValenceChanged event

```csharp
protected virtual void OnValenceChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnValenceChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnValenceChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnValenceChanging\(ValueChangedEventArgs\) Method

Raises the ValenceChanging event

```csharp
protected virtual void OnValenceChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnValenceChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnVelocityXChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnVelocityXChanged\(ValueChangedEventArgs\) Method

Raises the VelocityXChanged event

```csharp
protected virtual void OnVelocityXChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnVelocityXChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnVelocityXChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnVelocityXChanging\(ValueChangedEventArgs\) Method

Raises the VelocityXChanging event

```csharp
protected virtual void OnVelocityXChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnVelocityXChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnVelocityYChanged(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnVelocityYChanged\(ValueChangedEventArgs\) Method

Raises the VelocityYChanged event

```csharp
protected virtual void OnVelocityYChanged(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnVelocityYChanged(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.OnVelocityYChanging(NMF.Expressions.ValueChangedEventArgs)'></a>

### Unit\.OnVelocityYChanging\(ValueChangedEventArgs\) Method

Raises the VelocityYChanging event

```csharp
protected virtual void OnVelocityYChanging(NMF.Expressions.ValueChangedEventArgs eventArgs);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.OnVelocityYChanging(NMF.Expressions.ValueChangedEventArgs).eventArgs'></a>

`eventArgs` [NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')

The event data

<a name='CoherenceFramework.CoMeta.Unit.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement)'></a>

### Unit\.PropagateNewModel\(Model, Model, IModelElement\) Method

Propagates through the composition hierarchy that an entire subtree has been added to a new model

```csharp
protected override void PropagateNewModel(NMF.Models.Model newModel, NMF.Models.Model oldModel, NMF.Models.IModelElement subtreeRoot);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).newModel'></a>

`newModel` [NMF\.Models\.Model](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.model 'NMF\.Models\.Model')

<a name='CoherenceFramework.CoMeta.Unit.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).oldModel'></a>

`oldModel` [NMF\.Models\.Model](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.model 'NMF\.Models\.Model')

<a name='CoherenceFramework.CoMeta.Unit.PropagateNewModel(NMF.Models.Model,NMF.Models.Model,NMF.Models.IModelElement).subtreeRoot'></a>

`subtreeRoot` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

<a name='CoherenceFramework.CoMeta.Unit.SetFeature(string,object)'></a>

### Unit\.SetFeature\(string, object\) Method

Sets a value to the given feature

```csharp
protected override void SetFeature(string feature, object value);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Unit.SetFeature(string,object).feature'></a>

`feature` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The requested feature

<a name='CoherenceFramework.CoMeta.Unit.SetFeature(string,object).value'></a>

`value` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The value that should be set to that feature

<a name='CoherenceFramework.CoMeta.Unit.ToIdentifierString()'></a>

### Unit\.ToIdentifierString\(\) Method

Gets the identifier string for this model element

```csharp
public override string ToIdentifierString();
```

Implements [ToIdentifierString\(\)](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement.toidentifierstring 'NMF\.Models\.IModelElement\.ToIdentifierString')

**Returns**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')<br>
The identifier string

## Events

<a name='CoherenceFramework.CoMeta.Unit.AcceptanceChanged'></a>

### Unit\.AcceptanceChanged Event

Gets fired when the Acceptance property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> AcceptanceChanged;
```

Implements [AcceptanceChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.AcceptanceChanged 'CoherenceFramework\.CoMeta\.IUnit\.AcceptanceChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.AcceptanceChanging'></a>

### Unit\.AcceptanceChanging Event

Gets fired before the Acceptance property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> AcceptanceChanging;
```

Implements [AcceptanceChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.AcceptanceChanging 'CoherenceFramework\.CoMeta\.IUnit\.AcceptanceChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.ActivationChanged'></a>

### Unit\.ActivationChanged Event

Gets fired when the Activation property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> ActivationChanged;
```

Implements [ActivationChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ActivationChanged 'CoherenceFramework\.CoMeta\.IUnit\.ActivationChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.ActivationChanging'></a>

### Unit\.ActivationChanging Event

Gets fired before the Activation property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> ActivationChanging;
```

Implements [ActivationChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ActivationChanging 'CoherenceFramework\.CoMeta\.IUnit\.ActivationChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.BaselinePriorityChanged'></a>

### Unit\.BaselinePriorityChanged Event

Gets fired when the BaselinePriority property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> BaselinePriorityChanged;
```

Implements [BaselinePriorityChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.BaselinePriorityChanged 'CoherenceFramework\.CoMeta\.IUnit\.BaselinePriorityChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.BaselinePriorityChanging'></a>

### Unit\.BaselinePriorityChanging Event

Gets fired before the BaselinePriority property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> BaselinePriorityChanging;
```

Implements [BaselinePriorityChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.BaselinePriorityChanging 'CoherenceFramework\.CoMeta\.IUnit\.BaselinePriorityChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.CaseIdChanged'></a>

### Unit\.CaseIdChanged Event

Gets fired when the CaseId property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> CaseIdChanged;
```

Implements [CaseIdChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.CaseIdChanged 'CoherenceFramework\.CoMeta\.IUnit\.CaseIdChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.CaseIdChanging'></a>

### Unit\.CaseIdChanging Event

Gets fired before the CaseId property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> CaseIdChanging;
```

Implements [CaseIdChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.CaseIdChanging 'CoherenceFramework\.CoMeta\.IUnit\.CaseIdChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.CasePurposeChanged'></a>

### Unit\.CasePurposeChanged Event

Gets fired when the CasePurpose property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> CasePurposeChanged;
```

Implements [CasePurposeChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.CasePurposeChanged 'CoherenceFramework\.CoMeta\.IUnit\.CasePurposeChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.CasePurposeChanging'></a>

### Unit\.CasePurposeChanging Event

Gets fired before the CasePurpose property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> CasePurposeChanging;
```

Implements [CasePurposeChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.CasePurposeChanging 'CoherenceFramework\.CoMeta\.IUnit\.CasePurposeChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.GoalIdChanged'></a>

### Unit\.GoalIdChanged Event

Gets fired when the GoalId property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> GoalIdChanged;
```

Implements [GoalIdChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.GoalIdChanged 'CoherenceFramework\.CoMeta\.IUnit\.GoalIdChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.GoalIdChanging'></a>

### Unit\.GoalIdChanging Event

Gets fired before the GoalId property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> GoalIdChanging;
```

Implements [GoalIdChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.GoalIdChanging 'CoherenceFramework\.CoMeta\.IUnit\.GoalIdChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.IdChanged'></a>

### Unit\.IdChanged Event

Gets fired when the Id property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> IdChanged;
```

Implements [IdChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.IdChanged 'CoherenceFramework\.CoMeta\.IUnit\.IdChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.IdChanging'></a>

### Unit\.IdChanging Event

Gets fired before the Id property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> IdChanging;
```

Implements [IdChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.IdChanging 'CoherenceFramework\.CoMeta\.IUnit\.IdChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.KindChanged'></a>

### Unit\.KindChanged Event

Gets fired when the Kind property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> KindChanged;
```

Implements [KindChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.KindChanged 'CoherenceFramework\.CoMeta\.IUnit\.KindChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.KindChanging'></a>

### Unit\.KindChanging Event

Gets fired before the Kind property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> KindChanging;
```

Implements [KindChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.KindChanging 'CoherenceFramework\.CoMeta\.IUnit\.KindChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.NameChanged'></a>

### Unit\.NameChanged Event

Gets fired when the Name property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> NameChanged;
```

Implements [NameChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.NameChanged 'CoherenceFramework\.CoMeta\.IUnit\.NameChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.NameChanging'></a>

### Unit\.NameChanging Event

Gets fired before the Name property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> NameChanging;
```

Implements [NameChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.NameChanging 'CoherenceFramework\.CoMeta\.IUnit\.NameChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.ObservedChanged'></a>

### Unit\.ObservedChanged Event

Gets fired when the Observed property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> ObservedChanged;
```

Implements [ObservedChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ObservedChanged 'CoherenceFramework\.CoMeta\.IUnit\.ObservedChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.ObservedChanging'></a>

### Unit\.ObservedChanging Event

Gets fired before the Observed property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> ObservedChanging;
```

Implements [ObservedChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ObservedChanging 'CoherenceFramework\.CoMeta\.IUnit\.ObservedChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.PositionXChanged'></a>

### Unit\.PositionXChanged Event

Gets fired when the PositionX property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> PositionXChanged;
```

Implements [PositionXChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.PositionXChanged 'CoherenceFramework\.CoMeta\.IUnit\.PositionXChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.PositionXChanging'></a>

### Unit\.PositionXChanging Event

Gets fired before the PositionX property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> PositionXChanging;
```

Implements [PositionXChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.PositionXChanging 'CoherenceFramework\.CoMeta\.IUnit\.PositionXChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.PositionYChanged'></a>

### Unit\.PositionYChanged Event

Gets fired when the PositionY property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> PositionYChanged;
```

Implements [PositionYChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.PositionYChanged 'CoherenceFramework\.CoMeta\.IUnit\.PositionYChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.PositionYChanging'></a>

### Unit\.PositionYChanging Event

Gets fired before the PositionY property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> PositionYChanging;
```

Implements [PositionYChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.PositionYChanging 'CoherenceFramework\.CoMeta\.IUnit\.PositionYChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.PriorityInfluenceChanged'></a>

### Unit\.PriorityInfluenceChanged Event

Gets fired when the PriorityInfluence property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> PriorityInfluenceChanged;
```

Implements [PriorityInfluenceChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.PriorityInfluenceChanged 'CoherenceFramework\.CoMeta\.IUnit\.PriorityInfluenceChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.PriorityInfluenceChanging'></a>

### Unit\.PriorityInfluenceChanging Event

Gets fired before the PriorityInfluence property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> PriorityInfluenceChanging;
```

Implements [PriorityInfluenceChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.PriorityInfluenceChanging 'CoherenceFramework\.CoMeta\.IUnit\.PriorityInfluenceChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.ProposedExplanationChanged'></a>

### Unit\.ProposedExplanationChanged Event

Gets fired when the ProposedExplanation property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> ProposedExplanationChanged;
```

Implements [ProposedExplanationChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ProposedExplanationChanged 'CoherenceFramework\.CoMeta\.IUnit\.ProposedExplanationChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.ProposedExplanationChanging'></a>

### Unit\.ProposedExplanationChanging Event

Gets fired before the ProposedExplanation property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> ProposedExplanationChanging;
```

Implements [ProposedExplanationChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ProposedExplanationChanging 'CoherenceFramework\.CoMeta\.IUnit\.ProposedExplanationChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.ProposedPlanChanged'></a>

### Unit\.ProposedPlanChanged Event

Gets fired when the ProposedPlan property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> ProposedPlanChanged;
```

Implements [ProposedPlanChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ProposedPlanChanged 'CoherenceFramework\.CoMeta\.IUnit\.ProposedPlanChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.ProposedPlanChanging'></a>

### Unit\.ProposedPlanChanging Event

Gets fired before the ProposedPlan property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> ProposedPlanChanging;
```

Implements [ProposedPlanChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ProposedPlanChanging 'CoherenceFramework\.CoMeta\.IUnit\.ProposedPlanChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.ValenceChanged'></a>

### Unit\.ValenceChanged Event

Gets fired when the Valence property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> ValenceChanged;
```

Implements [ValenceChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ValenceChanged 'CoherenceFramework\.CoMeta\.IUnit\.ValenceChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.ValenceChanging'></a>

### Unit\.ValenceChanging Event

Gets fired before the Valence property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> ValenceChanging;
```

Implements [ValenceChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.ValenceChanging 'CoherenceFramework\.CoMeta\.IUnit\.ValenceChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.VelocityXChanged'></a>

### Unit\.VelocityXChanged Event

Gets fired when the VelocityX property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> VelocityXChanged;
```

Implements [VelocityXChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.VelocityXChanged 'CoherenceFramework\.CoMeta\.IUnit\.VelocityXChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.VelocityXChanging'></a>

### Unit\.VelocityXChanging Event

Gets fired before the VelocityX property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> VelocityXChanging;
```

Implements [VelocityXChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.VelocityXChanging 'CoherenceFramework\.CoMeta\.IUnit\.VelocityXChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.VelocityYChanged'></a>

### Unit\.VelocityYChanged Event

Gets fired when the VelocityY property changed its value

```csharp
public event EventHandler<ValueChangedEventArgs> VelocityYChanged;
```

Implements [VelocityYChanged](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.VelocityYChanged 'CoherenceFramework\.CoMeta\.IUnit\.VelocityYChanged')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')

<a name='CoherenceFramework.CoMeta.Unit.VelocityYChanging'></a>

### Unit\.VelocityYChanging Event

Gets fired before the VelocityY property changes its value

```csharp
public event EventHandler<ValueChangedEventArgs> VelocityYChanging;
```

Implements [VelocityYChanging](CoherenceFramework.CoMeta.IUnit.md#CoherenceFramework.CoMeta.IUnit.VelocityYChanging 'CoherenceFramework\.CoMeta\.IUnit\.VelocityYChanging')

**Event Type**

[System\.EventHandler&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')[NMF\.Expressions\.ValueChangedEventArgs](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.valuechangedeventargs 'NMF\.Expressions\.ValueChangedEventArgs')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler-1 'System\.EventHandler\`1')
