---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# ReportResult Enum

The outcome of applying a report to the World Model\.

```csharp
public enum ReportResult
```

## Fields

<a name='CoAgentLib.Communication.ReportResult.Invalid'></a>

`Invalid` 0

The report is invalid or conflicts with another observation\.

<a name='CoAgentLib.Communication.ReportResult.UnknownClaim'></a>

`UnknownClaim` 1

The report refers to a different claim\.

<a name='CoAgentLib.Communication.ReportResult.Future'></a>

`Future` 2

The observation time is in the future\.

<a name='CoAgentLib.Communication.ReportResult.Expired'></a>

`Expired` 3

The report has expired\.

<a name='CoAgentLib.Communication.ReportResult.Duplicate'></a>

`Duplicate` 4

The report was already recorded\.

<a name='CoAgentLib.Communication.ReportResult.Stale'></a>

`Stale` 5

A newer report or revision is already recorded\.

<a name='CoAgentLib.Communication.ReportResult.Accepted'></a>

`Accepted` 6

The report was recorded as evidence\.
