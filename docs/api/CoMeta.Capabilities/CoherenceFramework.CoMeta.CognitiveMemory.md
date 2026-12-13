---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Cognition](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# CognitiveMemory Class

Bounded, agent\-owned history\. Restoring it never rehydrates live observations or operations\.

```csharp
public sealed class CognitiveMemory
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CognitiveMemory

## Properties

<a name='CoherenceFramework.CoMeta.CognitiveMemory.Capacity'></a>

### CognitiveMemory\.Capacity Property

The maximum number of retained episodes\.

```csharp
public int Capacity { get; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoherenceFramework.CoMeta.CognitiveMemory.Episodes'></a>

### CognitiveMemory\.Episodes Property

The retained episodes, oldest first\.

```csharp
public System.Collections.Immutable.ImmutableArray<CoherenceFramework.CoMeta.Episode> Episodes { get; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[Episode](CoherenceFramework.CoMeta.Episode.md 'CoherenceFramework\.CoMeta\.Episode')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

## Methods

<a name='CoherenceFramework.CoMeta.CognitiveMemory.Get(System.Guid)'></a>

### CognitiveMemory\.Get\(Guid\) Method

Gets an episode by ID\. Throws if it is unknown or no longer retained\.

```csharp
public CoherenceFramework.CoMeta.Episode Get(System.Guid id);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.CognitiveMemory.Get(System.Guid).id'></a>

`id` [System\.Guid](https://learn.microsoft.com/en-us/dotnet/api/system.guid 'System\.Guid')

The execution ID\.

**Returns**

[Episode](CoherenceFramework.CoMeta.Episode.md 'CoherenceFramework\.CoMeta\.Episode')

<a name='CoherenceFramework.CoMeta.CognitiveMemory.Restore(System.IO.Stream)'></a>

### CognitiveMemory\.Restore\(Stream\) Method

Replaces the retained episodes with a validated archive\. An invalid archive leaves them unchanged\.

```csharp
public void Restore(System.IO.Stream input);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.CognitiveMemory.Restore(System.IO.Stream).input'></a>

`input` [System\.IO\.Stream](https://learn.microsoft.com/en-us/dotnet/api/system.io.stream 'System\.IO\.Stream')

The source stream\.

<a name='CoherenceFramework.CoMeta.CognitiveMemory.Retain(int)'></a>

### CognitiveMemory\.Retain\(int\) Method

Sets the capacity and removes the oldest episodes beyond it\.

```csharp
public void Retain(int count);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.CognitiveMemory.Retain(int).count'></a>

`count` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The number of episodes to retain, at least 1\.

<a name='CoherenceFramework.CoMeta.CognitiveMemory.Save(System.IO.Stream)'></a>

### CognitiveMemory\.Save\(Stream\) Method

Writes the retained episodes as a JSON archive\.

```csharp
public void Save(System.IO.Stream output);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.CognitiveMemory.Save(System.IO.Stream).output'></a>

`output` [System\.IO\.Stream](https://learn.microsoft.com/en-us/dotnet/api/system.io.stream 'System\.IO\.Stream')

The destination stream\.
