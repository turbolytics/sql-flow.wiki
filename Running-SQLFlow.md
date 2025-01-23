

# Enable Prometheus Metrics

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
python3 cmd/sql-flow.py run $(pwd)/dev/config/examples/basic.agg.mem.yml --metrics=prometheus

2025-01-18 18:41:39,733 [INFO] Starting Prometheus metrics server: http://localhost:8000
2025-01-18 18:41:40,022 [INFO] consumer loop starting
```

# Debug SQL Table State 
SQLFlow includes an HTTP Debug endpoint:

```
run $(pwd)/dev/config/examples/tumbling.window.yml --with-http-debug
```

SQLFlow can be queried directly for its in-memory state, once the HTTP Debug endpoint is enabled:

```
curl 'localhost:5000/debug?sql=select%20%2A%20from%20agg_cities_count%3B'
[]
```

This endpoint is most useful for tumbling window pipelines, since they maintain a state outside of the individual processing pipeline. This debug endpoint is essential for debugging window aggregation logic.