### Construction

definition|sf|geospark
---|---|---
Coordinate Reference System / Spatial Reference System Transformation: for exmaple, from WGS84 (EPSG:4326, degree-based), to EPSG:3857 (meter-based)|`st_transform`|`ST_Transform`


### Geometry Measurement

definition|sf|geospark
---|---|---
calculate polygon area|`st_area`|`ST_Area`
calculate line length|`st_length`|`ST_Length`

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


## References

* [Spatial indexes coming to sf](https://www.r-spatial.org/r/2017/06/22/spatial-index.html)
* [R SF ST_* REFERENCE](https://github.com/rstudio/cheatsheets/raw/master/sf.pdf)
* [GeoSpark ST_* REFERENCE](https://datasystemslab.github.io/GeoSpark/api/sql/GeoSparkSQL-Constructor/)
