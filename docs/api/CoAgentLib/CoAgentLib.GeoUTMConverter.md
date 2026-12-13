---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# GeoUTMConverter Class

Converts WGS84 degrees to and from regular six\-degree UTM zones\.

```csharp
public class GeoUTMConverter
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → GeoUTMConverter

## Properties

<a name='CoAgentLib.GeoUTMConverter.Hemi'></a>

### GeoUTMConverter\.Hemi Property

The hemisphere of the position\.

```csharp
public CoAgentLib.GeoUTMConverter.Hemisphere Hemi { get; set; }
```

**Property Value**

[Hemisphere](CoAgentLib.GeoUTMConverter.Hemisphere.md 'CoAgentLib\.GeoUTMConverter\.Hemisphere')

<a name='CoAgentLib.GeoUTMConverter.Latitude'></a>

### GeoUTMConverter\.Latitude Property

The latitude in decimal degrees\.

```csharp
public double Latitude { get; set; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoUTMConverter.Longitude'></a>

### GeoUTMConverter\.Longitude Property

The longitude in decimal degrees\.

```csharp
public double Longitude { get; set; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoUTMConverter.X'></a>

### GeoUTMConverter\.X Property

The easting in meters\.

```csharp
public double X { get; set; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoUTMConverter.Y'></a>

### GeoUTMConverter\.Y Property

The northing in meters\.

```csharp
public double Y { get; set; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoUTMConverter.Zone'></a>

### GeoUTMConverter\.Zone Property

The UTM zone, from 1 to 60\.

```csharp
public double Zone { get; set; }
```

**Property Value**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

## Methods

<a name='CoAgentLib.GeoUTMConverter.DegToRad(double)'></a>

### GeoUTMConverter\.DegToRad\(double\) Method

Converts degrees to radians\.

```csharp
public static double DegToRad(double degrees);
```

**Parameters**

<a name='CoAgentLib.GeoUTMConverter.DegToRad(double).degrees'></a>

`degrees` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The angle in degrees\.

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoUTMConverter.RadToDeg(double)'></a>

### GeoUTMConverter\.RadToDeg\(double\) Method

Converts radians to degrees\.

```csharp
public static double RadToDeg(double radians);
```

**Parameters**

<a name='CoAgentLib.GeoUTMConverter.RadToDeg(double).radians'></a>

`radians` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

The angle in radians\.

**Returns**

[System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoUTMConverter.ToLatLon(double,double,int,CoAgentLib.GeoUTMConverter.Hemisphere)'></a>

### GeoUTMConverter\.ToLatLon\(double, double, int, Hemisphere\) Method

Sets latitude and longitude in degrees from easting and northing in meters\.

```csharp
public void ToLatLon(double X, double Y, int zone, CoAgentLib.GeoUTMConverter.Hemisphere Hemi);
```

**Parameters**

<a name='CoAgentLib.GeoUTMConverter.ToLatLon(double,double,int,CoAgentLib.GeoUTMConverter.Hemisphere).X'></a>

`X` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoUTMConverter.ToLatLon(double,double,int,CoAgentLib.GeoUTMConverter.Hemisphere).Y'></a>

`Y` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoUTMConverter.ToLatLon(double,double,int,CoAgentLib.GeoUTMConverter.Hemisphere).zone'></a>

`zone` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.GeoUTMConverter.ToLatLon(double,double,int,CoAgentLib.GeoUTMConverter.Hemisphere).Hemi'></a>

`Hemi` [Hemisphere](CoAgentLib.GeoUTMConverter.Hemisphere.md 'CoAgentLib\.GeoUTMConverter\.Hemisphere')

<a name='CoAgentLib.GeoUTMConverter.ToUTM(double,double)'></a>

### GeoUTMConverter\.ToUTM\(double, double\) Method

Sets the grid coordinates \(meters\), zone and hemisphere of a geographic position\.

```csharp
public void ToUTM(double Latitude, double Longitude);
```

**Parameters**

<a name='CoAgentLib.GeoUTMConverter.ToUTM(double,double).Latitude'></a>

`Latitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeoUTMConverter.ToUTM(double,double).Longitude'></a>

`Longitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')
