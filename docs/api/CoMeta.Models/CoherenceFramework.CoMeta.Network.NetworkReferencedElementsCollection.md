---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta').[Network](CoherenceFramework.CoMeta.Network.md 'CoherenceFramework\.CoMeta\.Network')

# Network\.NetworkReferencedElementsCollection Class

The collection class to to represent the children of the Network class

```csharp
public class Network.NetworkReferencedElementsCollection : NMF.Models.Collections.ReferenceCollection, NMF.Expressions.ICollectionExpression<NMF.Models.IModelElement>, NMF.Expressions.IEnumerableExpression<NMF.Models.IModelElement>, System.Collections.Generic.IEnumerable<NMF.Models.IModelElement>, System.Collections.IEnumerable, NMF.Expressions.IEnumerableExpression, System.Collections.Generic.ICollection<NMF.Models.IModelElement>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [NMF\.Models\.Collections\.ReferenceCollection](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.collections.referencecollection 'NMF\.Models\.Collections\.ReferenceCollection') → NetworkReferencedElementsCollection

Implements [NMF\.Expressions\.ICollectionExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.icollectionexpression-1 'NMF\.Expressions\.ICollectionExpression\`1')[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.icollectionexpression-1 'NMF\.Expressions\.ICollectionExpression\`1'), [NMF\.Expressions\.IEnumerableExpression&lt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.ienumerableexpression-1 'NMF\.Expressions\.IEnumerableExpression\`1')[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.ienumerableexpression-1 'NMF\.Expressions\.IEnumerableExpression\`1'), [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1'), [System\.Collections\.IEnumerable](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ienumerable 'System\.Collections\.IEnumerable'), [NMF\.Expressions\.IEnumerableExpression](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.ienumerableexpression 'NMF\.Expressions\.IEnumerableExpression'), [System\.Collections\.Generic\.ICollection&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1 'System\.Collections\.Generic\.ICollection\`1')[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1 'System\.Collections\.Generic\.ICollection\`1')

## Constructors

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.NetworkReferencedElementsCollection(CoherenceFramework.CoMeta.Network)'></a>

### NetworkReferencedElementsCollection\(Network\) Constructor

Creates a new instance

```csharp
public NetworkReferencedElementsCollection(CoherenceFramework.CoMeta.Network parent);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.NetworkReferencedElementsCollection(CoherenceFramework.CoMeta.Network).parent'></a>

`parent` [Network](CoherenceFramework.CoMeta.Network.md 'CoherenceFramework\.CoMeta\.Network')

## Properties

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.Count'></a>

### Network\.NetworkReferencedElementsCollection\.Count Property

Gets the amount of elements contained in this collection

```csharp
public override int Count { get; }
```

Implements [Count](https://learn.microsoft.com/en-us/dotnet/api/system.collections.icollection.count 'System\.Collections\.ICollection\.Count'), [Count](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1.count 'System\.Collections\.Generic\.ICollection\`1\.Count')

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

## Methods

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.Add(NMF.Models.IModelElement)'></a>

### Network\.NetworkReferencedElementsCollection\.Add\(IModelElement\) Method

Adds the given element to the collection

```csharp
public override void Add(NMF.Models.IModelElement item);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.Add(NMF.Models.IModelElement).item'></a>

`item` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

The item to add

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.Clear()'></a>

### Network\.NetworkReferencedElementsCollection\.Clear\(\) Method

Clears the collection and resets all references that implement it\.

```csharp
public override void Clear();
```

Implements [Clear\(\)](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ilist.clear 'System\.Collections\.IList\.Clear'), [Clear\(\)](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.icollection-1.clear 'System\.Collections\.Generic\.ICollection\`1\.Clear')

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.Contains(NMF.Models.IModelElement)'></a>

### Network\.NetworkReferencedElementsCollection\.Contains\(IModelElement\) Method

Gets a value indicating whether the given element is contained in the collection

```csharp
public override bool Contains(NMF.Models.IModelElement item);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.Contains(NMF.Models.IModelElement).item'></a>

`item` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

The item that should be looked out for

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
True, if it is contained, otherwise False

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.CopyTo(NMF.Models.IModelElement[],int)'></a>

### Network\.NetworkReferencedElementsCollection\.CopyTo\(IModelElement\[\], int\) Method

Copies the contents of the collection to the given array starting from the given array index

```csharp
public override void CopyTo(NMF.Models.IModelElement[] array, int arrayIndex);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.CopyTo(NMF.Models.IModelElement[],int).array'></a>

`array` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[\[\]](https://learn.microsoft.com/en-us/dotnet/api/system.array 'System\.Array')

The array in which the elements should be copied

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.CopyTo(NMF.Models.IModelElement[],int).arrayIndex'></a>

`arrayIndex` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The starting index

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.CreateDependencies()'></a>

### Network\.NetworkReferencedElementsCollection\.CreateDependencies\(\) Method

Creates dependencies for the given collection

```csharp
protected override NMF.Expressions.INotifiable[] CreateDependencies();
```

**Returns**

[NMF\.Expressions\.INotifiable](https://learn.microsoft.com/en-us/dotnet/api/nmf.expressions.inotifiable 'NMF\.Expressions\.INotifiable')[\[\]](https://learn.microsoft.com/en-us/dotnet/api/system.array 'System\.Array')<br>
A collection of dependencies

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.GetEnumerator()'></a>

### Network\.NetworkReferencedElementsCollection\.GetEnumerator\(\) Method

Gets an enumerator that enumerates the collection

```csharp
public override System.Collections.Generic.IEnumerator<NMF.Models.IModelElement> GetEnumerator();
```

Implements [GetEnumerator\(\)](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1.getenumerator 'System\.Collections\.Generic\.IEnumerable\`1\.GetEnumerator'), [GetEnumerator\(\)](https://learn.microsoft.com/en-us/dotnet/api/system.collections.ienumerable.getenumerator 'System\.Collections\.IEnumerable\.GetEnumerator')

**Returns**

[System\.Collections\.Generic\.IEnumerator&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerator-1 'System\.Collections\.Generic\.IEnumerator\`1')[NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerator-1 'System\.Collections\.Generic\.IEnumerator\`1')<br>
A generic enumerator

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.Remove(NMF.Models.IModelElement)'></a>

### Network\.NetworkReferencedElementsCollection\.Remove\(IModelElement\) Method

Removes the given item from the collection

```csharp
public override bool Remove(NMF.Models.IModelElement item);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.Network.NetworkReferencedElementsCollection.Remove(NMF.Models.IModelElement).item'></a>

`item` [NMF\.Models\.IModelElement](https://learn.microsoft.com/en-us/dotnet/api/nmf.models.imodelelement 'NMF\.Models\.IModelElement')

The item that should be removed

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
True, if the item was removed, otherwise False
