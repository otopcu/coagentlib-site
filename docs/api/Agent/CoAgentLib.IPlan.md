---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# IPlan Interface

Represents an executable plan that can be registered on an agent\.

```csharp
public interface IPlan
```

## Properties

<a name='CoAgentLib.IPlan.IsEnabled'></a>

### IPlan\.IsEnabled Property

Gets or sets whether the plan is eligible for execution\.

```csharp
bool IsEnabled { get; set; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.IPlan.Name'></a>

### IPlan\.Name Property

Gets or sets the plan name, which is expected to be unique within the owning agent\.

```csharp
string Name { get; set; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoAgentLib.IPlan.Execute()'></a>

### IPlan\.Execute\(\) Method

Executes the plan's application\-defined behavior\.

```csharp
bool Execute();
```

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
A Boolean outcome whose meaning is defined by the plan implementation\.

## Remarks
Direct callers check [IsEnabled](CoAgentLib.IPlan.md#CoAgentLib.IPlan.IsEnabled 'CoAgentLib\.IPlan\.IsEnabled') before invoking the plan\. Callers that use the result
interpret it according to the plan's documented contract\. [ExecuteActivePlans\(\)](CoAgentLib.Agent.md#CoAgentLib.Agent.ExecuteActivePlans() 'CoAgentLib\.Agent\.ExecuteActivePlans\(\)') discards it\.
