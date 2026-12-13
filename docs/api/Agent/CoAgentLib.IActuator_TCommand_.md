---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# IActuator&lt;TCommand\> Interface

Applies a typed command to the agent's external environment\.

```csharp
public interface IActuator<in TCommand> : CoAgentLib.IActuator
```

**Type parameters**

<a name='CoAgentLib.IActuator_TCommand_.TCommand'></a>

`TCommand`

The type of command accepted by the actuator\.

Implements [IActuator](CoAgentLib.IActuator.md 'CoAgentLib\.IActuator')

## Methods

<a name='CoAgentLib.IActuator_TCommand_.Apply(TCommand)'></a>

### IActuator&lt;TCommand\>\.Apply\(TCommand\) Method

Applies the specified command to the environment\.

```csharp
void Apply(TCommand command);
```

**Parameters**

<a name='CoAgentLib.IActuator_TCommand_.Apply(TCommand).command'></a>

`command` [TCommand](CoAgentLib.IActuator_TCommand_.md#CoAgentLib.IActuator_TCommand_.TCommand 'CoAgentLib\.IActuator&lt;TCommand\>\.TCommand')

The command to execute\.
