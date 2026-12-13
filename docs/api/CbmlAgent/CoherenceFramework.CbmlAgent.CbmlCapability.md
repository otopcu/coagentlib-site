---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CBML](index.md 'index') / [CoherenceFramework\.CbmlAgent](index.md#CoherenceFramework.CbmlAgent 'CoherenceFramework\.CbmlAgent')

# CbmlCapability Class

Imports C\-BML Light orders as CoMeta networks for deliberation\.

```csharp
public sealed class CbmlCapability
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CbmlCapability

## Methods

<a name='CoherenceFramework.CbmlAgent.CbmlCapability.Import(string)'></a>

### CbmlCapability\.Import\(string\) Method

Imports the tasks and supported\-task associations from a C\-BML Light XML order\.

```csharp
public CoherenceFramework.CoMeta.INetwork Import(string cbmlFile);
```

**Parameters**

<a name='CoherenceFramework.CbmlAgent.CbmlCapability.Import(string).cbmlFile'></a>

`cbmlFile` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

**Returns**

[INetwork](../CoMeta.Models/CoherenceFramework.CoMeta.INetwork.md 'CoherenceFramework\.CoMeta\.INetwork')

**Exceptions**

[System\.IO\.InvalidDataException](https://learn.microsoft.com/en-us/dotnet/api/system.io.invaliddataexception 'System\.IO\.InvalidDataException')<br>
The order is malformed or contains an invalid task reference\.
