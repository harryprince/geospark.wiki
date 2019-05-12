### Construction

definition|sf|geospark
---|---|---
Coordinate Reference System / Spatial Reference System Transformation: for exmaple, from WGS84 (EPSG:4326, degree-based), to EPSG:3857 (meter-based)|`st_transform`|`ST_Transform`
Return a specified ST_Geometry value from Well-Known Text representation (WKT)|`st_geomfromtext`|`ST_GeomFromText` 
Return Well-Known Text representation (WKT) from a specified ST_Geometry value|`st_as_text`|`ST_As_Text`
Returns an ST_Point with the given coordinate values. OGC alias for ST_MakePoint|`st_point`|`ST_Point`
Returns a polygon built from the specified linestring and SRID|`st_polygon`|`ST_Polygon `


### Geometry Measurement

definition|sf|geospark
---|---|---
Return polygon area of a geometry|`st_area`|`ST_Area`
Return line length of a geometry|`st_length`|`ST_Length`
Return distance between two geomerties|`st_distance`|`ST_Distance`

### DE9IM

![](https://segmentfault.com/img/bVbqFe3?w=1280&h=508)

definition|sf|geospark
---|---|---
spatial join| `st_join`| `st_join`
Returns TRUE if geometry B is completely inside geometry A|`st_contains`|`ST_Contains`|
Overlaps, Touches, Within all imply spatial intersection|`st_intersects`|`ST_Intersects`|
Returns TRUE if geometry A is completely inside geometry B|`st_within`|`ST_Within`|
Returns TRUE if the given Geometries are "spatially equal" |`st_equals`|`ST_Equals`|
Returns TRUE if the given two geometry objects are "spatially cross" | `st_crosses`|`ST_Crosses`|
Returns TRUE if the only points in common between A and B lie in the union of the boundaries of A and B|`st_touches`|`ST_Touches`|
Returns TRUE if the Geometries "spatially overlap"|`st_overlaps`|`ST_Overlaps`|

### More Advanced Operations

definition|sf|geospark
---|---|---
|`st_convexhull`|`ST_ConvexHull`
|`st_envelope`|`ST_Envelope`
|`st_centroid`|`ST_Centroid`
|`st_set_precision`|`ST_PrecisionReduce`
|`st_is_simple`|`ST_IsSimple`
|`st_buffer`|`ST_Buffer`



## References

* [Spatial indexes coming to sf](https://www.r-spatial.org/r/2017/06/22/spatial-index.html)
* [R SF ST_* REFERENCE](https://github.com/rstudio/cheatsheets/raw/master/sf.pdf)
* [GeoSpark ST_* REFERENCE](https://datasystemslab.github.io/GeoSpark/api/sql/GeoSparkSQL-Constructor/)
