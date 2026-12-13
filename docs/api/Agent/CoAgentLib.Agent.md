---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# Agent Class

Base agent with application\-defined behavior, plans, sensors, and actuators\.

```csharp
public abstract class Agent : CoAgentLib.Helpers.ViewModelBase
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → [ViewModelBase](CoAgentLib.Helpers.ViewModelBase.md 'CoAgentLib\.Helpers\.ViewModelBase') → Agent

## Constructors

<a name='CoAgentLib.Agent.Agent()'></a>

### Agent\(\) Constructor

Initializes an agent with empty plan, sensor, and actuator collections\.

```csharp
protected Agent();
```

## Properties

<a name='CoAgentLib.Agent.Actuators'></a>

### Agent\.Actuators Property

Gets or sets the actuators available to the agent's behavior\.

```csharp
public System.Collections.Generic.List<CoAgentLib.IActuator> Actuators { get; set; }
```

**Property Value**

[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[IActuator](CoAgentLib.IActuator.md 'CoAgentLib\.IActuator')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')

<a name='CoAgentLib.Agent.Plans'></a>

### Agent\.Plans Property

Gets or sets the plans registered on the agent, indexed by application\-defined identifiers\.

```csharp
public System.Collections.Generic.Dictionary<string,CoAgentLib.IPlan> Plans { get; set; }
```

**Property Value**

[System\.Collections\.Generic\.Dictionary&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')[,](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')[IPlan](CoAgentLib.IPlan.md 'CoAgentLib\.IPlan')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2 'System\.Collections\.Generic\.Dictionary\`2')

<a name='CoAgentLib.Agent.Sensors'></a>

### Agent\.Sensors Property

Gets or sets the sensors available to the agent's behavior\.

```csharp
public System.Collections.Generic.List<CoAgentLib.ISensor> Sensors { get; set; }
```

**Property Value**

[System\.Collections\.Generic\.List&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')[ISensor](CoAgentLib.ISensor.md 'CoAgentLib\.ISensor')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1 'System\.Collections\.Generic\.List\`1')

<a name='CoAgentLib.Agent.World'></a>

### Agent\.World Property

Gets or sets the external environment in which the agent operates\.

```csharp
public CoAgentLib.Envi? World { get; set; }
```

**Property Value**

[Envi](CoAgentLib.Envi.md 'CoAgentLib\.Envi')

<a name='CoAgentLib.Agent.WorldModel'></a>

### Agent\.WorldModel Property

Gets this agent's internal representation of its situation\.

```csharp
public CoAgentLib.WorldModel WorldModel { get; }
```

**Property Value**

[WorldModel](CoAgentLib.WorldModel.md 'CoAgentLib\.WorldModel')

## Remarks
Derived agents can use it to record percepts, observations, and beliefs\.

## Methods

<a name='CoAgentLib.Agent.ExecuteActivePlans()'></a>

### Agent\.ExecuteActivePlans\(\) Method

Invokes each enabled registered plan once\.

```csharp
public virtual void ExecuteActivePlans();
```

## Remarks
The default skips disabled entries and continues after either Boolean result\.
Override this method to handle results or choose an execution order\.

<a name='CoAgentLib.Agent.Run(CoAgentLib.Envi)'></a>

### Agent\.Run\(Envi\) Method

Runs the agent's application\-defined behavior in the supplied environment\.

```csharp
public abstract void Run(CoAgentLib.Envi world);
```

**Parameters**

<a name='CoAgentLib.Agent.Run(CoAgentLib.Envi).world'></a>

`world` [Envi](CoAgentLib.Envi.md 'CoAgentLib\.Envi')

The external environment in which the agent operates\.
