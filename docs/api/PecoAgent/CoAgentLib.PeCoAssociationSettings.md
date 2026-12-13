---
Modified: 2026-12-14
---

[API reference](../index.md) / [PecoAgent](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# PeCoAssociationSettings Class

Controls cue bounds and the acceptance of a perceptual interpretation\.

```csharp
public sealed record PeCoAssociationSettings : System.IEquatable<CoAgentLib.PeCoAssociationSettings>
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → PeCoAssociationSettings

Implements [System\.IEquatable&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')[PeCoAssociationSettings](CoAgentLib.PeCoAssociationSettings.md 'CoAgentLib\.PeCoAssociationSettings')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.iequatable-1 'System\.IEquatable\`1')

## Constructors

<a name='CoAgentLib.PeCoAssociationSettings.PeCoAssociationSettings(double,double,double,double)'></a>

### PeCoAssociationSettings\(double, double, double, double\) Constructor

Controls cue bounds and the acceptance of a perceptual interpretation\.

```csharp
public PeCoAssociationSettings(double MaximumPositionDifference, double MaximumVelocityDifference, double MinimumActivation=0.15, double WinnerMargin=0.15);
```

**Parameters**

<a name='CoAgentLib.PeCoAssociationSettings.PeCoAssociationSettings(double,double,double,double).MaximumPositionDifference'></a>

`MaximumPositionDifference` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

Largest compatible positional separation\.

<a name='CoAgentLib.PeCoAssociationSettings.PeCoAssociationSettings(double,double,double,double).MaximumVelocityDifference'></a>

`MaximumVelocityDifference` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

Largest compatible difference between velocity vectors\.

<a name='CoAgentLib.PeCoAssociationSettings.PeCoAssociationSettings(double,double,double,double).MinimumActivation'></a>

`MinimumActivation` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

Activation threshold that an acceptable candidate must exceed\.

<a name='CoAgentLib.PeCoAssociationSettings.PeCoAssociationSettings(double,double,double,double).WinnerMargin'></a>

`WinnerMargin` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

Minimum lead over the runner\-up for a unique association\.

## Properties

<a name='CoAgentLib.PeCoAssociationSettings.MaximumPositionDifference'></a>

### PeCoAssociationSettings\.MaximumPositionDifference Property

Largest compatible positional separation\.

```csharp
public double MaximumPositionDifference { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.PeCoAssociationSettings.MaximumVelocityDifference'></a>

### PeCoAssociationSettings\.MaximumVelocityDifference Property

Largest compatible difference between velocity vectors\.

```csharp
public double MaximumVelocityDifference { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.PeCoAssociationSettings.MinimumActivation'></a>

### PeCoAssociationSettings\.MinimumActivation Property

Activation threshold that an acceptable candidate must exceed\.

```csharp
public double MinimumActivation { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.PeCoAssociationSettings.WinnerMargin'></a>

### PeCoAssociationSettings\.WinnerMargin Property

Minimum lead over the runner\-up for a unique association\.

```csharp
public double WinnerMargin { get; init; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
