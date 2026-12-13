---
Modified: 2026-12-14
---

[API reference](../index.md)

# CoAgentLib.Runtime

Coherence-Driven Agent Development Library

## Namespaces

<a name='CoAgentLib'></a>

### CoAgentLib Namespace

| Classes | |
| :--- | :--- |
| [ActivePerception](CoAgentLib.ActivePerception.md 'CoAgentLib\.ActivePerception') | Selects a measurement using the agent's current uncertainty and remaining observation budget\. |
| [AuditResult](CoAgentLib.AuditResult.md 'CoAgentLib\.AuditResult') | Bounds on the completed sample estimate, not a confidence interval for population utility\. |
| [BinaryCheck](CoAgentLib.BinaryCheck.md 'CoAgentLib\.BinaryCheck') | A measurement of one currently unresolved proposition, with a positive acquisition cost\. |
| [BinaryExperience](CoAgentLib.BinaryExperience.md 'CoAgentLib\.BinaryExperience') | An observation recorded before the external outcome becomes known\. |
| [BoundAction](CoAgentLib.BoundAction.md 'CoAgentLib\.BoundAction') | A scored model action and its binding to the host's executable plan registry\. |
| [BudgetedAudit](CoAgentLib.BudgetedAudit.md 'CoAgentLib\.BudgetedAudit') | Compare two approved binary checking policies without seeing the labels before requesting them\. |
| [CDistanceCalculator](CoAgentLib.CDistanceCalculator.md 'CoAgentLib\.CDistanceCalculator') | Surface distances in meters between positions given in decimal degrees\. |
| [CoAgent](CoAgentLib.CoAgent.md 'CoAgentLib\.CoAgent') | Base for cognitive agents that compose the capabilities their behavior requires\. |
| [CoAgentVersion](CoAgentLib.CoAgentVersion.md 'CoAgentLib\.CoAgentVersion') | Reports the loaded CoAgentLib runtime, independent of the host application's version\. |
| [CogAgent](CoAgentLib.CogAgent.md 'CoAgentLib\.CogAgent') | Compatibility base for agents built against the original cognitive agent API\. |
| [DecisionInquiry](CoAgentLib.DecisionInquiry.md 'CoAgentLib\.DecisionInquiry') | Chooses evidence by the decisions it could change, including checks useful only together\. |
| [ErrorPattern](CoAgentLib.ErrorPattern.md 'CoAgentLib\.ErrorPattern') | A candidate conjunction discovered in labelled experiences\. |
| [ExperienceMemory](CoAgentLib.ExperienceMemory.md 'CoAgentLib\.ExperienceMemory') | Session\-local experience memory\. Supply independent outcomes once, possibly out of order\. |
| [ExperienceWindows](CoAgentLib.ExperienceWindows.md 'CoAgentLib\.ExperienceWindows') | Match delayed audit replies to the model that actually produced each prediction\.             Close even an unaudited window with an empty reply\. Indices within a window start at zero\. |
| [GeographicConverter](CoAgentLib.GeographicConverter.md 'CoAgentLib\.GeographicConverter') | Legacy entry points for geographic, Earth\-centered and map coordinates\. |
| [GeoLib](CoAgentLib.GeoLib.md 'CoAgentLib\.GeoLib') | Bearing, distance unit and angle conversions\. |
| [GeoUTMConverter](CoAgentLib.GeoUTMConverter.md 'CoAgentLib\.GeoUTMConverter') | Converts WGS84 degrees to and from regular six\-degree UTM zones\. |
| [InquiryPolicy](CoAgentLib.InquiryPolicy.md 'CoAgentLib\.InquiryPolicy') | A conditional recommendation\. A null Check means act on the current record\.             Agreement is the fraction of equally weighted completions that yield the same executable plan\. |
| [ModelDecision](CoAgentLib.ModelDecision.md 'CoAgentLib\.ModelDecision') | The eligible actions in selection order for one decision, independent of future model edits\. |
| [MonitoringResult](CoAgentLib.MonitoringResult.md 'CoAgentLib\.MonitoringResult') | The scores and update of a completed monitoring block\. |
| [ObservationOption](CoAgentLib.ObservationOption.md 'CoAgentLib\.ObservationOption') | An available observation, its cost and the questions its readings could resolve\. |
| [PersistenceAlarm](CoAgentLib.PersistenceAlarm.md 'CoAgentLib\.PersistenceAlarm') | One large loss or, optionally, two successive elevated losses under the same estimate\. |
| [PersistenceForecast](CoAgentLib.PersistenceForecast.md 'CoAgentLib\.PersistenceForecast') | Forecast issued before the next verified continuation is available\. |
| [PersistenceMemory](CoAgentLib.PersistenceMemory.md 'CoAgentLib\.PersistenceMemory') | Learn one\-step continuation rates for the initial supported run of each recorded episode\. |
| [PersistenceMonitor](CoAgentLib.PersistenceMonitor.md 'CoAgentLib\.PersistenceMonitor') | Monitor one context's first\-window forecast in disjoint batches of four episodes\.             Fitting and evaluating a replacement always use separate batches\. |
| [PlanExpectation](CoAgentLib.PlanExpectation.md 'CoAgentLib\.PlanExpectation') | A predicted measurement at the end of a plan's observation window\. |
| [PlanOutcomeAssessment](CoAgentLib.PlanOutcomeAssessment.md 'CoAgentLib\.PlanOutcomeAssessment') | A completed check and the measurement used to decide it, if available\. |
| [ReconfigurableDeCoAgent](CoAgentLib.ReconfigurableDeCoAgent.md 'CoAgentLib\.ReconfigurableDeCoAgent') | Runs a replaceable DeCo policy over plans supplied by the application\. |
| [ReconfigurableDeCoAgent\.ModelIds](CoAgentLib.ReconfigurableDeCoAgent.ModelIds.md 'CoAgentLib\.ReconfigurableDeCoAgent\.ModelIds') | The IDs that other capabilities can bind to\. |
| [ReconfigurableDeCoAgent\.Policy](CoAgentLib.ReconfigurableDeCoAgent.Policy.md 'CoAgentLib\.ReconfigurableDeCoAgent\.Policy') | A validated DeCo model with its plan bindings\. |
| [RouteCalculator](CoAgentLib.RouteCalculator.md 'CoAgentLib\.RouteCalculator') | Computes bearings between geographic positions\. |
| [TaskExecutive](CoAgentLib.TaskExecutive.md 'CoAgentLib\.TaskExecutive') | Starts selected plans and reports completion to the agent's decision cycle\. |

