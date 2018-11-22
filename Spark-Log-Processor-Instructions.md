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

Run HeapUsageCPUPlotter to parse custom logs created by instrumenting Spark's Executor backend. The instrumentation collects GC memory pool usage, offheap memory usage, RSS memory, and CPU usage. The program generates plots showing resource usage on each Spark executor.
```bash
cd ~/global_log/sparklogprocessor/;
mvn exec:java -e -Dexec.mainClass="edu.duke.globallog.sparklogprocessor.HeapUsageCPUPlotter" -Dexec.args="application_1446415553019_0009"
```

Run MemoryCPUPlotter to parse custom logs created by instrumenting Spark's Executor backend. The instrumentation collects RSS memory and CPU usage for Spark executor, DataNode, and NodeManager processes. The program generates plots showing resource usage on each Spark executor.
```bash
cd ~/global_log/sparklogprocessor/;
mvn exec:java -e -Dexec.mainClass="edu.duke.globallog.sparklogprocessor.MemoryCPUPlotter" -Dexec.args="application_1446415553019_0009"
```

Apply white box model to recommend a configuration. Arguments are:
1. **appId** of the profiled application
2. **heapMB** of the profiled application
2. **maxCores** used in the profiled application
3. **NewRatio** used in the profiled application
4. **CacheHitRatio** observed in the profiled application (optional)
5. **DataSpillageFraction** observed in the profiled application (optional)
```
cd ~/global_log/sparklogprocessor/;
mvn exec:java -e -Dexec.cleanupDaemonThreads=false -Dexec.mainClass="edu.duke.globallog.sparklogprocessor.SimpleWhiteBoxModel" -Dexec.args="application_1537883326010_1183 4404 2 2 0.77 1"
```

Test clustering of metrics using the program `TestRelM`. The command line arguments include: 
1. **mode** -> <single, stage, config>,
2. **directory** -> path to store results at
```bash
cd ~/global_log/sparklogprocessor/;
mvn exec:java -e -Dexec.cleanupDaemonThreads=false -Dexec.mainClass="edu.duke.globallog.sparklogprocessor.TestRelM" -Dexec.args="config config-results"
```
Please refer to project sparkMemoryProfiler under global_log for more details on the instrumentation.