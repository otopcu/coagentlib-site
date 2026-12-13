---
Modified: 2026-12-14
---

[API reference](../index.md) / [AncoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# IAnCoAgent Interface

An agent that exposes analogical coherence\.

```csharp
public interface IAnCoAgent
```

## Properties

<a name='CoAgentLib.IAnCoAgent.AnCo'></a>

### IAnCoAgent\.AnCo Property

Gets the capability used to map prior cases onto the current situation\.

```csharp
CoAgentLib.AnCoCapability AnCo { get; }
```

**Property Value**

[AnCoCapability](CoAgentLib.AnCoCapability.md 'CoAgentLib\.AnCoCapability')
