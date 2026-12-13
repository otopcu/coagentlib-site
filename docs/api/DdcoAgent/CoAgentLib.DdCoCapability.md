---
Modified: 2026-12-14
---

[API reference](../index.md) / [DdcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# DdCoCapability Class

Assesses deductive coherence over authored propositions and deductions\.

```csharp
public sealed class DdCoCapability
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → DdCoCapability

## Methods

<a name='CoAgentLib.DdCoCapability.Assess(CoAgentLib.DdCoModel,System.Collections.Generic.IReadOnlyDictionary_string,double_)'></a>

### DdCoCapability\.Assess\(DdCoModel, IReadOnlyDictionary&lt;string,double\>\) Method

Evaluates the signed constraints and independent input in a fresh coherence network\.

```csharp
public System.Collections.Generic.IReadOnlyList<CoAgentLib.DdCoAssessment> Assess(CoAgentLib.DdCoModel model, System.Collections.Generic.IReadOnlyDictionary<string,double> independentSupport);
```

**Parameters**

<a name='CoAgentLib.DdCoCapability.Assess(CoAgentLib.DdCoModel,System.Collections.Generic.IReadOnlyDictionary_string,double_).model'></a>

`model` [DdCoModel](CoAgentLib.DdCoModel.md 'CoAgentLib\.DdCoModel')

The propositions, deductions, contradictions, and acceptance threshold\.

<a name='CoAgentLib.DdCoCapability.Assess(CoAgentLib.DdCoModel,System.Collections.Generic.IReadOnlyDictionary_string,double_).independentSupport'></a>

`independentSupport` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

Signed input by proposition ID, from minus one for opposition to one for support\. Omitted IDs receive zero input\.

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[DdCoAssessment](CoAgentLib.DdCoAssessment.md 'CoAgentLib\.DdCoAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')<br>
The assessments in the model's proposition order\.

## Remarks
The caller supplies valid deductions\. Activation expresses coherence across the model\.
