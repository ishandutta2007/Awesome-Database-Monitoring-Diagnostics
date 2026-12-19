<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Database Monitoring & Diagnostics - Real-Time Observability, Query Analytics & Telemetry" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Monitoring-Diagnostics/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Database-Monitoring-Diagnostics?style=social" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗄️ Awesome Database Monitoring & Diagnostics

## 🚀 Top Database Monitoring, Observability & Diagnostics Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Real-Time Database Observability, Slow Query & Wait-Event Diagnostics, Replication Lag Tracking, Resource Telemetry, eBPF Profiling & Automated Health Alerting*  

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Monitoring & Diagnostics**. These tools provide real-time visibility into database throughput, query latency percentiles, lock contention and blocking chains, buffer pool/cache hit ratios, replication lag, disk IOPS saturation, and automated anomaly diagnostics across PostgreSQL, MySQL, MariaDB, MongoDB, Redis, Valkey, SQL Server, Oracle, and cloud-native databases.

**Examples** include Datadog DBM, MongoDB Atlas Monitoring, Dynatrace, Grafana Cloud, New Relic, SolarWinds DPM, Redgate SQL Monitor, Percona PMM, Prometheus, Grafana, and Netdata.

**Open-source emphasis**: This section is heavily expanded with major active projects for self-hosting, full-stack database observability suites, Prometheus metric exporters, eBPF zero-instrumentation profilers, real-time terminal monitors, and diagnostic log analyzers — ideal for DBAs, SREs, platform engineers, and backend developers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global database monitoring software market is valued at roughly **$2.8B–$3.8B** (within a broader observability platform market of **$3B–$11B+**) and is projected to grow at ~13%–19% CAGR toward $8B–$19B over the next decade. The sector is **moderately fragmented**: while a handful of unified observability giants (Datadog, Dynatrace, New Relic, Grafana) and major database vendors hold significant enterprise mindshare, hundreds of specialized database-native tools (Redgate, SolarWinds, pganalyze) and open-source projects (Prometheus, Percona PMM) compete actively across niche engines and workloads.

