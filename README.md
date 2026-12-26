![Awesome Google Cloud Monitoring Integration Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://diccord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&oogoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome-Google-Cloud-Monitoring-Integration

## 🌐 Top Google Cloud Monitoring Integration Ecosystem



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



## 📊 Sector Overview & Market Dynamics

The global **cloud monitoring and observability** market is estimated at **$4.3B–$4.8B** in 2026 (scaling to **$11.7B–$13.4B** under broader full-stack observability platform definitions), growing at a **15%–23% CAGR**. The sector is **moderately concentrated at the top yet fragmented at the edge**: a handful of hyperscalers and enterprise leaders (Datadog, Dynatrace, Cisco/Splunk, New Relic, Grafana Labs) capture the majority of enterprise spend, while OpenTelemetry standardization and specialized niches (FinOps, eBPF, log routing) sustain a vibrant long tail of open-source and challenger tools.

## ☁️ SaaS/Hosted Platforms

| Product | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Monitoring (Cloud Operations Suite)](https://google.com)** | Native GCP observability service offering PromQL querying, Managed Service for Prometheus, Cloud Trace, Cloud Profiler, uptime checks, and SLO alerting across GCP and hybrid workloads. | $0.2580/MiB for metrics ingested beyond free tier (150 MiB–100,000 MiB/mo) | Free forever: 150 MiB/mo metrics ingestion & 1M Read API calls/mo per billing account | ~$400B+ annual revenue / ~$3.55T market cap (Alphabet) |
| **[Splunk Observability Cloud & Splunk Dataflow](https://splunk.com)** | Real-time enterprise observability and SIEM platform ingesting GCP metrics via OpenTelemetry and streaming Cloud Audit/VPC logs through Google Cloud Dataflow pipelines. | $15/host/mo for Infrastructure Monitoring (billed annually); APM starts at ~$55/host/mo | 14-day free trial (up to 5 GB/day on Splunk Cloud); Free Edition for limited hosts | ~$55B–$57B Cisco revenue / ~$220B+ market cap (Splunk acquired for $28B; ~$4.2B revenue) |
| **[Datadog GCP Integration](https://datadoghq.com)** | Cloud monitoring integration ingesting metrics and logs across 80+ Google Cloud services (GKE, Compute Engine, BigQuery, Cloud Run, Cloud SQL) with out-of-the-box dashboards and anomaly alerts. | $15/host/mo (Pro, billed annually) or $18/host/mo on-demand | Free forever: up to 5 hosts with 1-day metric retention; 14-day free trial for paid tiers | ~$3.43B–$4.28B revenue / ~$65B–$72B market cap |
| **[Dynatrace GCP Integration](https://dynatrace.com)** | AI-powered cloud observability suite automatically discovering GKE clusters, Cloud Functions, and GCP services with Davis AI root-cause topology analysis. | $0.01/hr per host (~$7.30/mo) for Foundation & Discovery; $0.04/hr (~$29.20/mo) for Infrastructure | 15-day full-access free trial (no credit card required) | ~$1.9B–$2.0B revenue / ~$15B market cap |
| **[Grafana Cloud GCP Integration](https://grafana.com)** | Managed observability platform connecting directly to the Google Cloud Monitoring API and Cloud Logging without duplicate ingestion agents alongside pre-built GKE and GCP dashboards. | $19/mo platform fee (Pro) + usage (includes 10K metric series, 50 GB logs/traces, 3 seats) | Free forever: 1 stack, restricted active series/logs/traces, 14-day data retention | ~$600M+ ARR / ~$9B valuation (Grafana Labs) |
| **[New Relic GCP Integration](https://newrelic.com)** | Full-stack observability integration streaming Google Cloud Monitoring metrics and Cloud Logging Pub/Sub sinks into unified entity maps, APM traces, and AI-assisted alerts. | $0.40/GB data ingest beyond free tier (Original Data tier); $0.60/GB for Data Plus | Free forever: 100 GB/mo data ingest, 1 full-platform user, unlimited basic users | ~$1B revenue / ~$6.5B acquisition valuation |
| **[LogicMonitor](https://logicmonitor.com)** | Hybrid infrastructure monitoring platform providing agentless API discovery, dynamic topology mapping, and threshold alerting across Google Cloud projects and on-premises resources. | $16/Hybrid Unit/mo (LM Essentials); $27/HU/mo (LM Advanced) | 15-day free trial across platform packages | ~$550M+ est. ARR / ~$2.4B valuation |
| **[Sumo Logic (Google Cloud Observability)](https://sumologic.com)** | Cloud-native log analytics and security monitoring platform offering turnkey apps for Google Cloud Audit Logs, GKE, BigQuery, Cloud Armor, and Compute Engine. | ~$0.15/credit (Essentials tier); ~$2.05–$3.14/TB scanned under Cloud Flex | Free tier (~20 credits/day, 7-day retention); 30-day free trial for primary tiers | ~$230M–$250M+ revenue / ~$1.7B acquisition valuation |
| **[CloudZero](https://cloudzero.com)** | Cloud cost intelligence and FinOps platform ingesting GCP BigQuery billing exports and GKE telemetry to map cloud spend per customer, feature, and engineering team. | $19 per $1K of monthly cloud spend (AWS Marketplace baseline list rate) | 30-to-60-day POC / pilot period for qualified buyers | ~$25M–$42M est. ARR / ~$240M+ est. valuation |
| **[Vantage](https://vantage.sh)** | Cloud cost transparency and FinOps automation platform uniting Google Cloud BigQuery billing data, committed-use discount (CUD) analytics, and multi-cloud cost allocation. | $30/mo (Pro tier); $200/mo (Business tier) | Free forever (Starter): up to $2,500/mo tracked cloud spend, 3 seats, 1 provider, 6-mo retention | ~$15M–$18M est. revenue / ~$120M+ est. valuation |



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

## 💖 Support

Thank you for exploring **Awesome-Google-Cloud-Monitoring-Integration**! If you found this curated list helpful, please consider:

- ⭐ **Starring** this repository to help others discover it
- 🍴 **Forking** and contributing your favorite GCP monitoring tools via a Pull Request
- 📢 **Sharing** it with your cloud, SRE, and FinOps teams

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
