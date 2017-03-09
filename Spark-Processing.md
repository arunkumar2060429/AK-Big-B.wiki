# 
* spark-shell:to launch sparkshell with scala context.

# To Launch spark-shell with scala context,hive context,sqlContext.

## * to launch sqlcontext with hive support:

* under etc/hive/conf there is file called hive-site.xml7/
* create a softlink for this file with the below command in spark conf dir
* sudo ln -s /etc/hive/conf/hive-site.xml /etc/spark/conf/hive-site.xml
* view /etc/spark/conf/hive-site.xml
* now run spark-shell --to launch sqlcontext with hive support(reason being executing through Hive support is,it converts into mapreducing)
* where as sqlcontext uses its own way of processing
* sqlContext.sql(select * from departments);--it will create RDD(collection of records in memory i.e data will be distributed in multiple nodes)
* sqlContext.sql(select * from departments).collect().foreach(printlin)---it gets all the records from Hive metastore and prints the records
* sqlContext.sql(select * from departments).count()

# Hadoop Certification - CCA - Setup Spark 1.2.1(2.1.0) on Quickstart VM

## search for spark 1.2.0 download and prebuilt for hadoop 2.1.0.
* file will be downloaded /home/cloudera/Downloads
* tar xzf spar tar file
* cd /home/cloudera/Downloads/spark-2.1.0-bin-hadoop2.7/conf---you will nt see any config file here,so conf file to be created

* from here if you start sparkshell-->it wont launch propperly since it cant access files
 once downloaded ,we need to create conference file.
*  cd /home/cloudera/Downloads/spark-2.1.0-bin-hadoop2.7/
*  bin/spark-shell-->to launh spark from downloaded version dir i.e 
* copy all the files from /etc/spark/ to home/cloudera/Downloads/spark-1.2.1-bin-hadoop2.4/conf
* cp -rf /etc/spark/conf/* .

# so that spark-shall can run,but all these files have refrences to older version since copied from other dir
*  vi **spark-defaults.conf**
* update the following
* spark.yarn.jar=local:/home/cloudera/Downloads/spark-1.4.0-bin-hadoop2.4/lib/**spark-assembly-1.2.1-hadoop2.4.0.jar**
* i.e cd /home/cloudera/Downloads/spark-1.2.1-bin-hadoop2.4/lib/spark-assembly-1.2.1-hadoop2.4.0.jar

# vi** classpath**
* #/usr/lib/hadoop-yarn/lib/spark-1.6.0-cdh5.8.0-yarn-shuffle.jar replace with
* /home/cloudera/Downloads/spark-1.2.1-bin-hadoop2.4/lib/**spark-1.2.1-yarn-shuffle.jar**

*  before starting spark,we need to make sure spark service is down in cloudera manager
*  thn run bin/spark-shell --master local

but to run with out issues,run with commenting the following lines

sc.textFile("/user/hive/warehouse/retail_ods.db/departments").collect().foreach(println)

**# to run pyspark**
*** bin/pyspark --master local**

* change the following settings as well file(/home/cloudera/Downloads/spark-1.2.1-bin-hadoop2.4/conf/spark-env.sh
* export SPARK_HOME=/home/cloudera/Downloads/spark-1.2.1-bin-hadoop2.4/

* Command to test"
* for recs in sc.textFile("/user/hive/warehouse/retail_ods.db/departments").collect():
* 	print(recs)

* in later version many versions ben introduced


* bin/spark-sql

* then execute the sql commands:show databases;
* show tables;

## running spark sql using HiveContext.
pyspark.sql import HiveContext

# **we can also connect remote data base using JDBC**
* to find the appropiate jar--->sudo find / -name "mysql-connector*.jar",we can use /usr/share/java/mysql--connector-java.jar"


# from pyspark.sql import HiveContext
* sqlContext = HiveContext(sc)--sc is spark context
* depts = sqlContext.sql("select * from departments")----depts is rdd here
* for rec in depts.collect():
*   print(rec)

# from pyspark.sql import SQLContext
* mysql-connector-java.jar needs to be searched(find / -name "mysql-connector-java.jar")
* pyspark --driver-class-path /usr/share/java/mysql-connector-java.jar
* os.environ['SPARK_CLASSPATH'] = "/usr/share/java/mysql-connector-java.jar"
* from pyspark.sql import SQLContext
* sqlContext = SQLContext(sc)
* jdbcurl = "jdbc:mysql://quickstart.cloudera:3306/retail_db?user=retail_dba&password=cloudera"
* df = sqlContext.load(source="jdbc", url=jdbcurl, dbtable="departments")
* for rec in df.collect():
*  print(rec)
* df.count()

# Submitting pyspark applications(saving the file in hdfs with py extension)
#Developing simple scala based applications for spark
#Save this to a file with py extension

* from pyspark import SparkContext, SparkConf
* conf = SparkConf().setAppName("pyspark")
* sc = SparkContext(conf=conf)
* dataRDD = sc.textFile("/user/cloudera/sqoop_import/departments")
* for line in dataRDD.collect():
*     print(line)
* dataRDD.saveAsTextFile("/user/cloudera/pyspark/departmentsTesting")

* #Run using this command
* #master local will run in spark native mode
* spark-submit --master local saveFile.py
* spark-submit --master yarn


# CCA - Pyspark - Reading and Saving Text Files

Load data from HDFS and write back to HDFS
# Load data from HDFS and storing results back to HDFS using Spark
* by default it tries to read data from HDFS
* from pyspark import SparkContext
* dataRDD = sc.textFile("/user/cloudera/sqoop_import/departments")
* for line in dataRDD.collect():
*     print(line)
* print(dataRDD.count())

* dataRDD.saveAsTextFile("/user/cloudera/pyspark/departments")

# Pyspark - Reading and Saving Sequence Files

