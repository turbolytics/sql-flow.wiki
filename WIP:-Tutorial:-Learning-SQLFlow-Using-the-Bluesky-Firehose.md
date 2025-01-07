[SQLFlow](https://github.com/turbolytics/sql-flow) is a new stream processing engine powered by [DuckDB](https://www.linkedin.com/company/duckdb/). SQLFlow brings [DuckDB](https://www.linkedin.com/company/duckdb/) to streaming data. This means that end-users can run stateful stream processors and configure them using SQL. SQLFlow currently supports #kafka and websockets as datasources. The websocket support makes it trivial to execute SQL against the [Bluesky Social](https://www.linkedin.com/company/bluesky-pbc/) #firehose:



This post shows how to leverage SQLFlow to process the [Bluesky Firehose](https://docs.bsky.app/docs/advanced-guides/firehose).