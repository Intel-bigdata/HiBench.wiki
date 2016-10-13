## The Flow of Testing
 Our testing framework consists of the following parts:
  
-  Data generator

> The role of `Data Generator` is to generate a steady stream of data to `Kafka Cluster`. The data are laebled with timestamp and the feed name is `Topic A`.

-  Kafka cluster

> Kafka is a message queue or messaging system. The `Topic A` is flowing from `Kafka Cluster` to `Test Cluster`.

-  Test cluster
> Get records(*Ra)* from `Kafka Cluster`, run some simple tests and generate records(*Rb*) of `Topic B`. The records consist of the timestamp of *Ra* and the time generation of Rb.  And asynchronously send *Rb* to `Kafka Cluster`.

-  Metrics reader
> Get records of `Topic B` from `Kafka Cluster`, calculate the time difference and generate reports.

## Getting Started for StreamingBench
1. Prerequirements
 
   Finish configuration described in [Getting Started](https://github.com/intel-hadoop/HiBench/wiki/Getting-Started).

   Download & setup ZooKeeper (3.3.3 is preferred).

   Download & setup Apache Kafka (0.8.1, scala version 2.10 is preferred).

   Download & setup Apache Storm (0.9.3 is preferred).

2. Zookeeper setup
   
   Edit the config file in zookeeper installation directory, please refer to conf/example/zookeeper for an example.

   Go to the install directory of Zookeeper, start Zookeeper with that config file.

   You may run `bin/zkCli.sh` to verify if zookeeper is working properly.

   Sometimes you may need to clean up the data inside zookeeper. First stop the server, then run "rm -rf /path/to/zookeeper/datadir" to clean the data dir. The directory is defined in your config file.

3. Kafka setup
   
   When configuring Kafka and topic count, we need to ensure disk won't become bottleneck. It is suggested to start several brokers in each kafka node, and configure each broker several disks. Different brokers in the same node may share disks but have their own directories in the same disk. Our topic count is 16 for each kafka node, that is, if the kafka cluster contains only 1 kafka node, then we create topics with 16 partitions. For environment with 3 kafka nodes, we create topics with 48 partitions.

   A typical set of kafka config files are config/serv1.properties till serv4.properties under kafka installation directory.

   Ensure zookeeper configured in the config/servX.properties is working properly

   To start 4 brokers on a node, go to the kafka install directory and run the following commands: "env JMX_PORT=10000  bin/kafka-server-start.sh config/serv1.properties" "env JMX_PORT=10001  bin/kafka-server-start.sh config/serv2.properties" "env JMX_PORT=10002  bin/kafka-server-start.sh config/serv3.properties" "env JMX_PORT=10003  bin/kafka-server-start.sh config/serv4.properties".

   To see if kafka brokers are registered in zookeeper, go to zookeeper install directory and run `bin/zkCli.sh` to start zookeeper client window and run `ls /brokers/ids`.

   Same with ZooKeeper, you may need to clean old data that's located in disks of kafka brokers. Just `rm -rf <all_data_path>` in all your kafka nodes and directories.

4. Spark setup

   All spark streaming related parameters can be defined in `conf/99-user_defined_properties.conf`.

   Param Name                     |  Param Meaning
   -------------------------------|------------------
   spark.executor.memory	      | available memory for Spark worker machines
   spark.serializer               | 
   spark.kryo.referenceTracking   | relevant to data encoding format
   spark.streaming.receiver.writeAheadLog.enable | whether to enable Write Ahead Log
   spark.streaming.blockQueueSize |size of streaming block queue

   Spark streaming can be deployed as YARN mode or standalone mode. For YARN mode, just set `hibench.spark.master` to `yarn-client`. For standalone mode, set it to `spark://spark_master_ip:port` and run `sbin/start-master.sh` in your spark home.

5. Storm setup
   
   The conf file is `conf/storm.yaml`. Basically we configure following params:

     Param Name                 | Param Meaning
     ---------------------------|---------------------------------------
     supervisor.slots.ports     | number of workers in one supervisor (we set 3 slots each supervisor)
     nimbus.childopts           | jvm size of nimbus
     supervisor.childopts       | jvm size of supervisor
     worker.childopts           | jvm size of worker
     topology.max.spout.pending | pending spout threads that can be tolerated
 
     Run `bin/storm nimbus` to start nimbus and `bin/storm ui` to setup storm ui
     Run `bin/storm supervisor` to start storm supervisors

6. HiBench setup
  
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

7. Run. 

	Usually you need to run the streaming data generation scripts to push data to kafka while running the streaming job. Please create the kafka topics first, generate the seed file and then generate the real data. You can run the following 3 scripts.

        workloads/stremingbench/prepare/initTopics.sh
        workloads/stremingbench/prepare/genSeedDataset.sh
        workloads/stremingbench/prepare/gendata.sh

    While the data are being sent to kafka, start the streaming job like Spark Streaming to process the data:

        workloads/stremingbench/spark/bin/run.sh