| Structs | |
| :--- | :--- |
| [AuditCase](CoAgentLib.AuditCase.md 'CoAgentLib\.AuditCase') | Observable prediction and the two models' decisions to obtain a perfect check\. |
| [Datum](CoAgentLib.Datum.md 'CoAgentLib\.Datum') | Ellipsoid with translations in meters, rotations in radians and fractional scale change\. |
| [Ellipsoid](CoAgentLib.Ellipsoid.md 'CoAgentLib\.Ellipsoid') | Axes in meters and squared first and second eccentricities\. |
| [PersistenceEstimate](CoAgentLib.PersistenceEstimate.md 'CoAgentLib\.PersistenceEstimate') | Observed transitions after a specified run of consecutive supporting windows\. |
| [ReliabilityCounts](CoAgentLib.ReliabilityCounts.md 'CoAgentLib\.ReliabilityCounts') | Evidence counts for the correctness of a binary prediction, with a uniform prior\. |

| Enums | |
| :--- | :--- |
| [AuditPolicy](CoAgentLib.AuditPolicy.md 'CoAgentLib\.AuditPolicy') | How an audit spends its label budget\. |
| [GeoUTMConverter\.Hemisphere](CoAgentLib.GeoUTMConverter.Hemisphere.md 'CoAgentLib\.GeoUTMConverter\.Hemisphere') | The hemisphere of a UTM position\. |
| [MonitoringEvent](CoAgentLib.MonitoringEvent.md 'CoAgentLib\.MonitoringEvent') | The outcome of a completed monitoring block\. |
| [MonitoringPolicy](CoAgentLib.MonitoringPolicy.md 'CoAgentLib\.MonitoringPolicy') | How a monitor updates its installed estimate\. |
| [PlanOutcome](CoAgentLib.PlanOutcome.md 'CoAgentLib\.PlanOutcome') | Observed result of an executed plan, independent of its execution status\. |

<a name='CoAgentLib.Communication'></a>

### CoAgentLib\.Communication Namespace

