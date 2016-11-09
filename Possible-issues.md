### Possible issues ###

Note: this is for HiBench 5.0

1. Running with CDH/MR1:

   For a tarball deployed CDH/MR1, please recreate symlink file `hadoop-*-cdh*/share/hadoop/mapreduce` to point to correct folder:

          cd share/hadoop
          rm mapreduce
          ln -s mapreduce1 mapreduce

2. Running Spark/Python, MLLib related workloads:

   You'll need to install numpy (version > 1.4) in master & all slave nodes.

   For CentOS(6.2+):

     `yum install numpy`

   For Ubuntu/Debian:

     `aptitude install python-numpy`
