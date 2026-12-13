---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# CoAgentVersion Class

Reports the loaded CoAgentLib runtime, independent of the host application's version\.

```csharp
public static class CoAgentVersion
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CoAgentVersion

## Properties

<a name='CoAgentLib.CoAgentVersion.AssemblyVersion'></a>

### CoAgentVersion\.AssemblyVersion Property

The four\-part numeric assembly version\.

```csharp
public static System.Version AssemblyVersion { get; }
```

**Property Value**

[System\.Version](https://learn.microsoft.com/en-us/dotnet/api/system.version 'System\.Version')

<a name='CoAgentLib.CoAgentVersion.IsDevelopment'></a>

### CoAgentVersion\.IsDevelopment Property

True for development builds\.

```csharp
public static bool IsDevelopment { get; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.CoAgentVersion.Version'></a>

### CoAgentVersion\.Version Property

The product version including the development suffix when present\.

```csharp
public static string Version { get; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
