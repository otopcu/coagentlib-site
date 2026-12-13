---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# MonitoringEvent Enum

The outcome of a completed monitoring block\.

```csharp
public enum MonitoringEvent
```

## Fields

<a name='CoAgentLib.MonitoringEvent.Retain'></a>

`Retain` 0

The installed estimate was kept\.

<a name='CoAgentLib.MonitoringEvent.Refresh'></a>

`Refresh` 1

The installed estimate was refitted from the block\.

<a name='CoAgentLib.MonitoringEvent.Alarm'></a>

`Alarm` 2

The loss triggered an alarm\.

<a name='CoAgentLib.MonitoringEvent.ContinueReview'></a>

`ContinueReview` 3

The candidate needs another block\.

<a name='CoAgentLib.MonitoringEvent.Approve'></a>

`Approve` 4

The candidate replaced the installed estimate\.

<a name='CoAgentLib.MonitoringEvent.Reject'></a>

`Reject` 5

The candidate was discarded\.
