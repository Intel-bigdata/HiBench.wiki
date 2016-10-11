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
