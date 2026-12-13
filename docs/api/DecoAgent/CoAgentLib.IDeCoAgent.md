---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.DeCo](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# IDeCoAgent Interface

An agent that exposes deliberative coherence\.

```csharp
public interface IDeCoAgent
```

## Properties

<a name='CoAgentLib.IDeCoAgent.DeCo'></a>

### IDeCoAgent\.DeCo Property

Gets the capability used to evaluate the agent's goals and actions\.

```csharp
CoAgentLib.DeCoCapability DeCo { get; }
```

**Property Value**

[DeCoCapability](CoAgentLib.DeCoCapability.md 'CoAgentLib\.DeCoCapability')
