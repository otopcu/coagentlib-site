---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib](index.md#CoAgentLib 'CoAgentLib')

# GeographicConverter Class

Legacy entry points for geographic, Earth\-centered and map coordinates\.

```csharp
public static class GeographicConverter
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → GeographicConverter

## Fields

<a name='CoAgentLib.GeographicConverter.DatumWSG84'></a>

### GeographicConverter\.DatumWSG84 Field

The WGS84 datum, without a shift\.

```csharp
public static readonly Datum DatumWSG84;
```

**Field Value**

[Datum](CoAgentLib.Datum.md 'CoAgentLib\.Datum')

<a name='CoAgentLib.GeographicConverter.INT50'></a>

### GeographicConverter\.INT50 Field

The International 1924 ellipsoid used by ED50\.

```csharp
public static readonly Ellipsoid INT50;
```

**Field Value**

[Ellipsoid](CoAgentLib.Ellipsoid.md 'CoAgentLib\.Ellipsoid')

<a name='CoAgentLib.GeographicConverter.WSG84'></a>

### GeographicConverter\.WSG84 Field

The WGS84 ellipsoid\.

```csharp
public static readonly Ellipsoid WSG84;
```

**Field Value**

[Ellipsoid](CoAgentLib.Ellipsoid.md 'CoAgentLib\.Ellipsoid')

## Methods

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(CoAgentLib.Datum,double,double,double,double,double,double)'></a>

### GeographicConverter\.Convert\_Geocentric\_To\_Geodetic\(Datum, double, double, double, double, double, double\) Method

Returns radians and meters\. Longitude is zero on the polar axis\.

```csharp
public static void Convert_Geocentric_To_Geodetic(CoAgentLib.Datum dt, double X, double Y, double Z, out double Latitude, out double Longitude, out double Height);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(CoAgentLib.Datum,double,double,double,double,double,double).dt'></a>

`dt` [Datum](CoAgentLib.Datum.md 'CoAgentLib\.Datum')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(CoAgentLib.Datum,double,double,double,double,double,double).X'></a>

`X` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(CoAgentLib.Datum,double,double,double,double,double,double).Y'></a>

`Y` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(CoAgentLib.Datum,double,double,double,double,double,double).Z'></a>

`Z` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(CoAgentLib.Datum,double,double,double,double,double,double).Latitude'></a>

`Latitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(CoAgentLib.Datum,double,double,double,double,double,double).Longitude'></a>

`Longitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(CoAgentLib.Datum,double,double,double,double,double,double).Height'></a>

`Height` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(double,double,double,double,double,double)'></a>

### GeographicConverter\.Convert\_Geocentric\_To\_Geodetic\(double, double, double, double, double, double\) Method

Converts International 1924 XYZ to angles in radians and height in meters\.

```csharp
public static void Convert_Geocentric_To_Geodetic(double X, double Y, double Z, out double Latitude, out double Longitude, out double Height);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(double,double,double,double,double,double).X'></a>

`X` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(double,double,double,double,double,double).Y'></a>

`Y` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(double,double,double,double,double,double).Z'></a>

`Z` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(double,double,double,double,double,double).Latitude'></a>

`Latitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(double,double,double,double,double,double).Longitude'></a>

`Longitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.Convert_Geocentric_To_Geodetic(double,double,double,double,double,double).Height'></a>

`Height` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.DecDeg2UTM(double,double,double,double,int)'></a>

### GeographicConverter\.DecDeg2UTM\(double, double, double, double, int\) Method

Projects coordinates already expressed on International 1924 \(ED50\) from degrees to meters\.

```csharp
public static void DecDeg2UTM(double latitude, double longitude, out double easting, out double northing, out int zone);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.DecDeg2UTM(double,double,double,double,int).latitude'></a>

`latitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.DecDeg2UTM(double,double,double,double,int).longitude'></a>

`longitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.DecDeg2UTM(double,double,double,double,int).easting'></a>

`easting` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.DecDeg2UTM(double,double,double,double,int).northing'></a>

`northing` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.DecDeg2UTM(double,double,double,double,int).zone'></a>

`zone` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84(CoAgentLib.Datum,double,double,double,double,double,double)'></a>

### GeographicConverter\.GeocentricDatumShiftFromWSG84\(Datum, double, double, double, double, double, double\) Method

Applies the legacy first\-order transform \(1\-p\)X \+ R cross X \- D\.

```csharp
public static void GeocentricDatumShiftFromWSG84(CoAgentLib.Datum dt, double xo, double yo, double zo, out double xs, out double ys, out double zs);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84(CoAgentLib.Datum,double,double,double,double,double,double).dt'></a>

`dt` [Datum](CoAgentLib.Datum.md 'CoAgentLib\.Datum')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84(CoAgentLib.Datum,double,double,double,double,double,double).xo'></a>

`xo` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84(CoAgentLib.Datum,double,double,double,double,double,double).yo'></a>

`yo` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84(CoAgentLib.Datum,double,double,double,double,double,double).zo'></a>

`zo` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84(CoAgentLib.Datum,double,double,double,double,double,double).xs'></a>

`xs` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84(CoAgentLib.Datum,double,double,double,double,double,double).ys'></a>

`ys` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84(CoAgentLib.Datum,double,double,double,double,double,double).zs'></a>

`zs` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84toEUS(double,double,double,double,double,double)'></a>

### GeographicConverter\.GeocentricDatumShiftFromWSG84toEUS\(double, double, double, double, double, double\) Method

Shifts WGS84 Earth\-centered XYZ in meters to ED50 using the legacy regional parameters\.

```csharp
public static void GeocentricDatumShiftFromWSG84toEUS(double xo, double yo, double zo, out double xs, out double ys, out double zs);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84toEUS(double,double,double,double,double,double).xo'></a>

`xo` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84toEUS(double,double,double,double,double,double).yo'></a>

`yo` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84toEUS(double,double,double,double,double,double).zo'></a>

`zo` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84toEUS(double,double,double,double,double,double).xs'></a>

`xs` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84toEUS(double,double,double,double,double,double).ys'></a>

`ys` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeocentricDatumShiftFromWSG84toEUS(double,double,double,double,double,double).zs'></a>

`zs` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentric(CoAgentLib.Datum,double,double,double,double,double,double)'></a>

### GeographicConverter\.GeodeticToGeocentric\(Datum, double, double, double, double, double, double\) Method

Converts degrees and ellipsoidal height in meters to Earth\-centered XYZ in meters\.

```csharp
public static void GeodeticToGeocentric(CoAgentLib.Datum dt, double latitude, double longitude, double height, out double x, out double y, out double z);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentric(CoAgentLib.Datum,double,double,double,double,double,double).dt'></a>

`dt` [Datum](CoAgentLib.Datum.md 'CoAgentLib\.Datum')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentric(CoAgentLib.Datum,double,double,double,double,double,double).latitude'></a>

`latitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentric(CoAgentLib.Datum,double,double,double,double,double,double).longitude'></a>

`longitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentric(CoAgentLib.Datum,double,double,double,double,double,double).height'></a>

`height` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentric(CoAgentLib.Datum,double,double,double,double,double,double).x'></a>

`x` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentric(CoAgentLib.Datum,double,double,double,double,double,double).y'></a>

`y` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentric(CoAgentLib.Datum,double,double,double,double,double,double).z'></a>

`z` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentricGWS84(double,double,double,double,double,double)'></a>

### GeographicConverter\.GeodeticToGeocentricGWS84\(double, double, double, double, double, double\) Method

Converts WGS84 degrees and ellipsoidal height in meters to Earth\-centered XYZ in meters\.

```csharp
public static void GeodeticToGeocentricGWS84(double latitude, double longitude, double height, out double x, out double y, out double z);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentricGWS84(double,double,double,double,double,double).latitude'></a>

`latitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentricGWS84(double,double,double,double,double,double).longitude'></a>

`longitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentricGWS84(double,double,double,double,double,double).height'></a>

`height` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentricGWS84(double,double,double,double,double,double).x'></a>

`x` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentricGWS84(double,double,double,double,double,double).y'></a>

`y` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.GeodeticToGeocentricGWS84(double,double,double,double,double,double).z'></a>

`z` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.PolarWGS84ToUTMinED50(double,double,double,double,double,int)'></a>

### GeographicConverter\.PolarWGS84ToUTMinED50\(double, double, double, double, double, int\) Method

Transforms WGS84 degrees and ellipsoidal height \(meters\) using the legacy regional ED50 parameters\.

```csharp
public static void PolarWGS84ToUTMinED50(double latitude, double longitude, double height, out double easting, out double northing, out int zone);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.PolarWGS84ToUTMinED50(double,double,double,double,double,int).latitude'></a>

`latitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.PolarWGS84ToUTMinED50(double,double,double,double,double,int).longitude'></a>

`longitude` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.PolarWGS84ToUTMinED50(double,double,double,double,double,int).height'></a>

`height` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.PolarWGS84ToUTMinED50(double,double,double,double,double,int).easting'></a>

`easting` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.PolarWGS84ToUTMinED50(double,double,double,double,double,int).northing'></a>

`northing` [System\.Double](https://learn.microsoft.com/en-us/dotnet/api/system.double 'System\.Double')

<a name='CoAgentLib.GeographicConverter.PolarWGS84ToUTMinED50(double,double,double,double,double,int).zone'></a>

`zone` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

<a name='CoAgentLib.GeographicConverter.PxToUtm(System.Drawing.Point)'></a>

### GeographicConverter\.PxToUtm\(Point\) Method

Converts a pixel of the IGN25 map raster to a UTM point\.

```csharp
public static System.Drawing.Point PxToUtm(System.Drawing.Point pxPoint);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.PxToUtm(System.Drawing.Point).pxPoint'></a>

`pxPoint` [System\.Drawing\.Point](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.point 'System\.Drawing\.Point')

The pixel\.

**Returns**

[System\.Drawing\.Point](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.point 'System\.Drawing\.Point')

<a name='CoAgentLib.GeographicConverter.TileToPx(System.Drawing.Point)'></a>

### GeographicConverter\.TileToPx\(Point\) Method

Returns the pixel origin of a map tile\.

```csharp
public static System.Drawing.Point TileToPx(System.Drawing.Point tilePoint);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.TileToPx(System.Drawing.Point).tilePoint'></a>

`tilePoint` [System\.Drawing\.Point](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.point 'System\.Drawing\.Point')

The tile column and row\.

**Returns**

[System\.Drawing\.Point](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.point 'System\.Drawing\.Point')

<a name='CoAgentLib.GeographicConverter.UtmToPx(System.Drawing.Point)'></a>

### GeographicConverter\.UtmToPx\(Point\) Method

Converts a UTM point to a pixel of the IGN25 map raster\.

```csharp
public static System.Drawing.Point UtmToPx(System.Drawing.Point utmPoint);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.UtmToPx(System.Drawing.Point).utmPoint'></a>

`utmPoint` [System\.Drawing\.Point](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.point 'System\.Drawing\.Point')

The UTM point\.

**Returns**

[System\.Drawing\.Point](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.point 'System\.Drawing\.Point')

<a name='CoAgentLib.GeographicConverter.UtmToTile(System.Drawing.Point)'></a>

### GeographicConverter\.UtmToTile\(Point\) Method

Returns the IGN25 map tile for a UTM point\.

```csharp
public static System.Drawing.Point UtmToTile(System.Drawing.Point utmPoint);
```

**Parameters**

<a name='CoAgentLib.GeographicConverter.UtmToTile(System.Drawing.Point).utmPoint'></a>

`utmPoint` [System\.Drawing\.Point](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.point 'System\.Drawing\.Point')

The UTM point\.

**Returns**

[System\.Drawing\.Point](https://learn.microsoft.com/en-us/dotnet/api/system.drawing.point 'System\.Drawing\.Point')
