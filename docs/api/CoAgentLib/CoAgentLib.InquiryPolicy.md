---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# InquiryPolicy Class

A conditional recommendation\. A null Check means act on the current record\.
Agreement is the fraction of equally weighted completions that yield the same executable plan\.

```csharp
public sealed record InquiryPolicy : System.IEquatable<CoAgentLib.InquiryPolicy>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → InquiryPolicy

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[InquiryPolicy](CoAgentLib.InquiryPolicy.md 'CoAgentLib\.InquiryPolicy')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.InquiryPolicy.InquiryPolicy(string,double,double,double,CoAgentLib.BinaryCheck,CoAgentLib.InquiryPolicy,CoAgentLib.InquiryPolicy)'></a>

### InquiryPolicy\(string, double, double, double, BinaryCheck, InquiryPolicy, InquiryPolicy\) Constructor

A conditional recommendation\. A null Check means act on the current record\.
Agreement is the fraction of equally weighted completions that yield the same executable plan\.

```csharp
public InquiryPolicy(string? PlanIfStopped, double AgreementIfStopped, double ExpectedAgreement, double ExpectedCost, CoAgentLib.BinaryCheck? Check=null, CoAgentLib.InquiryPolicy? IfTrue=null, CoAgentLib.InquiryPolicy? IfFalse=null);
```

**Parameters**

<a name='CoAgentLib.InquiryPolicy.InquiryPolicy(string,double,double,double,CoAgentLib.BinaryCheck,CoAgentLib.InquiryPolicy,CoAgentLib.InquiryPolicy).PlanIfStopped'></a>

`PlanIfStopped` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The plan selected without further checks, or null to wait\.

<a name='CoAgentLib.InquiryPolicy.InquiryPolicy(string,double,double,double,CoAgentLib.BinaryCheck,CoAgentLib.InquiryPolicy,CoAgentLib.InquiryPolicy).AgreementIfStopped'></a>

`AgreementIfStopped` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The agreement if no further check is made\.

<a name='CoAgentLib.InquiryPolicy.InquiryPolicy(string,double,double,double,CoAgentLib.BinaryCheck,CoAgentLib.InquiryPolicy,CoAgentLib.InquiryPolicy).ExpectedAgreement'></a>

`ExpectedAgreement` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The expected agreement when following this policy\.

<a name='CoAgentLib.InquiryPolicy.InquiryPolicy(string,double,double,double,CoAgentLib.BinaryCheck,CoAgentLib.InquiryPolicy,CoAgentLib.InquiryPolicy).ExpectedCost'></a>

`ExpectedCost` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The expected total cost of the recommended checks\.

<a name='CoAgentLib.InquiryPolicy.InquiryPolicy(string,double,double,double,CoAgentLib.BinaryCheck,CoAgentLib.InquiryPolicy,CoAgentLib.InquiryPolicy).Check'></a>

`Check` [BinaryCheck](CoAgentLib.BinaryCheck.md 'CoAgentLib\.BinaryCheck')

The next recommended check, or null to stop\.

<a name='CoAgentLib.InquiryPolicy.InquiryPolicy(string,double,double,double,CoAgentLib.BinaryCheck,CoAgentLib.InquiryPolicy,CoAgentLib.InquiryPolicy).IfTrue'></a>

`IfTrue` [InquiryPolicy](CoAgentLib.InquiryPolicy.md 'CoAgentLib\.InquiryPolicy')

The policy to follow if the check is true\.

<a name='CoAgentLib.InquiryPolicy.InquiryPolicy(string,double,double,double,CoAgentLib.BinaryCheck,CoAgentLib.InquiryPolicy,CoAgentLib.InquiryPolicy).IfFalse'></a>

`IfFalse` [InquiryPolicy](CoAgentLib.InquiryPolicy.md 'CoAgentLib\.InquiryPolicy')

The policy to follow if the check is false\.

## Properties

<a name='CoAgentLib.InquiryPolicy.AgreementIfStopped'></a>

### InquiryPolicy\.AgreementIfStopped Property

The agreement if no further check is made\.

```csharp
public double AgreementIfStopped { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.InquiryPolicy.Check'></a>

### InquiryPolicy\.Check Property

The next recommended check, or null to stop\.

```csharp
public CoAgentLib.BinaryCheck? Check { get; init; }
```

**Property Value**

[BinaryCheck](CoAgentLib.BinaryCheck.md 'CoAgentLib\.BinaryCheck')

<a name='CoAgentLib.InquiryPolicy.ExpectedAgreement'></a>

### InquiryPolicy\.ExpectedAgreement Property

The expected agreement when following this policy\.

```csharp
public double ExpectedAgreement { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.InquiryPolicy.ExpectedCost'></a>

### InquiryPolicy\.ExpectedCost Property

The expected total cost of the recommended checks\.

```csharp
public double ExpectedCost { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.InquiryPolicy.IfFalse'></a>

### InquiryPolicy\.IfFalse Property

The policy to follow if the check is false\.

```csharp
public CoAgentLib.InquiryPolicy? IfFalse { get; init; }
```

**Property Value**

[InquiryPolicy](CoAgentLib.InquiryPolicy.md 'CoAgentLib\.InquiryPolicy')

<a name='CoAgentLib.InquiryPolicy.IfTrue'></a>

### InquiryPolicy\.IfTrue Property

The policy to follow if the check is true\.

```csharp
public CoAgentLib.InquiryPolicy? IfTrue { get; init; }
```

**Property Value**

[InquiryPolicy](CoAgentLib.InquiryPolicy.md 'CoAgentLib\.InquiryPolicy')

<a name='CoAgentLib.InquiryPolicy.PlanIfStopped'></a>

### InquiryPolicy\.PlanIfStopped Property

The plan selected without further checks, or null to wait\.

```csharp
public string? PlanIfStopped { get; init; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')
