---
Modified: 2026-12-14
---

[API reference](../index.md)

# CoAgentLib.Agent

Base agent, plan contracts, and World Model for CoAgentLib.

## Namespaces

<a name='CoAgentLib'></a>

### CoAgentLib Namespace

| Classes | |
| :--- | :--- |
| [Agent](CoAgentLib.Agent.md 'CoAgentLib\.Agent') | Base agent with application\-defined behavior, plans, sensors, and actuators\. |
| [Belief](CoAgentLib.Belief.md 'CoAgentLib\.Belief') | Records the agent's current acceptance of a proposition or its negation\. |
| [DecisionContext](CoAgentLib.DecisionContext.md 'CoAgentLib\.DecisionContext') | A read\-only view of the agent's observations, beliefs, and task applicability for one decision\. |
| [Envi](CoAgentLib.Envi.md 'CoAgentLib\.Envi') | Represents the application\-defined external environment in which an agent operates\. |
| [Observation](CoAgentLib.Observation.md 'CoAgentLib\.Observation') | Records a proposition and the value supported by percepts or another observation source\. |
| [Percept](CoAgentLib.Percept.md 'CoAgentLib\.Percept') | Represents an interpreted or fused set of sensor readings\. |
| [Plan](CoAgentLib.Plan.md 'CoAgentLib\.Plan') | Placeholder type for a plan\. It defines no members\. |
| [PlanApplicability](CoAgentLib.PlanApplicability.md 'CoAgentLib\.PlanApplicability') | Records applicable, failed, or unresolved preconditions and their grounds\. |
| [Proposition](CoAgentLib.Proposition.md 'CoAgentLib\.Proposition') | Represents a claim about the world that the agent can observe or assess\. |
| [PropositionAssessment](CoAgentLib.PropositionAssessment.md 'CoAgentLib\.PropositionAssessment') | Records a model's assessment of a proposition at a decision time\. |
| [SensorReading&lt;TMeasurement&gt;](CoAgentLib.SensorReading_TMeasurement_.md 'CoAgentLib\.SensorReading&lt;TMeasurement\>') | A measurement received from a sensor\. |
| [WorldModel](CoAgentLib.WorldModel.md 'CoAgentLib\.WorldModel') | Stores an agent's perception history, current observations, and current beliefs\. |

| Interfaces | |
| :--- | :--- |
| [IActuator](CoAgentLib.IActuator.md 'CoAgentLib\.IActuator') | Identifies an actuator available to an agent\. |
| [IActuator&lt;TCommand&gt;](CoAgentLib.IActuator_TCommand_.md 'CoAgentLib\.IActuator&lt;TCommand\>') | Applies a typed command to the agent's external environment\. |
| [IPlan](CoAgentLib.IPlan.md 'CoAgentLib\.IPlan') | Represents an executable plan that can be registered on an agent\. |
| [ISensor](CoAgentLib.ISensor.md 'CoAgentLib\.ISensor') | Identifies a sensor available to an agent\. |
| [ISensor&lt;TMeasurement&gt;](CoAgentLib.ISensor_TMeasurement_.md 'CoAgentLib\.ISensor&lt;TMeasurement\>') | Provides measurements that the agent can interpret or combine into percepts\. |

| Enums | |
| :--- | :--- |
| [PlanApplicabilityStatus](CoAgentLib.PlanApplicabilityStatus.md 'CoAgentLib\.PlanApplicabilityStatus') | Describes the state of a task's required preconditions\. |

<a name='CoAgentLib.Helpers'></a>

### CoAgentLib\.Helpers Namespace

| Classes | |
| :--- | :--- |
| [ViewModelBase](CoAgentLib.Helpers.ViewModelBase.md 'CoAgentLib\.Helpers\.ViewModelBase') | Base class for view models with property change notification and disposal\. |
