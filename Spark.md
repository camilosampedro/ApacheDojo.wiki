# Spark installation

## Prerequisites
 - Check Java version >= 8
 - Check Scala version >= 2.12
 - (Optional) R

## Download
Download the binary, prebuilt for Apache Hadoop 2.7, from the [official page](http://spark.apache.org/downloads.html).

## Install
```bash
cd ~/Descargas
tar -xzvf spark-2.2.0*
sudo mv spark-2.2.0-bin-hadoop2.7 /opt/apache-spark
```

## Run shell
```bash
# Scala
/opt/apache-spark/bin/spark-shell # --master "local[2]"

# Python
/opt/apache-spark/bin/pyspark # --master "local[2]"

# R
/opt/apache-spark/bin/sparkR # --master "local[2]"
```

## Example
```bash
# Scala
/opt/apache-spark/bin/run-example SparkPi 10
# Python
/opt/apache-spark/bin/spark-submit /opt/apache-spark/examples/src/main/r/dataframe.R 10
# R
/opt/apache-spark/bin/spark-submit /opt/apache-spark/examples/src/main/python/pi.py 10
```

## DATASETS example
```scala
val textFile = spark.read.textFile("/user/cloudera/GitHub-Profile.md")
textFile.count()
textFile.first()
val linesWithSpark = textFile.filter(line => line.contains("Put"))
textFile.filter(line => line.contains("Put")).count() // How many lines contain "Put"?
```
## Find the line with most words
```scala
val textFile = spark.read.textFile("/user/cloudera/GitHub-Profile.md")
textFile.map(line => line.split(" ").size).reduce((a, b) => if (a > b) a else b)

// Alternative
textFile.map(line => line.split(" ").size).reduce((a, b) => Math.max(a, b))
```

## Caching
```scala
val textFile = spark.read.textFile("/user/cloudera/GitHub-Profile.md")
val linesWithSpark = textFile.filter(line => line.contains("Spark"))
linesWithSpark.cache()
linesWithSpark.count()
linesWithSpark.count()
```