---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# AuditResult Class

Bounds on the completed sample estimate, not a confidence interval for population utility\.

```csharp
public sealed record AuditResult : System.IEquatable<CoAgentLib.AuditResult>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → AuditResult

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[AuditResult](CoAgentLib.AuditResult.md 'CoAgentLib\.AuditResult')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.AuditResult.AuditResult(int,System.Collections.Immutable.ImmutableArray_int_,System.Collections.Immutable.ImmutableArray_int_,decimal,decimal,bool)'></a>

### AuditResult\(int, ImmutableArray&lt;int\>, ImmutableArray&lt;int\>, decimal, decimal, bool\) Constructor

Bounds on the completed sample estimate, not a confidence interval for population utility\.

```csharp
public AuditResult(int Disagreements, System.Collections.Immutable.ImmutableArray<int> Planned, System.Collections.Immutable.ImmutableArray<int> Requested, decimal Lower, decimal Upper, bool Switch);
```

**Parameters**

<a name='CoAgentLib.AuditResult.AuditResult(int,System.Collections.Immutable.ImmutableArray_int_,System.Collections.Immutable.ImmutableArray_int_,decimal,decimal,bool).Disagreements'></a>

`Disagreements` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The number of visits where the models disagree about checking\.

<a name='CoAgentLib.AuditResult.AuditResult(int,System.Collections.Immutable.ImmutableArray_int_,System.Collections.Immutable.ImmutableArray_int_,decimal,decimal,bool).Planned'></a>

`Planned` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

Visit indices selected for labelling\.

<a name='CoAgentLib.AuditResult.AuditResult(int,System.Collections.Immutable.ImmutableArray_int_,System.Collections.Immutable.ImmutableArray_int_,decimal,decimal,bool).Requested'></a>

`Requested` [System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

Visit indices whose labels were requested\.

<a name='CoAgentLib.AuditResult.AuditResult(int,System.Collections.Immutable.ImmutableArray_int_,System.Collections.Immutable.ImmutableArray_int_,decimal,decimal,bool).Lower'></a>

`Lower` [System\.Decimal](https://learn.microsoft.com/en-us/dotnet/api/system.decimal 'System\.Decimal')

The lower bound on the estimated gain per visit\.

<a name='CoAgentLib.AuditResult.AuditResult(int,System.Collections.Immutable.ImmutableArray_int_,System.Collections.Immutable.ImmutableArray_int_,decimal,decimal,bool).Upper'></a>

`Upper` [System\.Decimal](https://learn.microsoft.com/en-us/dotnet/api/system.decimal 'System\.Decimal')

The upper bound on the estimated gain per visit\.

<a name='CoAgentLib.AuditResult.AuditResult(int,System.Collections.Immutable.ImmutableArray_int_,System.Collections.Immutable.ImmutableArray_int_,decimal,decimal,bool).Switch'></a>

`Switch` [System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

Whether the lower bound reaches the minimum gain\.

## Properties

<a name='CoAgentLib.AuditResult.Disagreements'></a>

### AuditResult\.Disagreements Property

The number of visits where the models disagree about checking\.

```csharp
public int Disagreements { get; init; }
```

**Property Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.AuditResult.Lower'></a>

### AuditResult\.Lower Property

The lower bound on the estimated gain per visit\.

```csharp
public decimal Lower { get; init; }
```

**Property Value**

[System\.Decimal](https://learn.microsoft.com/en-us/dotnet/api/system.decimal 'System\.Decimal')

<a name='CoAgentLib.AuditResult.Planned'></a>

### AuditResult\.Planned Property

Visit indices selected for labelling\.

```csharp
public System.Collections.Immutable.ImmutableArray<int> Planned { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.AuditResult.Requested'></a>

### AuditResult\.Requested Property

Visit indices whose labels were requested\.

```csharp
public System.Collections.Immutable.ImmutableArray<int> Requested { get; init; }
```

**Property Value**

[System\.Collections\.Immutable\.ImmutableArray&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.immutable.immutablearray-1 'System\.Collections\.Immutable\.ImmutableArray\`1')

<a name='CoAgentLib.AuditResult.Switch'></a>

### AuditResult\.Switch Property

Whether the lower bound reaches the minimum gain\.

```csharp
public bool Switch { get; init; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.AuditResult.Upper'></a>

### AuditResult\.Upper Property

The upper bound on the estimated gain per visit\.

```csharp
public decimal Upper { get; init; }
```

**Property Value**

[System\.Decimal](https://learn.microsoft.com/en-us/dotnet/api/system.decimal 'System\.Decimal')
