---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.HLA](index.md 'index') / [CoherenceFramework\.HlaAgent](index.md#CoherenceFramework.HlaAgent 'CoherenceFramework\.HlaAgent')

# IHlaAgent Interface

An agent that exposes HLA services\.

```csharp
public interface IHlaAgent
```

Derived<br>
↳ [HlaAgent](CoherenceFramework.HlaAgent.HlaAgent.md 'CoherenceFramework\.HlaAgent\.HlaAgent')

## Properties

<a name='CoherenceFramework.HlaAgent.IHlaAgent.Hla'></a>

### IHlaAgent\.Hla Property

Gets the capability used to access HLA services\.

```csharp
CoherenceFramework.HlaAgent.HlaCapability Hla { get; }
```

**Property Value**

[HlaCapability](CoherenceFramework.HlaAgent.HlaCapability.md 'CoherenceFramework\.HlaAgent\.HlaCapability')
