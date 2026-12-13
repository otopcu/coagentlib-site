---
Modified: 2026-12-14
---

[API reference](../index.md)

# CoAgentLib.Cognition

Compose all seven coherence types, revise models, replay decisions and learn from verified episodes.

## Namespaces

<a name='CoherenceFramework.CoMeta'></a>

### CoherenceFramework\.CoMeta Namespace

| Classes | |
| :--- | :--- |
| [AnCoNetworkRunner](CoherenceFramework.CoMeta.AnCoNetworkRunner.md 'CoherenceFramework\.CoMeta\.AnCoNetworkRunner') | Maps directed case relations onto entities\. Bindings use stable CoMeta unit IDs\. |
| [AppraisedGoal](CoherenceFramework.CoMeta.AppraisedGoal.md 'CoherenceFramework\.CoMeta\.AppraisedGoal') | A DeCo goal priority before and after appraisal\. |
| [CoCoNetworkInputs](CoherenceFramework.CoMeta.CoCoNetworkInputs.md 'CoherenceFramework\.CoMeta\.CoCoNetworkInputs') | The classifier inputs read from a CoCo network\. |
| [CoCoNetworkRunner](CoherenceFramework.CoMeta.CoCoNetworkRunner.md 'CoherenceFramework\.CoMeta\.CoCoNetworkRunner') | Evaluates one entity's attributes and concept relations using the authored threshold\. |
| [CognitiveMemory](CoherenceFramework.CoMeta.CognitiveMemory.md 'CoherenceFramework\.CoMeta\.CognitiveMemory') | Bounded, agent\-owned history\. Restoring it never rehydrates live observations or operations\. |
| [ComposedAgent](CoherenceFramework.CoMeta.ComposedAgent.md 'CoherenceFramework\.CoMeta\.ComposedAgent') | An agent composed from a DeCo policy and up to six typed reasoning inputs\. |
| [CompositionStep](CoherenceFramework.CoMeta.CompositionStep.md 'CoherenceFramework\.CoMeta\.CompositionStep') | The result of one composed input in a decision\. |
| [EmCoDeCoComparison](CoherenceFramework.CoMeta.EmCoDeCoComparison.md 'CoherenceFramework\.CoMeta\.EmCoDeCoComparison') | DeCo results with and without the appraised goal priorities\. |
| [EmCoDeCoRunner](CoherenceFramework.CoMeta.EmCoDeCoRunner.md 'CoherenceFramework\.CoMeta\.EmCoDeCoRunner') | Evaluates the same DeCo decision before and after supplying EmCo's computed goal priorities\. |
| [EmCoEvaluation](CoherenceFramework.CoMeta.EmCoEvaluation.md 'CoherenceFramework\.CoMeta\.EmCoEvaluation') | The result of an EmCo evaluation\. |
| [EmCoNetworkRunner](CoherenceFramework.CoMeta.EmCoNetworkRunner.md 'CoherenceFramework\.CoMeta\.EmCoNetworkRunner') | Returns valences by unit ID and suggested priorities by goal ID without changing the model\. |
| [Episode](CoherenceFramework.CoMeta.Episode.md 'CoherenceFramework\.CoMeta\.Episode') | The original inputs and model identity stay attached to delayed feedback\. |
| [ExplanationScore](CoherenceFramework.CoMeta.ExplanationScore.md 'CoherenceFramework\.CoMeta\.ExplanationScore') | The score of an ExCo hypothesis\. |
| [GoalEffect](CoherenceFramework.CoMeta.GoalEffect.md 'CoherenceFramework\.CoMeta\.GoalEffect') | An observed effect of an execution on a goal\. |
| [GoalProgress](CoherenceFramework.CoMeta.GoalProgress.md 'CoherenceFramework\.CoMeta\.GoalProgress') | The latest observed progress toward a goal\. |
| [ReasoningDecision](CoherenceFramework.CoMeta.ReasoningDecision.md 'CoherenceFramework\.CoMeta\.ReasoningDecision') | Decision\-local results\. A prior explanation or deduction never becomes its own input\. |
| [ReconfigurableReasoningAgent](CoherenceFramework.CoMeta.ReconfigurableReasoningAgent.md 'CoherenceFramework\.CoMeta\.ReconfigurableReasoningAgent') | Combines replaceable ExCo explanations and DdCo proofs with a bound DeCo policy\. |
| [ReplayResult](CoherenceFramework.CoMeta.ReplayResult.md 'CoherenceFramework\.CoMeta\.ReplayResult') | The plans selected when one verified episode is replayed\. |
| [RevisionReview](CoherenceFramework.CoMeta.RevisionReview.md 'CoherenceFramework\.CoMeta\.RevisionReview') | A comparison of a proposed composition with the installed one\. |
| [VerifiedChoice](CoherenceFramework.CoMeta.VerifiedChoice.md 'CoherenceFramework\.CoMeta\.VerifiedChoice') | An independent reference for the correct plan choice\. |

| Interfaces | |
| :--- | :--- |
| [ITrackedPlan](CoherenceFramework.CoMeta.ITrackedPlan.md 'CoherenceFramework\.CoMeta\.ITrackedPlan') | Optional contract for plans that remain active between simulation steps\. |

| Enums | |
| :--- | :--- |
| [ExecutionStatus](CoherenceFramework.CoMeta.ExecutionStatus.md 'CoherenceFramework\.CoMeta\.ExecutionStatus') | The status of a plan execution\. |