| Classes | |
| :--- | :--- |
| [CoherenceDrivenCommunication](CoAgentLib.Communication.CoherenceDrivenCommunication.md 'CoAgentLib\.Communication\.CoherenceDrivenCommunication') | One decision's sequential query budget\. Use on the same loop as the conversation manager\. |
| [CollaborativeDecisionMaking](CoAgentLib.Communication.CollaborativeDecisionMaking.md 'CoAgentLib\.Communication\.CollaborativeDecisionMaking') | One coordinator, one batch, at most one task per participant and one participant per task\.             Use on the conversation manager's serial agent loop\. |
| [CommunicationCapability&lt;TMessage&gt;](CoAgentLib.Communication.CommunicationCapability_TMessage_.md 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>') | A single agent address and a bounded FIFO shared by transport callbacks and the agent loop\. |
| [Conversation](CoAgentLib.Communication.Conversation.md 'CoAgentLib\.Communication\.Conversation') | An immutable view of one endpoint's conversation\. |
| [ConversationManager](CoAgentLib.Communication.ConversationManager.md 'CoAgentLib\.Communication\.ConversationManager') | Tracks two\-party exchanges for one address on the agent's simulation clock\. |
| [ConversationMessage](CoAgentLib.Communication.ConversationMessage.md 'CoAgentLib\.Communication\.ConversationMessage') | All follow\-ups reference the opening message, including the result after an agreement\. |
| [EvidenceContent](CoAgentLib.Communication.EvidenceContent.md 'CoAgentLib\.Communication\.EvidenceContent') | The same evidence body can be an unsolicited report or the content of a correlated Inform\. |
| [EvidenceReport](CoAgentLib.Communication.EvidenceReport.md 'CoAgentLib\.Communication\.EvidenceReport') | A time\-limited assertion on the shared simulation clock\. A correction has a new             report ID and a higher revision at the same observation time\. |
| [LocalMessageBus&lt;TMessage&gt;](CoAgentLib.Communication.LocalMessageBus_TMessage_.md 'CoAgentLib\.Communication\.LocalMessageBus&lt;TMessage\>') | In\-process, point\-to\-point delivery\. Each bus is an independent addressing scope\. |
| [QuerySource](CoAgentLib.Communication.QuerySource.md 'CoAgentLib\.Communication\.QuerySource') | A peer authorized to answer one binary question at a positive per\-query cost\. |
| [ReportPercept](CoAgentLib.Communication.ReportPercept.md 'CoAgentLib\.Communication\.ReportPercept') | Provenance for an accepted report, including the sender from the transport envelope\. |
| [TaskAward](CoAgentLib.Communication.TaskAward.md 'CoAgentLib\.Communication\.TaskAward') | One selected bid\. Selection alone does not establish execution\. |
| [TaskProposal](CoAgentLib.Communication.TaskProposal.md 'CoAgentLib\.Communication\.TaskProposal') | A participant's offer for one invitation\. Keep the returned object until settlement\. |

| Interfaces | |
| :--- | :--- |
| [IAgentMessage](CoAgentLib.Communication.IAgentMessage.md 'CoAgentLib\.Communication\.IAgentMessage') | Implement on immutable messages\. Addresses are case\-sensitive within a session\. |
| [ICommunicatingAgent&lt;TMessage&gt;](CoAgentLib.Communication.ICommunicatingAgent_TMessage_.md 'CoAgentLib\.Communication\.ICommunicatingAgent&lt;TMessage\>') | Optional capability composed by agents that use this message type\. |

| Enums | |
| :--- | :--- |
| [ConversationAct](CoAgentLib.Communication.ConversationAct.md 'CoAgentLib\.Communication\.ConversationAct') | The purpose of a message in a conversation\. |
| [ConversationResult](CoAgentLib.Communication.ConversationResult.md 'CoAgentLib\.Communication\.ConversationResult') | The outcome of processing a received message\. |
| [ConversationStatus](CoAgentLib.Communication.ConversationStatus.md 'CoAgentLib\.Communication\.ConversationStatus') | The state of a conversation\. |
| [DeliveryResult](CoAgentLib.Communication.DeliveryResult.md 'CoAgentLib\.Communication\.DeliveryResult') | Outcome at the receiving endpoint\. Acceptance does not imply plan execution\. |
| [ReportResult](CoAgentLib.Communication.ReportResult.md 'CoAgentLib\.Communication\.ReportResult') | The outcome of applying a report to the World Model\. |

<a name='CoAgentLib.Helpers'></a>

### CoAgentLib\.Helpers Namespace

| Classes | |
| :--- | :--- |
| [CRelayCommand](CoAgentLib.Helpers.CRelayCommand.md 'CoAgentLib\.Helpers\.CRelayCommand') | Acquire command whose sole purpose is to  relay its functionality to other objects by invoking delegates\. The default return value for the CanExecute method is 'true'\. |
