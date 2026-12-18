# Awesome-Database-Monitoring-Diagnostics
# Awesome-Database-Monitoring-Diagnostics

# Top Database Monitoring & Diagnostics Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Real-Time Database Observability, Slow Query & Wait-Event Diagnostics, Replication Lag Tracking, Resource Telemetry & Automated Health Alerting*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Monitoring & Diagnostics**. These tools provide real-time visibility into database throughput, query latency percentiles, lock contention and blocking chains, buffer pool/cache hit ratios, replication lag, disk IOPS saturation, and automated anomaly diagnostics across relational, NoSQL, key-value, and cloud-native databases.

**Examples** include MongoDB Monitoring and Diagnostics, Datadog DBM, New Relic, Dynatrace, SolarWinds DPM, Percona PMM, Prometheus, Grafana, Studio 3T, and Redgate (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, full-stack database observability suites, Prometheus metric exporters, eBPF zero-instrumentation profilers, real-time terminal monitors, and diagnostic log analyzers — ideal for DBAs, SREs, platform engineers, and backend developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas Monitoring & Real-Time Performance Panel](https://mongodb.com)**  
  Built-in observability and diagnostics suite for MongoDB Atlas offering real-time operation counters, WiredTiger cache telemetry, slow query profiling, replica set lag graphs, and customizable threshold alerts.

- **[Datadog Database Monitoring (DBM)](https://datadoghq.com)**  
  Cloud-native database observability platform correlating normalized query performance metrics, explain plans, lock waits, and host telemetry directly with distributed APM traces.

- **[New Relic Database Monitoring](https://newrelic.com)**  
  Full-stack observability solution delivering slow query traces, wait-state breakdowns, database instance health dashboards, and AI-driven anomaly detection across SQL and NoSQL engines.

- **[Dynatrace Database Observability](https://dynatrace.com)**  
  AI-powered monitoring platform offering automatic database topology discovery, end-to-end transaction tracing, statement-level latency analysis, and automated root-cause diagnostics.

- **[SolarWinds Database Performance Monitor (DPM)](https://solarwinds.com)**  
  SaaS database monitoring and diagnostics platform providing second-by-second query latency metrics, execution plan inspection, and system health diagnostics for MySQL, PostgreSQL, MongoDB, and Redis.

- **[Percona Monitoring and Management (PMM - Enterprise / Managed)](https://percona.com)**  
  Enterprise-supported distribution of Percona's observability platform uniting real-time infrastructure dashboards, Query Analytics (QAN), and automated database security/health advisors.

- **[Grafana Cloud (Database Observability)](https://grafana.com)**  
  Managed observability stack combining pre-built database dashboards, Prometheus/Mimir metrics, Loki slow-log aggregation, and Grafana Database Observability for PostgreSQL, MySQL, and MongoDB.

- **[Studio 3T (Server Status & Current Operations Diagnostics)](https://studio3t.com)**  
  Visual MongoDB IDE and diagnostics suite featuring real-time server status charts, active operation (`currentOp`) inspection, lock/connection monitors, and visual explain plans.

- **[Redgate SQL Monitor](https://red-gate.com)**  
  Comprehensive performance monitoring and diagnostics solution for SQL Server, PostgreSQL, MySQL, and Oracle featuring real-time wait statistics, deadlock graphs, and capacity forecasting.

- **[pganalyze](https://pganalyze.com)**  
  Specialized PostgreSQL monitoring and diagnostics platform tracking vacuum/autovacuum behavior, table bloat, replication lag, `EXPLAIN` plans, and buffer cache efficiency.

## Open-Source GitHub Projects

- **[Percona Monitoring and Management (PMM)](https://github.com)**  
  Flagship open-source database monitoring and diagnostics platform combining Prometheus/VictoriaMetrics, Grafana, and deep Query Analytics (QAN) for MySQL, PostgreSQL, MongoDB, and Valkey.

- **[Prometheus](https://github.com)**  
  CNCF graduated open-source time-series monitoring system and alerting engine serving as the standard metrics backend for scraping database exporters across cloud and bare-metal clusters.

- **[Grafana](https://github.com)**  
  Leading open-source observability and visualization platform offering rich interactive dashboards, alerting rules, and log/trace correlation for every major database engine.

- **[postgres_exporter (`prometheus-community/postgres_exporter`)](https://github.com)**  
  Official community Prometheus exporter for PostgreSQL collecting detailed metrics on connections, locks, replication lag, checkpoints, background writer stats, and custom SQL queries.

- **[mysqld_exporter (`prometheus/mysqld_exporter`)](https://github.com)**  
  Official Prometheus exporter for MySQL and MariaDB exposing InnoDB buffer pool metrics, replication status, slow queries, thread states, and handler counters.

- **[mongodb_exporter (`percona/mongodb_exporter`)](https://github.com)**  
  High-detail open-source Prometheus exporter maintained by Percona for MongoDB capturing WiredTiger storage engine metrics, replica set oplog/lag stats, sharding metrics, and `serverStatus`.

- **[redis_exporter (`oliver006/redis_exporter`)](https://github.com)**  
  Comprehensive open-source Prometheus exporter for Redis and Valkey tracking memory fragmentation, keyspace hits/misses, eviction rates, connected clients, and cluster health.

- **[Coroot](https://github.com)**  
  Open-source eBPF-based observability and diagnostics platform that automatically discovers database dependencies, tracks query latency, detects lock contention, and highlights replication lag with zero instrumentation.

- **[Netdata](https://github.com)**  
  Real-time, zero-configuration open-source monitoring agent collecting per-second high-resolution metrics and automated anomaly alerts for PostgreSQL, MySQL, MongoDB, Redis, Cassandra, and ClickHouse.

- **[pgHero](https://github.com)**  
  Lightweight, open-source performance and diagnostics dashboard for PostgreSQL surfacing long-running queries, blocking locks, missing/unused indexes, replication lag, and table bloat.

- **[pg_activity](https://github.com)**  
  Interactive `top`-like terminal utility for real-time PostgreSQL diagnostics, displaying active queries, wait events, blocking PIDs, CPU/RAM usage, and I/O throughput.

- **[pgwatch (formerly pgwatch2)](https://github.com)**  
  Flexible, self-contained open-source PostgreSQL metrics monitor and diagnostics dashboard supporting Prometheus, PostgreSQL, and InfluxDB storage backends with pre-built Grafana views.

- **[PoWA (PostgreSQL Workload Analyzer)](https://github.com)**  
  Open-source performance diagnostics suite for PostgreSQL aggregating `pg_stat_statements`, `pg_qualstats`, and `pg_stat_kcache` into unified workload graphs and tuning advice.

- **[pgBadger](https://github.com)**  
  High-speed open-source PostgreSQL log analyzer that parses database logs into interactive HTML diagnostic reports detailing slow queries, checkpoints, temporary file spills, and lock waits.

- **[Percona Toolkit (`pt-stalk`, `pt-summary`, `pt-deadlock-logger`)](https://github.com)**  
  Essential open-source command-line diagnostics suite for MySQL and MariaDB capturing forensic system snapshots during transient performance stalls and logging InnoDB deadlocks.

- **[innotop](https://github.com)**  
  Real-time terminal-based diagnostics monitor for MySQL and InnoDB showing currently executing queries, lock waits, transaction lists, I/O threads, and buffer pool activity.

- **[Orchestrator](https://github.com)**  
  Battle-tested open-source MySQL high-availability and replication topology visualizer/manager offering automated failure detection, lag diagnostics, and safe master failover.

- **[pg_stat_statements & pg_stat_monitor](https://github.com)**  
  Core PostgreSQL query performance and diagnostics extensions tracking execution time histograms, wait events, client IPs, and query plans across time buckets.

- **[OpenTelemetry Collector (`opentelemetry-collector-contrib`)](https://github.com)**  
  Vendor-neutral open-source telemetry pipeline with native receivers for PostgreSQL, MySQL, MongoDB, Redis, Elasticsearch, and SQL Server to unify metrics and traces.

- **[VictoriaMetrics](https://github.com)**  
  Fast, resource-efficient open-source time-series database and Prometheus drop-in replacement ideal for storing high-cardinality database monitoring metrics at scale.

### Additional Strong Open-Source Options
