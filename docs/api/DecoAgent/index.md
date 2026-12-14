---
Modified: 2026-12-14
---

[API reference](../index.md)

# CoAgentLib.DeCo

Deliberative coherence for CoMeta models using the CoAgentLib solver.

## Namespaces

<a name='CoAgentLib'></a>

### CoAgentLib Namespace

| Classes | |
| :--- | :--- |
| [DecisionCondition](CoAgentLib.DecisionCondition.md 'CoAgentLib\.DecisionCondition') | Matches a proposition in the specified part of a decision context\. |
| [DeCoCapability](CoAgentLib.DeCoCapability.md 'CoAgentLib\.DeCoCapability') | Provides deliberative coherence for a CoMeta network\. |
| [DeCoDecision](CoAgentLib.DeCoDecision.md 'CoAgentLib\.DeCoDecision') | Reports the settled activation of a goal or action and whether it is accepted\. |
| [DeCoDecisionRunner](CoAgentLib.DeCoDecisionRunner.md 'CoAgentLib\.DeCoDecisionRunner') | Evaluates CoMeta deliberation networks with the DeCo solver\. |
| [DeCoDeliberation](CoAgentLib.DeCoDeliberation.md 'CoAgentLib\.DeCoDeliberation') | Contains solver decisions and the effective priorities evaluated from context\. |
| [DeCoModelManager](CoAgentLib.DeCoModelManager.md 'CoAgentLib\.DeCoModelManager') | Loads and saves CoMeta networks\. |
| [DeCoNetGenerator](CoAgentLib.DeCoNetGenerator.md 'CoAgentLib\.DeCoNetGenerator') | Converts CoMeta deliberation networks to CoLib DeCo networks\. |
| [GoalPriorityCondition](CoAgentLib.GoalPriorityCondition.md 'CoAgentLib\.GoalPriorityCondition') | Specifies a condition for applying a goal priority\. |
| [GoalPriorityConditionResult](CoAgentLib.GoalPriorityConditionResult.md 'CoAgentLib\.GoalPriorityConditionResult') | Reports the actual context value tested by a goal priority condition\. |
| [GoalPriorityEvaluation](CoAgentLib.GoalPriorityEvaluation.md 'CoAgentLib\.GoalPriorityEvaluation') | Reports the priority supplied to the solver and the conditions that determined it\. |
| [GoalPriorityRule](CoAgentLib.GoalPriorityRule.md 'CoAgentLib\.GoalPriorityRule') | Derives the runtime priority of a goal from a conjunction of context conditions\. |
| [TaskEffectCase](CoAgentLib.TaskEffectCase.md 'CoAgentLib\.TaskEffectCase') | Describes an expected effect and the conditions under which it applies\. |
| [TaskEffectConditionResult](CoAgentLib.TaskEffectConditionResult.md 'CoAgentLib\.TaskEffectConditionResult') | Reports the context value tested by a task effect condition\. |
| [TaskEffectEvaluation](CoAgentLib.TaskEffectEvaluation.md 'CoAgentLib\.TaskEffectEvaluation') | Reports a candidate task effect and the context used to evaluate it\. |
| [TaskEffectRule](CoAgentLib.TaskEffectRule.md 'CoAgentLib\.TaskEffectRule') | Associates context\-dependent task effects with an existing action\-to\-goal support link\. |
| [TaskLinkEvaluation](CoAgentLib.TaskLinkEvaluation.md 'CoAgentLib\.TaskLinkEvaluation') | Reports the runtime degree for a link, its selected effect, and the evaluated alternatives\. |
| [TaskTimeEvaluation](CoAgentLib.TaskTimeEvaluation.md 'CoAgentLib\.TaskTimeEvaluation') | Slack is signed\. A negative value means the forecast already misses the deadline\. |
| [TaskTiming](CoAgentLib.TaskTiming.md 'CoAgentLib\.TaskTiming') | One task and its primary goal\. Deadline uses the decision context's simulation clock\. |
| [TaskTimingPolicy](CoAgentLib.TaskTimingPolicy.md 'CoAgentLib\.TaskTimingPolicy') | One\-step scheduling for tasks competing for a single, non\-preemptive execution slot\. |

| Interfaces | |
| :--- | :--- |
| [IDeCoAgent](CoAgentLib.IDeCoAgent.md 'CoAgentLib\.IDeCoAgent') | An agent that exposes deliberative coherence\. |

| Enums | |
| :--- | :--- |
| [DecisionFactSource](CoAgentLib.DecisionFactSource.md 'CoAgentLib\.DecisionFactSource') | Identifies the type of World Model record a condition reads\. |
| [DecisionFactValue](CoAgentLib.DecisionFactValue.md 'CoAgentLib\.DecisionFactValue') | Represents the recorded value of a proposition in a decision context\. |
| [TaskContribution](CoAgentLib.TaskContribution.md 'CoAgentLib\.TaskContribution') | Describes how a task's expected effect contributes to the linked goal\. |
