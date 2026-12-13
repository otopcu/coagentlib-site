---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PersistenceMemory Class

Learn one\-step continuation rates for the initial supported run of each recorded episode\.

```csharp
public sealed class PersistenceMemory
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PersistenceMemory

## Methods

<a name='CoAgentLib.PersistenceMemory.Estimate(string,int)'></a>

### PersistenceMemory\.Estimate\(string, int\) Method

A uniform beta prior gives equal odds when there are no observations at this age\.

```csharp
public CoAgentLib.PersistenceEstimate Estimate(string context, int age);
```

**Parameters**

<a name='CoAgentLib.PersistenceMemory.Estimate(string,int).context'></a>

`context` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.PersistenceMemory.Estimate(string,int).age'></a>

`age` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

**Returns**

[PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate')

<a name='CoAgentLib.PersistenceMemory.Record(string,string,System.Collections.Generic.IEnumerable_bool_)'></a>

### PersistenceMemory\.Record\(string, string, IEnumerable&lt;bool\>\) Method

The final observed window has no successor\. A run still in progress there is censored\.

```csharp
public void Record(string episode, string context, System.Collections.Generic.IEnumerable<bool> support);
```

**Parameters**

<a name='CoAgentLib.PersistenceMemory.Record(string,string,System.Collections.Generic.IEnumerable_bool_).episode'></a>

`episode` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.PersistenceMemory.Record(string,string,System.Collections.Generic.IEnumerable_bool_).context'></a>

`context` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.PersistenceMemory.Record(string,string,System.Collections.Generic.IEnumerable_bool_).support'></a>

`support` [System\.Collections\.Generic\.IEnumerable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1 'System\.Collections\.Generic\.IEnumerable\`1')
