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



