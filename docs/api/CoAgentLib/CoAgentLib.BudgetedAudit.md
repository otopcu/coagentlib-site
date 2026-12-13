---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# BudgetedAudit Class

Compare two approved binary checking policies without seeing the labels before requesting them\.

```csharp
public static class BudgetedAudit
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → BudgetedAudit

## Methods

<a name='CoAgentLib.BudgetedAudit.Compare(System.Collections.Generic.IReadOnlyList_CoAgentLib.AuditCase_,System.Collections.Generic.IReadOnlyList_int_,int,CoAgentLib.AuditPolicy,System.Func_int,bool_,decimal,decimal)'></a>

### BudgetedAudit\.Compare\(IReadOnlyList&lt;AuditCase\>, IReadOnlyList&lt;int\>, int, AuditPolicy, Func&lt;int,bool\>, decimal, decimal\) Method

Estimates the gain of switching to the alternative checking policy within a label budget\.

```csharp
public static CoAgentLib.AuditResult Compare(System.Collections.Generic.IReadOnlyList<CoAgentLib.AuditCase> visits, System.Collections.Generic.IReadOnlyList<int> randomOrder, int budget, CoAgentLib.AuditPolicy policy, System.Func<int,bool> requestLabel, decimal checkCost=0.25m, decimal minimumGain=0.08m);
```

**Parameters**

<a name='CoAgentLib.BudgetedAudit.Compare(System.Collections.Generic.IReadOnlyList_CoAgentLib.AuditCase_,System.Collections.Generic.IReadOnlyList_int_,int,CoAgentLib.AuditPolicy,System.Func_int,bool_,decimal,decimal).visits'></a>

`visits` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[AuditCase](CoAgentLib.AuditCase.md 'CoAgentLib\.AuditCase')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

The recorded predictions and checking decisions\.

<a name='CoAgentLib.BudgetedAudit.Compare(System.Collections.Generic.IReadOnlyList_CoAgentLib.AuditCase_,System.Collections.Generic.IReadOnlyList_int_,int,CoAgentLib.AuditPolicy,System.Func_int,bool_,decimal,decimal).randomOrder'></a>

`randomOrder` [System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')

A permutation of all visit indices that sets the sampling order\.

<a name='CoAgentLib.BudgetedAudit.Compare(System.Collections.Generic.IReadOnlyList_CoAgentLib.AuditCase_,System.Collections.Generic.IReadOnlyList_int_,int,CoAgentLib.AuditPolicy,System.Func_int,bool_,decimal,decimal).budget'></a>

`budget` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The maximum number of labels to request\.

<a name='CoAgentLib.BudgetedAudit.Compare(System.Collections.Generic.IReadOnlyList_CoAgentLib.AuditCase_,System.Collections.Generic.IReadOnlyList_int_,int,CoAgentLib.AuditPolicy,System.Func_int,bool_,decimal,decimal).policy'></a>

`policy` [AuditPolicy](CoAgentLib.AuditPolicy.md 'CoAgentLib\.AuditPolicy')

The sampling policy\.

<a name='CoAgentLib.BudgetedAudit.Compare(System.Collections.Generic.IReadOnlyList_CoAgentLib.AuditCase_,System.Collections.Generic.IReadOnlyList_int_,int,CoAgentLib.AuditPolicy,System.Func_int,bool_,decimal,decimal).requestLabel'></a>

`requestLabel` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

Returns the true label for a visit index\.

<a name='CoAgentLib.BudgetedAudit.Compare(System.Collections.Generic.IReadOnlyList_CoAgentLib.AuditCase_,System.Collections.Generic.IReadOnlyList_int_,int,CoAgentLib.AuditPolicy,System.Func_int,bool_,decimal,decimal).checkCost'></a>

`checkCost` [System\.Decimal](https://learn.microsoft.com/en-us/dotnet/api/system.decimal 'System\.Decimal')

The cost of one check, from 0 to 1\.

<a name='CoAgentLib.BudgetedAudit.Compare(System.Collections.Generic.IReadOnlyList_CoAgentLib.AuditCase_,System.Collections.Generic.IReadOnlyList_int_,int,CoAgentLib.AuditPolicy,System.Func_int,bool_,decimal,decimal).minimumGain'></a>

`minimumGain` [System\.Decimal](https://learn.microsoft.com/en-us/dotnet/api/system.decimal 'System\.Decimal')

The gain required to switch, above 0 and at most 1\.

**Returns**

[AuditResult](CoAgentLib.AuditResult.md 'CoAgentLib\.AuditResult')<br>
The sampled visits, the gain bounds and the switching decision\.
