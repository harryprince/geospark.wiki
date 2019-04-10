## Goal

make traditional GISer handle geospatial big data easier.

----

## Motivation

The origin idea borrows from [Uber](https://www.oreilly.com/ideas/query-the-planet-geospatial-big-data-analytics-at-uber), which proposed an ESRI Hive UDF + Presto solution to solve large-scale geospatial data processing problem with spatial index in production.

However, The Uber solution is not open source yet and Presto is not popular than Spark.

## Comparison

Until 2018, it is hard to find a tidy and easy to learn spatial big data open source solution over the internet.

At that time, some candidates as follows:

1. PostGIS
5. `pyspark` and `shapely` Python package hacking way
6. `sparklyr` and `sf` R package hacking way
4. ESRI Hive UDF java package
1. GeoMesa scala package
2. GeoSpark scala package
3. Magellan scala package

Due to the business reason, our scenario is seeking a high precision and high throughput solution on geospatial data processing under a production level.

+ Firstly, the **PostGIS** solution is working on a single machine, and hard to process data in PB or even TB level.

+ Secondly, when it comes to **the hacking way**, sparklyr or pyspark distribute R or Python code solution is losing performance than the native scala implementation.

+ Thirdly, the spatial join performance is pretty slow without spatial index support in **ESRI Hive UDF** solution.  

+ Lastly, the most competitive package is GeoMesa, which is developed over 10 years and well tested in production. However, **GeoMesa** is too heavy to work with HBase and runs slowly in range join and distance join.

According to the paper, [Spatial data management in apache spark: the GeoSpark perspective and beyond](http://www.public.asu.edu/~jiayu2/geospark/publication/GeoSpark_Geoinformatica_2018.pdf), GeoSpark beats any other exist scala package in usability and functionality.

![](https://camo.githubusercontent.com/fa91da79f446761b4c697ed4c67c6cd3e8268c28/68747470733a2f2f696d6167652d7374617469632e7365676d656e746661756c742e636f6d2f3137312f3035362f313731303536373537332d35636139356666653336343733)

#### Summary

Item|GeoSpark|Pyspark+shapely/Sparklyr+sf|GeoMesa|PostGIS|ESRI_Hive_UDF|
---|---|---|---|---|---|
usability|+++++|+|++++|++++|+++++|+++++
functionality|+++++|++++|+++++|++++|+++++|++++
maintainment|+++++|++|++|+++|+++|+++++
performance|+++++|+++|+++++|+++++|++
scalability|+++++|++++|+++++|+++++|+++++


## Philosophy

In that, `geospark` R package aims at bringing local [sf](https://github.com/r-spatial/sf) functions to distributed spark mode with [GeoSpark](https://github.com/DataSystemsLab/GeoSpark) scala package in the first stage. That means most of the people who already knew `PostGIS` or `sf` R package can hands on `geospark` in few hours. And even the GIS new bee can play with `geospark` with [`sf` cheatsheet](https://github.com/rstudio/cheatsheets/blob/master/sf.pdf) and [`leaflet` cheetsheet](https://ugoproto.github.io/ugo_r_doc/leaflet-cheat-sheet.pdf) in a very short time too. And the community is working on `GeoSpark` and `GeoMesa` [fusion project](https://github.com/harryprince/geospark/issues/8), and it will add to R family in the near future.

Currently, `geospark` support the most of important `sf` functions in spark, here is a [summary comparison](https://github.com/harryprince/geospark/blob/master/Reference.md). And the `geospark` R package is keeping close with geospatial and big data community, which powered by [sparklyr](https://spark.rstudio.com), [sf](https://github.com/r-spatial/sf), [dplyr](https://db.rstudio.com/dplyr/) and [dbplyr](https://github.com/tidyverse/dbplyr).

## References

* [Query the planet: Geospatial big data analytics at Uber](https://www.oreilly.com/ideas/query-the-planet-geospatial-big-data-analytics-at-uber)
* [GIS with pySpark : A not-so-easy journey](https://gist.github.com/4rzael/bbd543af0cb2ee087771f42c5aefdad7)
* [Spatial data management in apache spark: the GeoSpark perspective and beyond](http://www.public.asu.edu/~jiayu2/geospark/publication/GeoSpark_Geoinformatica_2018.pdf)
* [GeoSpark Scala Package Home Page](http://geospark.datasyslab.org/)
* [Geospatial analysis in Azure Databricks – Part II](http://blogs.adatis.co.uk/josemendes/post/Geospatial-analysis-in-Azure-Databricks-Part-II)
* [combine geomesa-geospark](https://github.com/geoHeil/geomesa-geospark)