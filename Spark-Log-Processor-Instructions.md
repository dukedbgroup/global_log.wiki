Compile:
```bash
cd global_log/sparklogprocessor/
mvn compile
```

Run FlattenTaskMetrics to parse a Spark event log, extract task metrics, and store them in a mysql table identified by (appId, taskId, attemptId):
```bash
cd global_log/sparklogprocessor/
mvn exec:java -e -Dexec.mainClass="edu.duke.globallog.sparklogprocessor.FlattenTaskMetrics" -Dexec.args="hdfs://master:9000/sparkEventLog/application_1446415553019_0008_1"
```

Run ApplicationHeapUsagePlotter to parse custom logs created by instrumenting Spark's Executor backend using JMX. The program generates plots showing memory heap usage on each Spark executor.
```bash
cd ~/global_log/sparklogprocessor/;
mvn exec:java -e -Dexec.mainClass="edu.duke.globallog.sparklogprocessor.ApplicationHeapUsagePlotter" -Dexec.args="~/heap-logs/application_1446415553019_0009"
```
Please refer to project sparkMemoryProfiler under global_log for more details on the instrumentation.