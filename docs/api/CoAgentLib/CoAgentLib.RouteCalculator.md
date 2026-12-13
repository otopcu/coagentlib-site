---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# RouteCalculator Class

Computes bearings between geographic positions\.

```csharp
public static class RouteCalculator
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → RouteCalculator

## Methods

<a name='CoAgentLib.RouteCalculator.CalcRoute(double,double,double,double)'></a>

### RouteCalculator\.CalcRoute\(double, double, double, double\) Method

Returns the UTM grid bearing within one zone, or the initial true bearing across zones\.

```csharp
public static double CalcRoute(double firstPosLat, double firstPosLng, double secondPosLat, double secondPosLng);
```

**Parameters**

<a name='CoAgentLib.RouteCalculator.CalcRoute(double,double,double,double).firstPosLat'></a>

`firstPosLat` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The latitude of the first position in degrees\.

<a name='CoAgentLib.RouteCalculator.CalcRoute(double,double,double,double).firstPosLng'></a>

`firstPosLng` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The longitude of the first position in degrees\.

<a name='CoAgentLib.RouteCalculator.CalcRoute(double,double,double,double).secondPosLat'></a>

`secondPosLat` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The latitude of the second position in degrees\.

<a name='CoAgentLib.RouteCalculator.CalcRoute(double,double,double,double).secondPosLng'></a>

`secondPosLng` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The longitude of the second position in degrees\.

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')<br>
Degrees clockwise from north in \[0, 360\)\. East is 90, south is 180 and west is 270\. Coincident positions return 0\.
