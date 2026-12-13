---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DecisionInquiry Class

Chooses evidence by the decisions it could change, including checks useful only together\.

```csharp
public static class DecisionInquiry
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DecisionInquiry

## Fields

<a name='CoAgentLib.DecisionInquiry.MaxQuestions'></a>

### DecisionInquiry\.MaxQuestions Field

The maximum number of unresolved checks in one inquiry\.

```csharp
public const int MaxQuestions = 6;
```

**Field Value**

[System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

## Methods

<a name='CoAgentLib.DecisionInquiry.Plan(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.BinaryCheck_,int,System.Func_CoAgentLib.DecisionContext,string_)'></a>

### DecisionInquiry\.Plan\(DecisionContext, IEnumerable&lt;BinaryCheck\>, int, Func&lt;DecisionContext,string\>\) Method

Maximize agreement with the same policy under complete information\.
Break ties by lower expected cost and then ordinal check ID\. The selector must be pure\.
Unobserved binary outcomes are independent and equally likely in this calculation\.

```csharp
public static CoAgentLib.InquiryPolicy Plan(CoAgentLib.DecisionContext context, System.Collections.Generic.IEnumerable<CoAgentLib.BinaryCheck> checks, int budget, System.Func<CoAgentLib.DecisionContext,string?> select);
```

**Parameters**

<a name='CoAgentLib.DecisionInquiry.Plan(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.BinaryCheck_,int,System.Func_CoAgentLib.DecisionContext,string_).context'></a>

`context` [DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')

<a name='CoAgentLib.DecisionInquiry.Plan(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.BinaryCheck_,int,System.Func_CoAgentLib.DecisionContext,string_).checks'></a>

`checks` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[BinaryCheck](CoAgentLib.BinaryCheck.md 'CoAgentLib\.BinaryCheck')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')

<a name='CoAgentLib.DecisionInquiry.Plan(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.BinaryCheck_,int,System.Func_CoAgentLib.DecisionContext,string_).budget'></a>

`budget` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.DecisionInquiry.Plan(CoAgentLib.DecisionContext,System.Collections.Generic.IEnumerable_CoAgentLib.BinaryCheck_,int,System.Func_CoAgentLib.DecisionContext,string_).select'></a>

`select` [System\.Func&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[DecisionContext](../Agent/CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext')[,](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.func-2 'System\.Func\`2')

**Returns**

[InquiryPolicy](CoAgentLib.InquiryPolicy.md 'CoAgentLib\.InquiryPolicy')
