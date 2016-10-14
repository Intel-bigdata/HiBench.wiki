## The Flow of Testing
 Our testing framework consists of the following parts:
  
-  Data generator
> The role of `Data Generator` is to generate a steady stream of data to `Kafka Cluster`. The data are laebled with timestamp and the feed name is `Topic A`.

-  Kafka cluster
> Kafka is a message queue or messaging system. The `Topic A` is flowing from `Kafka Cluster` to `Test Cluster`.

-  Test cluster
> Get records(*Ra)* from `Kafka Cluster`, run some simple tests and generate records(*Rb*) of `Topic B`. The records consist of the timestamp of *Ra* and the time generation of *Rb*.  And asynchronously send *Rb* to `Kafka Cluster`.

-  Metrics reader
> Get records of `Topic B` from `Kafka Cluster`, calculate the time difference and generate reports.

## Getting Started for StreamingBench
### Prerequirements
 
   After you finished configuration described in [Getting Started](https://github.com/intel-hadoop/HiBench/wiki/Getting-Started), the following steps are necessary:

   * Download & setup [ZooKeeper](http://zookeeper.apache.org/) (3.4.8 is preferred).

   * Download & setup [Apache Kafka](http://kafka.apache.org/) (0.8.2.2, scala version 2.10 is preferred).
  
   *You can choose the framework you want to test.*

   * Download & setup [Apache Spark](http://spark.apache.org/) (1.6.1, scala version 2.11 is preferred).

   * Download & setup [Apache Storm](http://storm.apache.org/) (1.0.1 is preferred).

   * Download & setup [Apache Flink](http://flink.apache.org/) (1.0.3 is prefered).

   * Download & setup [Apache Gearpump](http://gearpump.apache.org/) (0.8.1 is prefered)

   * Download & setup [Apache Samza](http://samza.apache.org/) (For running Samza, Hadoop YARN cluster is needed)

### HiBench setup
  
   Streaming workloads is defined in `workloads/streambench/conf/10-streamingbench-userdefine.conf`.
         
     Param Name                 | Param Meaning
     ---------------------------|---------------------------------------
     hibench.streambench.testCase   | the name of testcase (identity, repartition, wordcount, fixwindow)
     hibench.streambench.debugMode | wether to choose debug mode
     hibench.streambench.kafka.consumerGroup | kafka consuer group
     hibench.streambench.kafka.topicPartitions | the partitions of topic
     hibench.streambench.datagen.intervalSpan  |  interval for generating data        
     hibench.streambench.datagen.recordsPerInterval | the number of records generated per interval
     hibench.streambench.datagen.recordLength  |  length of each record      
     hibench.streambench.datagen.producerNumber  |  the number of data producer
     hibench.streambench.spark.batchInterval  | the batch interval of spark streaming
     hibench.spark.master  | the master url of spark
     spark.executor.memory  |  the memory of spark executor
     hibench.streambench.flink.parallelism  |   the parallelism of flink 
     hibench.streambench.flink.bufferTimeout  |  
     hibench.streambench.storm.ackon  |  ack mode on/off for storm
     hibench.streambench.storm.worker_count |  the number of worker
     hibench.streambench.storm.spout_threads  |  the number of threads of spout
     hibench.streambench.storm.bolt_threads   |  the number of threads of bolt
     hibench.streambench.gearpump.parallelism   | the parallelism of storm
     hibench.streambench.gearpump.executors  | the number of executors

### Run. 

Usually you need to run the streaming data generation scripts to push data to kafka while running the streaming job. Please create the kafka topics first, generate the seed file and then generate the real data. You can run the following 3 scripts.

```
  workloads/stremingbench/prepare/initTopics.sh
  workloads/stremingbench/prepare/genSeedDataset.sh
  workloads/stremingbench/prepare/gendata.sh
```
While the data are being sent to kafka, start the streaming job like Spark Streaming to process the data:

```
  workloads/stremingbench/spark/bin/run.sh
```

### View the report.