用的是 boot2docker
```
$ boot2docker up
$ boot2docker ssh
$ docker run -it -p 8088:8088 -p 8042:8042 -p 4040:4040 -h sandbox sequenceiq/spark:1.6.0 bash
bash-4.1# MASTER=spark://spark-master-host:7077 pyspark
```