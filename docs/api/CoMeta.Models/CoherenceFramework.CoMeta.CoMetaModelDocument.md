---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# CoMetaModelDocument Class

Reads the semantic network from \.cometa documents\.

```csharp
public static class CoMetaModelDocument
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CoMetaModelDocument

## Fields

<a name='CoherenceFramework.CoMeta.CoMetaModelDocument.ModelEntry'></a>

### CoMetaModelDocument\.ModelEntry Field

The name of the archive entry that contains the network\.

```csharp
public const string ModelEntry = "network.xmi";
```

**Field Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoherenceFramework.CoMeta.CoMetaModelDocument.Load(string)'></a>

### CoMetaModelDocument\.Load\(string\) Method

Loads the semantic network from a \.cometa document\.

```csharp
public static CoherenceFramework.CoMeta.INetwork Load(string path);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.CoMetaModelDocument.Load(string).path'></a>

`path` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[INetwork](CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

<a name='CoherenceFramework.CoMeta.CoMetaModelDocument.Load(System.IO.Stream)'></a>

### CoMetaModelDocument\.Load\(Stream\) Method

Loads the semantic network from a \.cometa stream and leaves the stream open\.

```csharp
public static CoherenceFramework.CoMeta.INetwork Load(System.IO.Stream document);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.CoMetaModelDocument.Load(System.IO.Stream).document'></a>

`document` [System\.IO\.Stream](https://learn.microsoft.com/en-us/dotnet/api/system.io.stream 'System\.IO\.Stream')

**Returns**

[INetwork](CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')