## ☁️ SaaS / Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Datadog Database Monitoring (DBM)](https://datadoghq.com)** | Cloud-native database observability platform correlating normalized query performance metrics, explain plans, lock waits, and host telemetry directly with distributed APM traces. | **$70–$84/host/month** (DBM add-on) + **$15–$27/host/month** (Infrastructure Monitoring) | **14-day free trial** with full DBM access; permanent free tier covers up to **5 infrastructure hosts** (excludes DBM) | **~$60B–$67.5B Market Cap** (~$4.28B TTM Revenue) |
| **[MongoDB Atlas Monitoring & Real-Time Performance Panel](https://mongodb.com)** | Built-in observability and diagnostics suite for MongoDB Atlas offering real-time operation counters, WiredTiger cache telemetry, slow query profiling, replica set lag graphs, and customizable threshold alerts. | **Flex tier: $8–$30/month** (5 GB); dedicated production clusters start at **M10** | **Free forever (M0)**: **512 MB** storage, shared vCPU/RAM, **500** connections, ~**100 ops/sec**, no automated backups | **~$19B–$21B Market Cap** (~$2.46B–$2.94B Revenue) |
| **[Dynatrace Database Observability](https://dynatrace.com)** | AI-powered monitoring platform offering automatic database topology discovery, end-to-end transaction tracing, statement-level latency analysis, and automated root-cause diagnostics. | **$0.04/host-hour** (~$29/host/month) for Infrastructure Monitoring; **$0.01/memory-GiB-hour** for Full-Stack | **14-day free trial** of the unified observability platform (no permanent free tier) | **~$13B–$14.5B Market Cap** |
| **[Grafana Cloud (Database Observability)](https://grafana.com)** | Managed observability stack combining pre-built database dashboards, Prometheus/Mimir metrics, Loki slow-log aggregation, and Grafana Database Observability for PostgreSQL, MySQL, and MongoDB. | **Pro: $19/month** base + **$0.07/host-hour** (~$51/host/month) for Database Observability | **Free forever**: **10,000** active metric series, **50 GB** logs, **50 GB** traces, **50 GB** profiles (14-day retention), **3** users, ~**2,232** DB host-hours (~3 hosts) | **~$9B Valuation** ($600M+ ARR) |
| **[New Relic Database Monitoring](https://newrelic.com)** | Full-stack observability solution delivering slow query traces, wait-state breakdowns, database instance health dashboards, and AI-driven anomaly detection across SQL and NoSQL engines. | **$0.40/GB** data ingest beyond free tier ($0.60/GB for Data Plus) + user seat licensing | **Free forever**: **100 GB/month** data ingest (metrics, events, logs, traces), **1** full platform user, **unlimited** basic users | **~$6.5B Acquisition Valuation** (~$970M TTM Revenue) |
| **[SolarWinds Database Performance Monitor (DPM)](https://solarwinds.com)** | SaaS database monitoring and diagnostics platform providing second-by-second query latency metrics, execution plan inspection, and system health diagnostics for MySQL, PostgreSQL, MongoDB, and Redis. | **~$70–$142/instance/month** (SaaS DPM); DPA licenses start around **$1,699+/instance** | **14-day to 30-day free trial** with full query analysis and wait-time analytics (no permanent free tier) | **~$3.2B Market Cap** (~$796M+ Annual Revenue) |
| **[Redgate SQL Monitor](https://red-gate.com)** | Comprehensive performance monitoring and diagnostics solution for SQL Server, PostgreSQL, MySQL, and Oracle featuring real-time wait statistics, deadlock graphs, and capacity forecasting. | **$1,233–$1,500/server/year** (1–4 servers); **$1,170/server/year** (5–9 servers) | **14-day free trial** for self-hosted and SaaS variants (no credit card required) | **$100M+ ARR** (PE-backed by Bregal Sagemount; valuation undisclosed) |
| **[Percona Monitoring and Management (PMM - Enterprise / Managed)](https://percona.com)** | Enterprise-supported distribution of Percona's observability platform uniting real-time infrastructure dashboards, Query Analytics (QAN), and automated database security/health advisors. | **Free open-source software**; commercial enterprise support/managed services (ExpertOps) priced per-node | **Free forever (FOSS)**: **unlimited** nodes, queries, and database engines (MySQL, PostgreSQL, MongoDB, Valkey) | **Privately Held** (PE/VC-backed; revenue & valuation undisclosed) |
| **[Studio 3T (Server Status & Current Operations Diagnostics)](https://studio3t.com)** | Visual MongoDB IDE and diagnostics suite featuring real-time server status charts, active operation (`currentOp`) inspection, lock/connection monitors, and visual explain plans. | **$129/user/year** (Core); **$249/user/year** (Pro); **$499/user/year** (Enterprise) | **14-day free trial** with full enterprise IDE access; lightweight **Community/Free edition** with basic querying | **Privately Held** (Redgate ecosystem; revenue & valuation undisclosed) |
| **[pganalyze](https://pganalyze.com)** | Specialized PostgreSQL monitoring and diagnostics platform tracking vacuum/autovacuum behavior, table bloat, replication lag, `EXPLAIN` plans, and buffer cache efficiency. | **$149/month** (Production, 1 server); **$399/month** (Scale, up to 4 servers, +$100/server) | **14-day free trial** across paid cloud plans (no permanent free tier) | **~$880K est. ARR** (Privately held / bootstrapped; valuation undisclosed) |



## 🛠️ Open-Source GitHub Projects

All open-source projects below are sorted by GitHub Stars_Count (descending):

- **[Netdata (`netdata/netdata`)](https://github.com/netdata/netdata)** [![GitHub Repo stars](https://img.shields.io/github/stars/netdata/netdata?style=social&color=white)](https://github.com/netdata/netdata/stargazers)  
  Real-time, zero-configuration open-source monitoring agent collecting per-second high-resolution metrics and automated anomaly alerts for PostgreSQL, MySQL, MongoDB, Redis, Cassandra, and ClickHouse.

- **[Grafana (`grafana/grafana`)](https://github.com/grafana/grafana)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/grafana?style=social&color=white)](https://github.com/grafana/grafana/stargazers)  
  Leading open-source observability and visualization platform offering rich interactive dashboards, alerting rules, and log/trace correlation for every major database engine.

- **[Prometheus (`prometheus/prometheus`)](https://github.com/prometheus/prometheus)** [![GitHub Repo stars](https://img.shields.io/github/stars/prometheus/prometheus?style=social&color=white)](https://github.com/prometheus/prometheus/stargazers)  
  CNCF graduated open-source time-series monitoring system and alerting engine serving as the standard metrics backend for scraping database exporters across cloud and bare-metal clusters.

- **[SigNoz (`SigNoz/signoz`)](https://github.com/SigNoz/signoz)** [![GitHub Repo stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  Open-source OpenTelemetry-native APM and observability platform providing database query latency tracking, slow query tracing, and infrastructure metrics in a single pane.

- **[Apache SkyWalking (`apache/skywalking`)](https://github.com/apache/skywalking)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/skywalking?style=social&color=white)](https://github.com/apache/skywalking/stargazers)  
  Open-source APM and observability platform with dedicated database monitoring, slow SQL analysis, and distributed tracing across MySQL, PostgreSQL, Redis, and MongoDB.

- **[VictoriaMetrics (`VictoriaMetrics/VictoriaMetrics`)](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub Repo stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Fast, resource-efficient open-source time-series database and Prometheus drop-in replacement ideal for storing high-cardinality database monitoring metrics at scale.

- **[pgHero (`ankane/pghero`)](https://github.com/ankane/pghero)** [![GitHub Repo stars](https://img.shields.io/github/stars/ankane/pghero?style=social&color=white)](https://github.com/ankane/pghero/stargazers)  
  Lightweight, open-source performance and diagnostics dashboard for PostgreSQL surfacing long-running queries, blocking locks, missing/unused indexes, replication lag, and table bloat.

- **[Coroot (`coroot/coroot`)](https://github.com/coroot/coroot)** [![GitHub Repo stars](https://img.shields.io/github/stars/coroot/coroot?style=social&color=white)](https://github.com/coroot/coroot/stargazers)  
  Open-source eBPF-based observability and diagnostics platform that automatically discovers database dependencies, tracks query latency, detects lock contention, and highlights replication lag with zero instrumentation.

- **[Orchestrator (`openark/orchestrator`)](https://github.com/openark/orchestrator)** [![GitHub Repo stars](https://img.shields.io/github/stars/openark/orchestrator?style=social&color=white)](https://github.com/openark/orchestrator/stargazers)  
  Battle-tested open-source MySQL high-availability and replication topology visualizer/manager offering automated failure detection, lag diagnostics, and safe master failover.

- **[OpenTelemetry Collector (`open-telemetry/opentelemetry-collector-contrib`)](https://github.com/open-telemetry/opentelemetry-collector-contrib)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-collector-contrib?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-collector-contrib/stargazers)  
  Vendor-neutral open-source telemetry pipeline with native receivers for PostgreSQL, MySQL, MongoDB, Redis, Elasticsearch, and SQL Server to unify metrics and traces.

- **[Uptrace (`uptrace/uptrace`)](https://github.com/uptrace/uptrace)** [![GitHub Repo stars](https://img.shields.io/github/stars/uptrace/uptrace?style=social&color=white)](https://github.com/uptrace/uptrace/stargazers)  
  Open-source OpenTelemetry APM backed by ClickHouse for analyzing slow SQL queries, database spans, metrics, and logs with low storage overhead.

- **[redis_exporter (`oliver006/redis_exporter`)](https://github.com/oliver006/redis_exporter)** [![GitHub Repo stars](https://img.shields.io/github/stars/oliver006/redis_exporter?style=social&color=white)](https://github.com/oliver006/redis_exporter/stargazers)  
  Comprehensive open-source Prometheus exporter for Redis and Valkey tracking memory fragmentation, keyspace hits/misses, eviction rates, connected clients, and cluster health.

- **[postgres_exporter (`prometheus-community/postgres_exporter`)](https://github.com/prometheus-community/postgres_exporter)** [![GitHub Repo stars](https://img.shields.io/github/stars/prometheus-community/postgres_exporter?style=social&color=white)](https://github.com/prometheus-community/postgres_exporter/stargazers)  
  Official community Prometheus exporter for PostgreSQL collecting detailed metrics on connections, locks, replication lag, checkpoints, background writer stats, and custom SQL queries.

- **[pg_activity (`dalibo/pg_activity`)](https://github.com/dalibo/pg_activity)** [![GitHub Repo stars](https://img.shields.io/github/stars/dalibo/pg_activity?style=social&color=white)](https://github.com/dalibo/pg_activity/stargazers)  
  Interactive `top`-like terminal utility for real-time PostgreSQL diagnostics, displaying active queries, wait events, blocking PIDs, CPU/RAM usage, and I/O throughput.

- **[mysqld_exporter (`prometheus/mysqld_exporter`)](https://github.com/prometheus/mysqld_exporter)** [![GitHub Repo stars](https://img.shields.io/github/stars/prometheus/mysqld_exporter?style=social&color=white)](https://github.com/prometheus/mysqld_exporter/stargazers)  
  Official Prometheus exporter for MySQL and MariaDB exposing InnoDB buffer pool metrics, replication status, slow queries, thread states, and handler counters.

- **[Percona Toolkit (`percona/percona-toolkit`)](https://github.com/percona/percona-toolkit)** [![GitHub Repo stars](https://img.shields.io/github/stars/percona/percona-toolkit?style=social&color=white)](https://github.com/percona/percona-toolkit/stargazers)  
  Essential open-source command-line diagnostics suite (`pt-stalk`, `pt-summary`, `pt-deadlock-logger`) for MySQL and MariaDB capturing forensic system snapshots during transient performance stalls and logging InnoDB deadlocks.

- **[mongodb_exporter (`percona/mongodb_exporter`)](https://github.com/percona/mongodb_exporter)** [![GitHub Repo stars](https://img.shields.io/github/stars/percona/mongodb_exporter?style=social&color=white)](https://github.com/percona/mongodb_exporter/stargazers)  
  High-detail open-source Prometheus exporter maintained by Percona for MongoDB capturing WiredTiger storage engine metrics, replica set oplog/lag stats, sharding metrics, and `serverStatus`.

- **[Percona Monitoring and Management (`percona/pmm`)](https://github.com/percona/pmm)** [![GitHub Repo stars](https://img.shields.io/github/stars/percona/pmm?style=social&color=white)](https://github.com/percona/pmm/stargazers)  
  Flagship open-source database monitoring and diagnostics platform combining Prometheus/VictoriaMetrics, Grafana, and deep Query Analytics (QAN) for MySQL, PostgreSQL, MongoDB, and Valkey.

- **[pgwatch (`cybertec-postgresql/pgwatch`)](https://github.com/cybertec-postgresql/pgwatch)** [![GitHub Repo stars](https://img.shields.io/github/stars/cybertec-postgresql/pgwatch?style=social&color=white)](https://github.com/cybertec-postgresql/pgwatch/stargazers)  
  Flexible, self-contained open-source PostgreSQL metrics monitor and diagnostics dashboard supporting Prometheus, PostgreSQL, and InfluxDB storage backends with pre-built Grafana views.

- **[innotop (`innotop/innotop`)](https://github.com/innotop/innotop)** [![GitHub Repo stars](https://img.shields.io/github/stars/innotop/innotop?style=social&color=white)](https://github.com/innotop/innotop/stargazers)  
  Real-time terminal-based diagnostics monitor for MySQL and InnoDB showing currently executing queries, lock waits, transaction lists, I/O threads, and buffer pool activity.

- **[pg_stat_monitor (`percona/pg_stat_monitor`)](https://github.com/percona/pg_stat_monitor)** [![GitHub Repo stars](https://img.shields.io/github/stars/percona/pg_stat_monitor?style=social&color=white)](https://github.com/percona/pg_stat_monitor/stargazers)  
  Advanced PostgreSQL query performance and diagnostics extension tracking execution time histograms, wait events, client IPs, and query plans across time buckets.

- **[PoWA (`powa-team/powa-web`)](https://github.com/powa-team/powa-web)** [![GitHub Repo stars](https://img.shields.io/github/stars/powa-team/powa-web?style=social&color=white)](https://github.com/powa-team/powa-web/stargazers)  
  Open-source PostgreSQL Workload Analyzer aggregating `pg_stat_statements`, `pg_qualstats`, and `pg_stat_kcache` into unified workload graphs and tuning advice.

- **[pgBadger (`dalibo/pgbadger`)](https://github.com/dalibo/pgbadger)** [![GitHub Repo stars](https://img.shields.io/github/stars/dalibo/pgbadger?style=social&color=white)](https://github.com/dalibo/pgbadger/stargazers)  
  High-speed open-source PostgreSQL log analyzer that parses database logs into interactive HTML diagnostic reports detailing slow queries, checkpoints, temporary file spills, and lock waits.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Monitoring-Diagnostics&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Monitoring-Diagnostics&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Database Monitoring & Diagnostics**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your DBA, SRE, and engineering teams

<a href="https://github.com/sponsors/ishandutta2007"><img src="https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Sponsor%20on%20GitHub-ff69b4?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub" /></a>
