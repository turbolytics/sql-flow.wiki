

# Enabling Prometheus Metrics

**Using Docker**

Add the `--metrics=prometheus` flag:

```
docker run -p19999:8000 -v $(pwd)/dev:/tmp/conf -v /tmp/sqlflow:/tmp/sqlflow -e SQLFLOW_KAFKA_BROKERS=host.docker.internal:29092 turbolytics/sql-flow:latest run /tmp/conf/config/examples/basic.agg.mem.yml --metrics=prometheus

2025-01-18 23:54:30,780 [INFO] Starting Prometheus metrics server: http://localhost:8000
2025-01-18 23:54:30,842 [INFO] consumer loop starting

curl localhost:19999
...
python_info{implementation="CPython",major="3",minor="11",patchlevel="11",version="3.11.11"} 1.0
# HELP process_virtual_memory_bytes Virtual memory size in bytes.
# TYPE process_virtual_memory_bytes gauge
process_virtual_memory_bytes 0.0
# HELP process_resident_memory_bytes Resident memory size in bytes.
# TYPE process_resident_memory_bytes gauge
...
```

**Locally**
```
python3 cmd/sql-flow.py run $(PWD)/dev/config/examples/basic.agg.mem.yml --metrics=prometheus

2025-01-18 18:41:39,733 [INFO] Starting Prometheus metrics server: http://localhost:8000
2025-01-18 18:41:40,022 [INFO] consumer loop starting
```