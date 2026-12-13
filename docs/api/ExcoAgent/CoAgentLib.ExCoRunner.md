---
Modified: 2026-12-14
---

[API reference](../index.md) / [ExcoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# ExCoRunner Class

Evaluates explanatory coherence models\.

```csharp
public static class ExCoRunner
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ExCoRunner

## Methods

<a name='CoAgentLib.ExCoRunner.Run(CoAgentLib.ExCoModel,System.Collections.Generic.IReadOnlyDictionary_string,double_)'></a>

### ExCoRunner\.Run\(ExCoModel, IReadOnlyDictionary&lt;string,double\>\) Method

Assesses propositions using current observations with input strengths in \[0, 1\]\.

```csharp
public static System.Collections.Generic.IReadOnlyList<CoAgentLib.ExCoAssessment> Run(CoAgentLib.ExCoModel model, System.Collections.Generic.IReadOnlyDictionary<string,double> observations);
```

**Parameters**

<a name='CoAgentLib.ExCoRunner.Run(CoAgentLib.ExCoModel,System.Collections.Generic.IReadOnlyDictionary_string,double_).model'></a>

`model` [ExCoModel](CoAgentLib.ExCoModel.md 'CoAgentLib\.ExCoModel')

<a name='CoAgentLib.ExCoRunner.Run(CoAgentLib.ExCoModel,System.Collections.Generic.IReadOnlyDictionary_string,double_).observations'></a>

`observations` [System\.Collections\.Generic\.IReadOnlyDictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlydictionary-2 'System\.Collections\.Generic\.IReadOnlyDictionary\`2')

**Returns**

[System\.Collections\.Generic\.IReadOnlyList&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')[ExCoAssessment](CoAgentLib.ExCoAssessment.md 'CoAgentLib\.ExCoAssessment')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ireadonlylist-1 'System\.Collections\.Generic\.IReadOnlyList\`1')
