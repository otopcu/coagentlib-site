---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DeCoModelManager Class

Loads and saves CoMeta networks\.

```csharp
public static class DeCoModelManager
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DeCoModelManager

## Methods

<a name='CoAgentLib.DeCoModelManager.Load(string)'></a>

### DeCoModelManager\.Load\(string\) Method

Loads a CoMeta network from XMI or a legacy model document\.

```csharp
public static CoherenceFramework.CoMeta.INetwork Load(string file);
```

**Parameters**

<a name='CoAgentLib.DeCoModelManager.Load(string).file'></a>

`file` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

**Exceptions**

[System\.IO\.InvalidDataException](https://learn.microsoft.com/en-us/dotnet/api/system.io.invaliddataexception 'System\.IO\.InvalidDataException')<br>
The file does not contain a readable network\.

<a name='CoAgentLib.DeCoModelManager.Save(CoherenceFramework.CoMeta.INetwork,string)'></a>

### DeCoModelManager\.Save\(INetwork, string\) Method

Serializes a CoMeta network to XMI and replaces the destination after serialization succeeds\.

```csharp
public static void Save(CoherenceFramework.CoMeta.INetwork model, string file);
```

**Parameters**

<a name='CoAgentLib.DeCoModelManager.Save(CoherenceFramework.CoMeta.INetwork,string).model'></a>

`model` [INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

<a name='CoAgentLib.DeCoModelManager.Save(CoherenceFramework.CoMeta.INetwork,string).file'></a>

`file` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Exceptions**

[System\.IO\.InvalidDataException](https://learn.microsoft.com/en-us/dotnet/api/system.io.invaliddataexception 'System\.IO\.InvalidDataException')<br>
The network could not be serialized\.
