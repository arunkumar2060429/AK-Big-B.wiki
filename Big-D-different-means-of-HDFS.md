# Welcome to the AK-Big-B wiki!
Big Data introduction:
Source: 👍  itversity.
# Current Architecture:
*  Standardization and consolidation is happening with the hardware(Server,storage,network) to cut down the costs.

* Storage is physically separated from servers.
* Storage Cluster:will have hard disks and pools can be created with the help hard disks.storage cluster is connected to network switch

* storage cluster is connected to data base servers through network switch
* high availability:if one of the database is down in the server,still application can access other data base server.
* fault tolerence:if any of the hard disk fails,still data base server can access other hard disks,since mutiple copies are available.

Load Balancing:connections ll be distributed across data base servers in the cluster.

Birds view:Application Servers-->Database server-->storage servers

# Evolution of Big data:
* GFS(Google File System):Distributed file system(Storage).
* Google Map Reduce:Distributed processing
* Google Big Table:after processing data dumped into Google big table and it will be used for indexing and searching.

# Characteristics of Big data:
* Volume
* Variety
* Velocity

# Big Data Eco System:
* Batch-Hadoop Eco system:
* -Map Reduce
* -Hive/Pig
* -Sqoop
* Operational(but not transnational)--No SQL Ecosystem
* -Cassandra
* -Hbase
* -Mongo DB

# Analytics and visualization
* -Sentiment Analysis
* -Statistical Analysis
* -Machine Learning and Natural Language Processing.
* Big Data Eco system -Advantages
* -Distributed Storage
* -Distributed Computing/Processing
*   Code Goes to the data(Data Locality)
* -Scalbility(Linear)
* -Low Cost Hardware
* -Low Licensing Cost

# Evolution of Hadoop Eco system :After Google was successful,they have published White Papers.
* 1. GFS to HDFS
* 2. Google Map-reduce to Hadoop Map Reduce
* 3. Big Table to H-Base

# use cases that can be addressed using Hadoop eco system
* ETL
* Real time reporting
* Batch Reporting
* Operational but not transnational

# Hadoop eco system tools/landscape:
# operational and real time data integration
* HBase
* ETL
*   -Map reduce,Hive/Pig Sqoop etc.
*    Hive/Pig/Sqoop leverages Mapreduce,whatever be the code you write that will be compiled into java based mapreducing.
* Reporting:for realtime reporting impala/Hbase can be used.
*   -Hive(Batch)
*   -Impala/Presto(Real time)
* Analytics API
*   -Map Reduce
*   -Other Frameworks
* Miscellaneous/Complementary tools
*   -Zoo Keeper(coordination services for master)
*   -Oozie(Workflow/scheduler)
*   -Chef/Puppet(automation for administrators)
*   -Vendor Specific Management tools(Cloud-era Manager,Horton-works Ambari etc)

****# No Sql Eco System:****
* Google Big Table
* Amazon Dynamo Db(Similar to Google Bug Table).
* Apache H-Base----Based on Google Big Table Hbase shaped up
* Apache Casandra--people came out of Amazon and developed Casandra.Facebook using it now.Casandra(hybrid i.e Hbase + Dynamo DB).
* Mongo DB

Hbase and Casandra based on Key,Value pair.for Grouping,Aggregation etc java code needs to be written.
Mongo DB is better than Hbase,Cassandra for the development perspective.
facebook messenger deveoped using Hbase

# Use cases that can be addressed using no-SQL eco system:
* Operational but not transnational.
* Complements conventional RDBMS System
* no-SQL is generally not a substitute for transnational system
* Facebook messenger is implemented using Hbase.

Analytics and visualisation:
Use Cases that can be addressed:
* Statistical Analysis
* Machine learning and Natural language Processing.
* Conventional Reporting(BO,Cognos,Microstrategy)
Eco System Tools:
-Datameer
-Tableau
-R(in memory statistical analytics tool)

# Use case(Email Campaign):
* Customer data needs to be stored real time
* customer data can be hundreds of millions.
* for every campaign email have to be pushed to all customers.
* customer have to be uniquely identified to avoid sending multiple coupons to same recipient. 

#  Use case(Email Campaign):Big Data eco System:
* Storage
* -Distributed Storage(HDFS,CFS,GFS etc).
* -Processing
* -Operational(Hbase,Cassandra)
Data storage is operational - for example customers might have to stored in realtime.
#Batch(Map Reduce,Hive/Pig)
* Email campaigning is Batch
* Map reduce can be integrated with Email Notification to push the campaigning
* customer vaidation can be done in batch. 

# Big Data Eco System:
ODS and EDW can be shared on the same hadoop cluster.

Realtime/Batch Data integration
-Flume(to get data from logs)
-Use Hbase Layer
ETL
* -Leverage mapreducing capabilities
* -sqoop to get data from relational db's
* -Hive/Pig-To process/transform data from as per reporting requirements
* Reporting/Visulaization:
* -Reporting can be done either directly from Hadoop / seperate data base.





















 










