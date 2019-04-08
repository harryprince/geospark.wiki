## Goal: 

make traditional GISer handle geospatial big data easier.

----

The origin idea borrows from [Uber](https://www.oreilly.com/ideas/query-the-planet-geospatial-big-data-analytics-at-uber), which proposed a ESRI Hive UDF + Presto solution to solve large-scale geospatial data processing problem with spatial index in production.

However, The Uber solution is not open source yet and Presto is not popular than Spark.

Until 2018, it is hard to find a tidy and easy to learn spatial big data open source solution over the internet.

At that time, some candidates as follows:

1. GeoMesa scala package
2. pyspark and shapely package hacking way
3. sparklyr and sf R package hacking way
4. GeoSpark scala package
5. Magellan scala package
5. ESRI hive UDF java package

Due to the business reason, our scenario is seeking a high precision and high throughput solution on geospatial data processing under a production level.

According to GeoSpark 


![](https://camo.githubusercontent.com/fa91da79f446761b4c697ed4c67c6cd3e8268c28/68747470733a2f2f696d6167652d7374617469632e7365676d656e746661756c742e636f6d2f3137312f3035362f313731303536373537332d35636139356666653336343733)




In that, `geospark` R package aims at bringing local [sf](https://github.com/r-spatial/sf) functions to distributed spark mode with [GeoSpark](https://github.com/DataSystemsLab/GeoSpark) scala package.

Currently, `geospark` support the most of important `sf` functions in spark, here is a [summary comparison](https://github.com/harryprince/geospark/blob/master/Reference.md). And the `geospark` R package is keeping close with geospatial and big data community, which powered by [sparklyr](https://spark.rstudio.com), [sf](https://github.com/r-spatial/sf), [dplyr](https://db.rstudio.com/dplyr/) and [dbplyr](https://github.com/tidyverse/dbplyr).
