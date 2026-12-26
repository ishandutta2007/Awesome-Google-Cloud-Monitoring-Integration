# Awesome-Google-Cloud-Monitoring-Integration

# Top Google Cloud Monitoring Integration Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on GCP Cloud Monitoring (Stackdriver) Metrics & Logs Ingestion, OpenTelemetry Collectors, Prometheus Exporters, GKE Observability & GCP FinOps Cost Telemetry*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Google Cloud Monitoring Integrations**. These systems ingest, federate, visualize, and alert on telemetry across Google Cloud Platform (GCP) services—including Google Kubernetes Engine (GKE), Compute Engine, Cloud Run, BigQuery, Cloud SQL, Pub/Sub, Cloud Storage, and VPC Flow Logs—bridging Google Cloud Monitoring APIs, Cloud Logging Pub/Sub sinks, OpenTelemetry collectors, and GCP Billing exports into unified observability and FinOps platforms.

**Examples** include Datadog GCP Integration, Google Cloud Monitoring (Cloud Operations Suite), New Relic GCP Integration, Dynatrace GCP Integration, Grafana Cloud GCP, Splunk Observability Cloud, Sumo Logic, LogicMonitor, CloudZero, and Vantage (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for GCP metric exporters & OpenTelemetry agents (`OpenTelemetry Collector Contrib`, `Google Cloud Ops Agent`, `Stackdriver Exporter`, `Prometheus`, `Yet Another Cloudwatch/GCP Exporter`), GCP log sinks & routers (`Vector`, `Fluent Bit`, `Grafana Loki`, `OpenSearch`), visualization & alerting (`Grafana`, `VictoriaMetrics`, `SigNoz`, `HyperDX`), and open-source GCP FinOps & asset inventory (`OpenCost`, `CloudQuery`, `Steampipe / Powerpipe`, `Komiser`) — ideal for GCP cloud architects, SREs, DevOps engineers, and FinOps practitioners.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog GCP Integration](https://datadoghq.com)**  
  Cloud monitoring integration ingesting metrics and logs across 80+ Google Cloud services (GKE, Compute Engine, BigQuery, Cloud Run, Cloud SQL) with out-of-the-box dashboards and anomaly alerts.

- **[Google Cloud Monitoring (Cloud Operations Suite)](https://google.com)**  
  Native GCP observability service offering PromQL querying, Managed Service for Prometheus, Cloud Trace, Cloud Profiler, uptime checks, and SLO alerting across GCP and hybrid workloads.

- **[New Relic GCP Integration](https://newrelic.com)**  
  Full-stack observability integration streaming Google Cloud Monitoring metrics and Cloud Logging Pub/Sub sinks into unified entity maps, APM traces, and AI-assisted alerts.

- **[Dynatrace GCP Integration](https://dynatrace.com)**  
  AI-powered cloud observability suite automatically discovering GKE clusters, Cloud Functions, and GCP services with Davis AI root-cause topology analysis.

- **[Grafana Cloud GCP Integration](https://grafana.com)**  
  Managed observability platform connecting directly to the Google Cloud Monitoring API and Cloud Logging without duplicate ingestion agents alongside pre-built GKE and GCP dashboards.

- **[Splunk Observability Cloud & Splunk Dataflow](https://splunk.com)**  
  Real-time enterprise observability and SIEM platform ingesting GCP metrics via OpenTelemetry and streaming Cloud Audit/VPC logs through Google Cloud Dataflow pipelines.

- **[Sumo Logic (Google Cloud Observability)](https://sumologic.com)**  
  Cloud-native log analytics and security monitoring platform offering turnkey apps for Google Cloud Audit Logs, GKE, BigQuery, Cloud Armor, and Compute Engine.

- **[LogicMonitor](https://logicmonitor.com)**  
  Hybrid infrastructure monitoring platform providing agentless API discovery, dynamic topology mapping, and threshold alerting across Google Cloud projects and on-premises resources.

- **[CloudZero](https://cloudzero.com)**  
  Cloud cost intelligence and FinOps platform ingesting GCP BigQuery billing exports and GKE telemetry to map cloud spend per customer, feature, and engineering team.

- **[Vantage](https://vantage.sh)**  
  Cloud cost transparency and FinOps automation platform uniting Google Cloud BigQuery billing data, committed-use discount (CUD) analytics, and multi-cloud cost allocation.

## Open-Source GitHub Projects

- **[OpenTelemetry Collector Contrib (`open-telemetry/opentelemetry-collector-contrib`)](https://github.com)**  
  CNCF incubating Apache-2.0 vendor-neutral telemetry pipeline featuring native `googlecloudmonitoring` receivers, `googlecloud` exporters, `googlecloudpubsub` log receivers, and GCP resource detectors.

- **[Google Cloud Ops Agent (`GoogleCloudPlatform/ops-agent`)](https://github.com)**  
  Apache-2.0 official open-source unified telemetry agent by Google built on OpenTelemetry Collector and Fluent Bit collecting system/application metrics and logs on Compute Engine VMs.

- **[Prometheus Stackdriver Exporter (`prometheus-community/stackdriver_exporter`)](https://github.com)**  
  Apache-2.0 Prometheus community exporter scraping Google Cloud Monitoring (Stackdriver) API metrics across BigQuery, Pub/Sub, Cloud SQL, Cloud Run, and Load Balancers into Prometheus endpoints.

- **[Grafana (`grafana/grafana`)](https://github.com)**  
  AGPL-3.0 industry-standard open-source observability visualization platform featuring a built-in, first-class Google Cloud Monitoring and Cloud Logging data source plugin with PromQL/MQL support.

- **[Fluent Bit (`fluent/fluent-bit`)](https://github.com)**  
  CNCF graduated Apache-2.0 ultra-fast C log and metric processor natively powering GKE logging agents and shipping structured logs directly to Cloud Logging, OpenSearch, Loki, or BigQuery.

- **[Vector (`vectordotdev/vector`)](https://github.com)**  
  MPL-2.0 high-performance Rust observability data router ingesting logs and metrics from GCP Pub/Sub sinks, GKE pods, and Cloud Storage to route/transform into ClickHouse, Loki, or S3.

- **[VictoriaMetrics (`VictoriaMetrics/VictoriaMetrics`)](https://github.com)**  
  Apache-2.0 fast, cost-effective, Prometheus-compatible time-series database and monitoring solution used to store long-term GKE and Stackdriver Exporter metrics at a fraction of SaaS RAM/disk cost.

- **[Grafana Loki (`grafana/loki`)](https://github.com)**  
  AGPL-3.0 horizontally scalable, Prometheus-inspired log aggregation system pairing with Promtail/Alloy and GCP Pub/Sub consumers to index GKE and Cloud Audit logs cheaply in GCS buckets.

- **[SigNoz (`SigNoz/signoz`)](https://github.com)**  
  Apache-2.0 / open-core OpenTelemetry-native APM, logs, and metrics platform (Datadog/New Relic alternative) backed by ClickHouse for unified GKE traces, metrics, and GCP telemetry.

- **[OpenCost (`opencost/opencost`)](https://github.com)**  
  CNCF sandbox Apache-2.0 real-time Kubernetes and cloud cost monitoring engine integrating with GCP Cloud Billing APIs to allocate GKE pod, namespace, and persistent-disk spend.

- **[CloudQuery (`cloudquery/cloudquery`)](https://github.com)**  
  MPL-2.0 high-performance ELT framework in Go extracting GCP asset inventory, IAM policies, monitoring alerts, and BigQuery billing tables into PostgreSQL, ClickHouse, or DuckDB.

- **[Steampipe (`turbot/steampipe`) & Powerpipe (`turbot/powerpipe`)](https://github.com)**  
  AGPL-3.0 / Apache-2.0 SQL-powered cloud query and compliance dashboard engine querying live Google Cloud Monitoring, Compute, GKE, IAM, and Billing APIs using standard SQL.

- **[Komiser (`tailwarden/komiser`)](https://github.com)**  
  Apache-2.0 cloud-agnostic FinOps and resource inventory dashboard connecting to Google Cloud projects to visualize idle compute instances, unattached disks, and cost breakdowns.

- **[Prometheus (`prometheus/prometheus`) & Thanos (`thanos-io/thanos`)](https://github.com)**  
  CNCF graduated Apache-2.0 cloud-native monitoring and global-scale long-term metrics storage system federating multi-cluster GKE metrics directly into Google Cloud Storage (GCS).

- **[Netdata (`netdata/netdata`)](https://github.com)**  
  GPL-3.0 real-time, per-second infrastructure and container monitoring agent offering zero-configuration GKE/Compute Engine observability and anomaly detection.

- **[HyperDX (`hyperdxio/hyperdx`)](https://github.com)**  
  MIT-licensed open-source OpenTelemetry observability platform built on ClickHouse unifying GKE logs, distributed traces, metrics, and session replays.

- **[Zabbix (`zabbix/zabbix`)](https://github.com)**  
  GPL-2.0 enterprise infrastructure monitoring platform featuring official HTTP agent templates for polling Google Cloud Monitoring REST APIs, Compute Engine, and Cloud SQL health.

### Additional Strong Open-Source Options

- **[Grafana Alloy (`grafana/alloy`)](https://github.com)** for an Apache-2.0 OpenTelemetry Collector distribution with native Prometheus, Loki, and Pyroscope pipelines tailored for GKE clusters.
- **[GCP Exporter / Cloud SQL Auth Proxy Metrics (`GoogleCloudPlatform/cloud-sql-proxy`)](https://github.com)** for exposing Prometheus connection and latency telemetry from Cloud SQL instances alongside Stackdriver metrics.
