---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.CBML](index.md 'index') / [CoherenceFramework\.CbmlAgent](index.md#CoherenceFramework.CbmlAgent 'CoherenceFramework\.CbmlAgent')

# CbmlAgent Class

A coherence agent with C\-BML Light import\.

```csharp
public abstract class CbmlAgent : CoAgentLib.CoAgent, CoherenceFramework.CbmlAgent.ICbmlAgent
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged') → [ViewModelBase](../Agent/CoAgentLib.Helpers.ViewModelBase.md 'CoAgentLib\.Helpers\.ViewModelBase') → [Agent](../Agent/CoAgentLib.Agent.md 'CoAgentLib\.Agent') → [CoAgent](../CoAgentLib/CoAgentLib.CoAgent.md 'CoAgentLib\.CoAgent') → CbmlAgent

Implements [ICbmlAgent](CoherenceFramework.CbmlAgent.ICbmlAgent.md 'CoherenceFramework\.CbmlAgent\.ICbmlAgent')

## Properties

<a name='CoherenceFramework.CbmlAgent.CbmlAgent.Cbml'></a>

### CbmlAgent\.Cbml Property

Gets the C\-BML Light import capability\.

```csharp
public CoherenceFramework.CbmlAgent.CbmlCapability Cbml { get; }
```

Implements [Cbml](CoherenceFramework.CbmlAgent.ICbmlAgent.md#CoherenceFramework.CbmlAgent.ICbmlAgent.Cbml 'CoherenceFramework\.CbmlAgent\.ICbmlAgent\.Cbml')

**Property Value**

[CbmlCapability](CoherenceFramework.CbmlAgent.CbmlCapability.md 'CoherenceFramework\.CbmlAgent\.CbmlCapability')
