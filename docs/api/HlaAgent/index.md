---
Modified: 2026-12-14
---

[API reference](../index.md)

# CoAgentLib.HLA

Optional HLA adapter and FIPA ACL conversations for CoAgentLib using Fora RTI.

## Namespaces

<a name='CoherenceFramework.HlaAgent'></a>

### CoherenceFramework\.HlaAgent Namespace

| Classes | |
| :--- | :--- |
| [HlaAgent](CoherenceFramework.HlaAgent.HlaAgent.md 'CoherenceFramework\.HlaAgent\.HlaAgent') | A cognitive agent with HLA services and FIPA ACL messaging through Fora\. |
| [HlaCapability](CoherenceFramework.HlaAgent.HlaCapability.md 'CoherenceFramework\.HlaAgent\.HlaCapability') | Provides access to HLA services through an application\-owned Fora client\. |

| Interfaces | |
| :--- | :--- |
| [IHlaAgent](CoherenceFramework.HlaAgent.IHlaAgent.md 'CoherenceFramework\.HlaAgent\.IHlaAgent') | An agent that exposes HLA services\. |

<a name='CoherenceFramework.HlaAgent.FipaAcl'></a>

### CoherenceFramework\.HlaAgent\.FipaAcl Namespace

| Classes | |
| :--- | :--- |
| [FipaAclCommunication](CoherenceFramework.HlaAgent.FipaAcl.FipaAclCommunication.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclCommunication') | One ACL mailbox bound to a joined federation\. The host owns publication and subscription\. |
| [FipaAclInteraction](CoherenceFramework.HlaAgent.FipaAcl.FipaAclInteraction.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclInteraction') | Publishes, subscribes to, and encodes FIPA ACL interactions for a joined Fora federate\. |
| [FipaAclMessage](CoherenceFramework.HlaAgent.FipaAcl.FipaAclMessage.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaAclMessage') | Message carried by the FIPA ACL interaction\. |
| [FipaConversation](CoherenceFramework.HlaAgent.FipaAcl.FipaConversation.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaConversation') | Opt\-in conversation profile over the unchanged seven ACL parameters\. |
| [FipaEvidence](CoherenceFramework.HlaAgent.FipaAcl.FipaEvidence.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.FipaEvidence') | Versioned CoAgent evidence profile carried in the existing seven\-field ACL interaction\. |

| Enums | |
| :--- | :--- |
| [CommunicativeAct](CoherenceFramework.HlaAgent.FipaAcl.CommunicativeAct.md 'CoherenceFramework\.HlaAgent\.FipaAcl\.CommunicativeAct') | Communicative acts and their numeric values in the FIPA ACL FOM\. |
