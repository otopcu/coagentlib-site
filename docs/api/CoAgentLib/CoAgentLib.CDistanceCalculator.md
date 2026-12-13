---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# CDistanceCalculator Class

Surface distances in meters between positions given in decimal degrees\.

```csharp
public static class CDistanceCalculator
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CDistanceCalculator

## Methods

<a name='CoAgentLib.CDistanceCalculator.HaversineDistance(double,double,double,double)'></a>

### CDistanceCalculator\.HaversineDistance\(double, double, double, double\) Method

Great\-circle approximation using the historical mean radius of 6,371 km\.

```csharp
public static double HaversineDistance(double lat1, double lon1, double lat2, double lon2);
```

**Parameters**

<a name='CoAgentLib.CDistanceCalculator.HaversineDistance(double,double,double,double).lat1'></a>

`lat1` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.CDistanceCalculator.HaversineDistance(double,double,double,double).lon1'></a>

`lon1` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.CDistanceCalculator.HaversineDistance(double,double,double,double).lat2'></a>

`lat2` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.CDistanceCalculator.HaversineDistance(double,double,double,double).lon2'></a>

`lon2` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.CDistanceCalculator.VincentyDistance(double,double,double,double)'></a>

### CDistanceCalculator\.VincentyDistance\(double, double, double, double\) Method

Solves the WGS84 inverse geodesic\. Returns NaN if the longitude iteration fails\.

```csharp
public static double VincentyDistance(double lat1, double lon1, double lat2, double lon2);
```

**Parameters**

<a name='CoAgentLib.CDistanceCalculator.VincentyDistance(double,double,double,double).lat1'></a>

`lat1` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.CDistanceCalculator.VincentyDistance(double,double,double,double).lon1'></a>

`lon1` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.CDistanceCalculator.VincentyDistance(double,double,double,double).lat2'></a>

`lat2` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.CDistanceCalculator.VincentyDistance(double,double,double,double).lon2'></a>

`lon2` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
