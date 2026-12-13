---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CBML](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# CbmlManager Class

Converts C\-BML Light orders into CoMeta networks\.

```csharp
public static class CbmlManager
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CbmlManager

## Methods

<a name='CoAgentLib.CbmlManager.Import(string)'></a>

### CbmlManager\.Import\(string\) Method

Imports the tasks and supported\-task associations from a C\-BML Light XML order\.

```csharp
public static CoherenceFramework.CoMeta.INetwork Import(string cbmlFile);
```

**Parameters**

<a name='CoAgentLib.CbmlManager.Import(string).cbmlFile'></a>

`cbmlFile` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

**Exceptions**

[System\.IO\.InvalidDataException](https://learn.microsoft.com/en-us/dotnet/api/system.io.invaliddataexception 'System\.IO\.InvalidDataException')<br>
The order is malformed or contains an invalid task reference\.
