---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# GeoLib Class

Bearing, distance unit and angle conversions\.

```csharp
public static class GeoLib
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → GeoLib

## Methods

<a name='CoAgentLib.GeoLib.ComputeTrueBearing(double,double,double,double)'></a>

### GeoLib\.ComputeTrueBearing\(double, double, double, double\) Method

Compute True Bearing of a point

```csharp
public static double ComputeTrueBearing(double lat1, double lng1, double lat2, double lng2);
```

**Parameters**

<a name='CoAgentLib.GeoLib.ComputeTrueBearing(double,double,double,double).lat1'></a>

`lat1` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoLib.ComputeTrueBearing(double,double,double,double).lng1'></a>

`lng1` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoLib.ComputeTrueBearing(double,double,double,double).lat2'></a>

`lat2` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoLib.ComputeTrueBearing(double,double,double,double).lng2'></a>

`lng2` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoLib.DegToRad(double)'></a>

### GeoLib\.DegToRad\(double\) Method

Converts decimal degrees to radians\.

```csharp
public static double DegToRad(double deg);
```

**Parameters**

<a name='CoAgentLib.GeoLib.DegToRad(double).deg'></a>

`deg` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoLib.KmToYrds(double)'></a>

### GeoLib\.KmToYrds\(double\) Method

Converts Km to yrds\.

```csharp
public static double KmToYrds(double km);
```

**Parameters**

<a name='CoAgentLib.GeoLib.KmToYrds(double).km'></a>

`km` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoLib.MtToYrds(double)'></a>

### GeoLib\.MtToYrds\(double\) Method

Converts meters to yrds\.

```csharp
public static double MtToYrds(double m);
```

**Parameters**

<a name='CoAgentLib.GeoLib.MtToYrds(double).m'></a>

`m` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoLib.NmToM(double)'></a>

### GeoLib\.NmToM\(double\) Method

Converts NM to m\.

```csharp
public static double NmToM(double nm);
```

**Parameters**

<a name='CoAgentLib.GeoLib.NmToM(double).nm'></a>

`nm` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoLib.NmToYrds(double)'></a>

### GeoLib\.NmToYrds\(double\) Method

Converts Nm to Yrds\.

```csharp
public static double NmToYrds(double nm);
```

**Parameters**

<a name='CoAgentLib.GeoLib.NmToYrds(double).nm'></a>

`nm` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoLib.RadToDeg(double)'></a>

### GeoLib\.RadToDeg\(double\) Method

Converts radians to decimal degrees\.

```csharp
public static double RadToDeg(double rad);
```

**Parameters**

<a name='CoAgentLib.GeoLib.RadToDeg(double).rad'></a>

`rad` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoLib.YrdsToM(double)'></a>

### GeoLib\.YrdsToM\(double\) Method

Converts yrds to meters\.

```csharp
public static double YrdsToM(double yrds);
```

**Parameters**

<a name='CoAgentLib.GeoLib.YrdsToM(double).yrds'></a>

`yrds` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoLib.YrdsToNm(double)'></a>

### GeoLib\.YrdsToNm\(double\) Method

Converts yrds to nm\.

```csharp
public static double YrdsToNm(double yrds);
```

**Parameters**

<a name='CoAgentLib.GeoLib.YrdsToNm(double).yrds'></a>

`yrds` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
