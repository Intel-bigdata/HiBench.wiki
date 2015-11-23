### Getting Started Without StreamingBench ###

1. System setup.

     Setup JDK, Hadoop-YARN, Spark runtime environment properly.

     Install thrift to `/usr/bin/thrift`

     Download/checkout HiBench benchmark suite

     Run `<HiBench_Root>/bin/build-all.sh` to build HiBench.

     Note: Begin from HiBench V4.0, HiBench will need python 2.x(>=2.6) .

2. [HiBench Configurations.](#hibenchconf)

     For minimum requirements: create & edit `conf/99-user_defined_properties.conf`：

          cd conf
          cp 99-user_defined_properties.conf.template 99-user_defined_properties.conf

     And Make sure below properties has been set:

          hibench.hadoop.home      The Hadoop installation location
          hibench.spark.home       The Spark installation location
          hibench.hdfs.master      HDFS master
          hibench.spark.master     SPARK master

     Note: For YARN mode, set `hibench.spark.master` to `yarn-client`. (`yarn-cluster` is not supported yet)

     To run HiBench on HDP, please specify `hibench.hadoop.mapreduce.home` to the mapreduce home, normally it should be "/usr/hdp/current/hadoop-mapreduce-client". Also please specify `hibench.hadoop.release` to "hdp".

3. Run

   Execute the `<HiBench_Root>/bin/run-all.sh` to run all workloads with all language APIs with `large` data scale.

4. View the report:

   Goto `<HiBench_Root>/report` to check for the final report:
      - `report/hibench.report`: Overall report about all workloads.
      - `report/<workload>/<language APIs>/bench.log`: Raw logs on client side.
      - `report/<workload>/<language APIs>/monitor.html`: System utilization monitor results.
      - `report/<workload>/<language APIs>/conf/<workload>.conf`: Generated environment variable configurations for this workload.
      - `report/<workload>/<language APIs>/conf/sparkbench/<workload>/sparkbench.conf`: Generated configuration for this workloads, which is used for mapping to environment variable.
      - `report/<workload>/<language APIs>/conf/sparkbench/<workload>/spark.conf`: Generated configuration for spark.

   [Optional] Execute `<HiBench root>/bin/report_gen_plot.py report/hibench.report` to generate report figures.

   Note: `report_gen_plot.py` requires `python2.x` and `python-matplotlib`.

---