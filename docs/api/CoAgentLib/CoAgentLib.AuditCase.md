---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# AuditCase Struct

Observable prediction and the two models' decisions to obtain a perfect check\.

```csharp
public readonly record struct AuditCase : System.IEquatable<CoAgentLib.AuditCase>
```

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[AuditCase](CoAgentLib.AuditCase.md 'CoAgentLib\.AuditCase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.AuditCase.AuditCase(bool,bool,bool)'></a>

### AuditCase\(bool, bool, bool\) Constructor

Observable prediction and the two models' decisions to obtain a perfect check\.

```csharp
public AuditCase(bool Prediction, bool CurrentChecks, bool AlternativeChecks);
```

**Parameters**

<a name='CoAgentLib.AuditCase.AuditCase(bool,bool,bool).Prediction'></a>

`Prediction` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

The predicted label\.

<a name='CoAgentLib.AuditCase.AuditCase(bool,bool,bool).CurrentChecks'></a>

`CurrentChecks` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether the current model requests a check\.

<a name='CoAgentLib.AuditCase.AuditCase(bool,bool,bool).AlternativeChecks'></a>

`AlternativeChecks` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether the alternative model requests a check\.

## Properties

<a name='CoAgentLib.AuditCase.AlternativeChecks'></a>

### AuditCase\.AlternativeChecks Property

Whether the alternative model requests a check\.

```csharp
public bool AlternativeChecks { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.AuditCase.CurrentChecks'></a>

### AuditCase\.CurrentChecks Property

Whether the current model requests a check\.

```csharp
public bool CurrentChecks { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.AuditCase.Direction'></a>

### AuditCase\.Direction Property

1 if only the alternative checks, \-1 if only the current model checks and 0 if they agree\.

```csharp
public int Direction { get; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.AuditCase.Prediction'></a>

### AuditCase\.Prediction Property

The predicted label\.

```csharp
public bool Prediction { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')
