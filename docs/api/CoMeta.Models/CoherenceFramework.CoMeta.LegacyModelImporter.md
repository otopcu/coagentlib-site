---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CoMeta.Models](index.md 'index') / [CoherenceFramework\.CoMeta](index.md#CoherenceFramework.CoMeta 'CoherenceFramework\.CoMeta')

# LegacyModelImporter Class

Imports a legacy model into the NMF metamodel without writing to the source files\.

```csharp
public static class LegacyModelImporter
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → LegacyModelImporter

## Methods

<a name='CoherenceFramework.CoMeta.LegacyModelImporter.Import(string)'></a>

### LegacyModelImporter\.Import\(string\) Method

Imports a legacy model file\.

```csharp
public static CoherenceFramework.CoMeta.Network Import(string path);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.LegacyModelImporter.Import(string).path'></a>

`path` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The path of the legacy model file\.

**Returns**

[Network](CoherenceFramework.CoMeta.Network.md 'CoherenceFramework\.CoMeta\.Network')<br>
The imported network\.

<a name='CoherenceFramework.CoMeta.LegacyModelImporter.Import(System.IO.Stream)'></a>

### LegacyModelImporter\.Import\(Stream\) Method

Imports a legacy model from a stream\.

```csharp
public static CoherenceFramework.CoMeta.Network Import(System.IO.Stream stream);
```

**Parameters**

<a name='CoherenceFramework.CoMeta.LegacyModelImporter.Import(System.IO.Stream).stream'></a>

`stream` [System\.IO\.Stream](https://learn.microsoft.com/en-us/dotnet/api/system.io.stream 'System\.IO\.Stream')

The stream that contains the legacy model XML\.

**Returns**

[Network](CoherenceFramework.CoMeta.Network.md 'CoherenceFramework\.CoMeta\.Network')<br>
The imported network\.
