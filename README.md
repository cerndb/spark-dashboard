# Spark Dashboard

**Real-time monitoring and performance troubleshooting for Apache Spark**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.14718682.svg)](https://doi.org/10.5281/zenodo.14718682)
[![Docker Pulls](https://img.shields.io/docker/pulls/lucacanali/spark-dashboard)](https://hub.docker.com/r/lucacanali/spark-dashboard)

Spark Dashboard shows the metrics of Apache Spark applications in Grafana while they run: active tasks, CPU, memory, I/O, shuffle and more, for the driver and the executors. It is one container image with ready-made dashboards, which you run on your machine or on Kubernetes.

- **Real-time monitoring**  
  Visualize Spark and system metrics in Grafana to quickly spot trends and anomalies.

- **Easy deployment**  
  Run locally with a container or deploy on Kubernetes with Helm.

- **Broad compatibility**  
  Supports Apache Spark 3.x and 4.x across Hadoop, Kubernetes, and Spark Standalone environments.

See it at work: [demo and tutorial video](https://www.youtube.com/watch?v=sLjAyDwpg80), [example graphs](https://github.com/LucaCanali/Miscellaneous/tree/master/Spark_Dashboard#example-graphs).

---

## Two ways to run it

| | Container | Kubernetes |
|---|---|---|
| **What it is** | One `docker run` command on your laptop or on a server | A Helm chart that installs the dashboard as a service in a cluster |
| **Choose it to** | Try the dashboard, or monitor your own Spark jobs. The fastest way to start | Run a dashboard that stays up and is shared by a team |
| **You need** | Docker or Podman | A Kubernetes cluster, `kubectl` and Helm |
| **Start it** | `docker run -p 3000:3000 -p 2003:2003 -d lucacanali/spark-dashboard` | `helm install spark-dashboard ./charts_v2` |
| **Continue with** | [Quick start](#quick-start) | [Install on Kubernetes](#kubernetes-with-the-helm-chart) |
| **All options** | [Container image README](dockerfiles_v2/README.md) | [Helm chart README](charts_v2/README.md) |

This choice is only about where the dashboard runs. In both cases Spark itself can run anywhere: local mode, YARN, Kubernetes or Spark Standalone.

---

## Contents

- [Two ways to run it](#two-ways-to-run-it)
- [Quick start](#quick-start)
- [Architecture](#architecture)
- [Deployment options](#deployment-options)
  - [Container, with Docker or Podman](#container-with-docker-or-podman)
  - [Kubernetes, with the Helm chart](#kubernetes-with-the-helm-chart)
  - [Securing a shared dashboard](#securing-a-shared-dashboard)
- [Configure Apache Spark](#configure-apache-spark)
- [Dashboards](#dashboards)
- [Examples and getting started](#examples-and-getting-started)
- [Repository layout](#repository-layout)
- [Legacy implementation (v1)](#legacy-implementation-v1)
- [Resources](#resources)

---

## Quick start

This is the container way, with Spark on the same machine. You need Docker or Podman, and Apache Spark.

**1. Start the dashboard**

```bash
docker run -p 3000:3000 -p 2003:2003 -d lucacanali/spark-dashboard
```

With Podman, use `podman run` with the same arguments.

**2. Start Spark with the options that send its metrics to the dashboard**

```bash
bin/spark-shell \
  --conf "spark.metrics.conf.*.sink.graphite.class=org.apache.spark.metrics.sink.GraphiteSink" \
  --conf "spark.metrics.conf.*.sink.graphite.host=localhost" \
  --conf "spark.metrics.conf.*.sink.graphite.port=2003" \
  --conf "spark.metrics.conf.*.sink.graphite.period=10" \
  --conf "spark.metrics.conf.*.sink.graphite.unit=seconds" \
  --conf "spark.metrics.conf.*.sink.graphite.prefix=mytest" \
  --conf "spark.metrics.conf.*.source.jvm.class=org.apache.spark.metrics.source.JvmSource" \
  --conf "spark.metrics.staticSources.enabled=true" \
  --conf "spark.metrics.appStatusSource.enabled=true"
```

**3. Open Grafana**

Go to `http://localhost:3000` and log in with user `admin`, password `admin`. The dashboard **Spark_Perf_Dashboard_v04_PromQL** opens after login. Run a query in Spark to see the graphs move.

> No data appears until a Spark application is running and sending metrics. Select your application under **Spark Application Id** at the top of the dashboard.

Next steps:

- For a workload to look at, see [Examples and getting started](#examples-and-getting-started).
- To use the dashboard with a Spark cluster, see [Configure Apache Spark](#configure-apache-spark).
- Before others use the dashboard, see [Securing a shared dashboard](#securing-a-shared-dashboard).

---

## Architecture

![Spark metrics dashboard architecture](https://raw.githubusercontent.com/LucaCanali/Miscellaneous/master/Spark_Dashboard/images/Spark_MetricsSystem_Grafana_Dashboard_V2.0.png "Spark metrics dashboard architecture")

Spark Dashboard is a monitoring pipeline built from open-source components:

- **Apache Spark metrics**  
  Spark generates detailed performance metrics through its [metrics system](https://spark.apache.org/docs/latest/monitoring.html#metrics). The driver and the executors emit metrics such as runtime, CPU usage, garbage collection time, memory consumption, shuffle activity, and I/O statistics, in Graphite format.

- **Telegraf**  
  Telegraf is the collection agent. It receives the Spark metrics on port `2003`, turns the parts of their names into labels, and forwards them to the storage backend.

- **VictoriaMetrics**  
  VictoriaMetrics stores the metrics as time series, for real-time monitoring and for historical analysis.

- **Grafana**  
  Grafana is the visualization layer, on port `3000`. It queries VictoriaMetrics with PromQL or MetricsQL and displays the dashboards.

Telegraf, VictoriaMetrics and Grafana run together in one container.

---

## Deployment options

### Container, with Docker or Podman

Use the container to try the dashboard or to monitor your own Spark jobs: it is one command, on your laptop or on a server. [Quick start](#quick-start) shows it.

The image is `lucacanali/spark-dashboard` on [Docker Hub](https://hub.docker.com/r/lucacanali/spark-dashboard). It works for Spark in local mode and for a Spark cluster, as long as the driver and the executors can reach the machine that runs the container.

The [container image README](dockerfiles_v2/README.md) describes the options:

- [Ports and ways to publish them](dockerfiles_v2/README.md#how-to-run)
- [All settings](dockerfiles_v2/README.md#settings)
- [Set the Grafana admin password](dockerfiles_v2/README.md#set-the-grafana-admin-password)
- [Run Grafana with HTTPS](dockerfiles_v2/README.md#run-grafana-with-https)
- [Protect the metrics from deletion](dockerfiles_v2/README.md#protect-the-metrics-from-deletion)
- [Keep the metrics across restarts](dockerfiles_v2/README.md#persisting-victoriametrics-data-across-restarts)
- [Build the image](dockerfiles_v2/README.md#build-the-image)

### Kubernetes, with the Helm chart

Use the Helm chart for a dashboard that stays up and is shared by a team. It installs the same container image as a service in a Kubernetes cluster, with options for persistent storage, HTTPS and single sign-on.

The chart is in [charts_v2](charts_v2). Install it from the root of this repository:

```bash
helm install spark-dashboard ./charts_v2
```

By default the chart keeps the metrics on a persistent volume. If your cluster has no default storage class, add `--set persistence.enabled=false`.

Check that the pod is running and see the ports of the service:

```bash
kubectl get pods -l app.kubernetes.io/name=spark-dashboard-v2
kubectl get svc spark-dashboard-v2
```

The [Helm chart README](charts_v2/README.md) describes the rest:

- [Endpoints](charts_v2/README.md#endpoints): the address of Grafana, and of the Graphite endpoint to use in the Spark configuration, from inside and outside the cluster
- [Exposing the dashboard](charts_v2/README.md#exposing-the-dashboard): fixed node ports, load balancer
- [Grafana admin password](charts_v2/README.md#grafana-admin-password)
- [Grafana HTTPS](charts_v2/README.md#grafana-https)
- [Single sign-on and other Grafana settings](charts_v2/README.md#other-grafana-settings)
- [Choosing the dashboards](charts_v2/README.md#choosing-the-dashboards)
- [All chart values](charts_v2/README.md#values)
- [Troubleshooting](charts_v2/README.md#troubleshooting)

### Securing a shared dashboard

The defaults are meant for a test on your own machine. Before other people use a dashboard, or before it is reachable on a network you do not control:

| Do this | Why | How |
|---|---|---|
| Change the admin password | The default is `admin` / `admin` | [Container](dockerfiles_v2/README.md#set-the-grafana-admin-password), [chart](charts_v2/README.md#grafana-admin-password) |
| Serve Grafana with HTTPS | Passwords and sessions are otherwise sent in clear text | [Container](dockerfiles_v2/README.md#run-grafana-with-https), [chart](charts_v2/README.md#grafana-https) |
| Do not expose VictoriaMetrics, port `8428` | It has no authentication: anyone who reaches it can read and delete all metrics | [Container](dockerfiles_v2/README.md#how-to-run), [chart](charts_v2/README.md#victoriametrics-port) |
| Protect the metrics from deletion | Grafana users with read-only access can otherwise delete them | [Container](dockerfiles_v2/README.md#protect-the-metrics-from-deletion), [chart](charts_v2/README.md#other-grafana-settings) |
| Restrict who can reach the Graphite port, `2003` | It has no authentication: anyone who reaches it can write metrics | Firewall rules, or [`service.loadBalancerSourceRanges`](charts_v2/README.md#load-balancer) with the chart |
| Keep secrets out of files you commit | Values files and scripts end up in repositories | [Container](dockerfiles_v2/README.md#set-the-grafana-admin-password), [chart](charts_v2/README.md#combining-options) |

---

## Configure Apache Spark

Spark sends its metrics to the dashboard through its Graphite sink. [Quick start](#quick-start) sets the sink on the command line, for Spark and the dashboard on one machine. This section explains the options, and how to set them for other deployments.

### The Graphite endpoint

The sink needs the host and port where the dashboard receives metrics. The Spark driver and the executors must all be able to reach it.

| The dashboard runs | Graphite host and port |
|---|---|
| In a container on the same machine as Spark in local mode | `localhost`, `2003` |
| In a container on another machine, or with a Spark cluster | The host name of the machine that runs the container, `2003` |
| On Kubernetes | See [Endpoints](charts_v2/README.md#endpoints) in the chart README |

### The options

| Option, after `spark.metrics.conf.*.` | Meaning |
|---|---|
| `sink.graphite.class` | Enables the Graphite sink |
| `sink.graphite.host`, `sink.graphite.port` | The Graphite endpoint |
| `sink.graphite.period`, `sink.graphite.unit` | How often Spark sends the metrics: every 10 seconds in the examples |
| `sink.graphite.prefix` | A name for your metrics. The dashboard lists it under **User**, so use your user name or the name of a test |
| `source.jvm.class` | Adds the metrics of the JVM, such as memory and garbage collection |

`spark.metrics.staticSources.enabled` and `spark.metrics.appStatusSource.enabled` are ordinary Spark options. They are optional and add further metric sources.

### Set the options in `metrics.properties`

Instead of the command line, you can set the options once in the file `metrics.properties` in `$SPARK_CONF_DIR`. Use one way or the other, not both.

```properties
# Configure Graphite sink for Spark metrics
*.sink.graphite.class=org.apache.spark.metrics.sink.GraphiteSink
*.sink.graphite.host=localhost
*.sink.graphite.port=2003
*.sink.graphite.period=10
*.sink.graphite.unit=seconds
*.sink.graphite.prefix=mytest

# Enable JVM metrics collection
*.source.jvm.class=org.apache.spark.metrics.source.JvmSource
```

Spark loads the file at startup. The two optional sources go in `spark-defaults.conf` or on the command line:

```bash
--conf spark.metrics.staticSources.enabled=true
--conf spark.metrics.appStatusSource.enabled=true
```

### Notes on Spark Connect

[Spark Connect](https://spark.apache.org/docs/latest/spark-connect-overview.html) allows a lightweight Spark client to connect remotely to a Spark cluster.

With Spark Connect, **configure the metrics on the Spark Connect server**, not on the client: the server runs the Spark driver, which sends the metrics.

1. Start the dashboard.
2. Edit `metrics.properties` in the `conf` directory of the Spark Connect server, as described above.
3. Start Spark Connect:

```bash
sbin/start-connect-server.sh
```

---

## Dashboards

The image and the chart install two dashboards:

| Dashboard | Shows |
|---|---|
| `Spark_Perf_Dashboard_v04_PromQL` | Runtime, CPU, I/O, shuffle, task counts and memory of a Spark application, as summary values and time series. It opens after login |
| `Spark_Perf_Dashboard_v04_PromQL_with_SparkPlugins` | The same, plus the metrics of the Spark plugins described below |

### Extended Spark Dashboard

The extended dashboard adds OS- and storage-level metrics, collected by [Spark Plugins](https://github.com/cerndb/SparkPlugins) and stored in the same VictoriaMetrics backend. It adds three groups of graphs:

- **CGroup metrics**, useful for Spark running on Kubernetes
- **Cloud storage metrics**, for storage backends such as S3A, GCS, WASB, and similar systems
- **Advanced HDFS statistics**, for deeper visibility into HDFS activity and performance

To collect these metrics, add the plugins to your Spark configuration:

```bash
--conf spark.jars.packages=ch.cern.sparkmeasure:spark-plugins_2.13:0.4
--conf spark.plugins=ch.cern.HDFSMetrics,ch.cern.CgroupMetrics,ch.cern.CloudFSMetrics
```

Then select `Spark_Perf_Dashboard_v04_PromQL_with_SparkPlugins` in Grafana.

### Custom dashboards

The bundled dashboards show only a subset of the available metrics. For the full list, see the [Spark metrics documentation](https://github.com/apache/spark/blob/master/docs/monitoring.md#metrics).

To add a dashboard of your own, export it from Grafana as JSON and add the file to the image or to the chart:

- Image: put the file in `dockerfiles_v2/grafana_dashboards` and [build the image](dockerfiles_v2/README.md#build-the-image).
- Chart: put the file in `charts_v2/grafana_dashboards` and upgrade the release, see [Choosing the dashboards](charts_v2/README.md#choosing-the-dashboards). This does not need a new image.

Changes made to a dashboard in the Grafana web interface are lost when the container or pod restarts.

---

## Examples and getting started

### Start small with Spark local mode

You can use [TPCDS_PySpark](https://github.com/LucaCanali/Miscellaneous/tree/master/Performance_Testing/TPCDS_PySpark) to generate a TPC-DS workload and test the dashboard.

You can run this locally or in the cloud, for example with GitHub Codespaces:

- [Open in GitHub Codespaces](https://codespaces.new/cerndb/spark-dashboard)

```bash
# Install dependencies
pip install pyspark
pip install sparkmeasure
pip install tpcds_pyspark

# Download test data
wget https://sparkdltrigger.web.cern.ch/sparkdltrigger/TPCDS/tpcds_10.zip
unzip -q tpcds_10.zip

# 1. Run a minimal test
tpcds_pyspark_run.py -d tpcds_10 -n 1 -r 1 --queries q1,q2

# 2. Start the dashboard
docker run -p 2003:2003 -p 3000:3000 -d lucacanali/spark-dashboard

# 3. Run the workload and send metrics to the dashboard
TPCDS_PYSPARK=$(which tpcds_pyspark_run.py)

spark-submit --master local[*] \
  --conf "spark.metrics.conf.*.sink.graphite.class=org.apache.spark.metrics.sink.GraphiteSink" \
  --conf "spark.metrics.conf.*.sink.graphite.host=localhost" \
  --conf "spark.metrics.conf.*.sink.graphite.port=2003" \
  --conf "spark.metrics.conf.*.sink.graphite.period=10" \
  --conf "spark.metrics.conf.*.sink.graphite.unit=seconds" \
  --conf "spark.metrics.conf.*.sink.graphite.prefix=mytest" \
  --conf "spark.metrics.conf.*.source.jvm.class=org.apache.spark.metrics.source.JvmSource" \
  --conf "spark.metrics.staticSources.enabled=true" \
  --conf "spark.metrics.appStatusSource.enabled=true" \
  --conf spark.driver.memory=4g \
  --conf spark.log.level=error \
  --packages ch.cern.sparkmeasure:spark-measure_2.13:0.27 \
  $TPCDS_PYSPARK -d tpcds_10
```

Then:
- open `http://localhost:3000`
- log in with `admin` / `admin`
- optionally open the Spark UI at `http://localhost:4040`

> The dashboard is more informative when Spark runs on cluster resources rather than only in local mode.

### Run TPC-DS on a Spark cluster

These commands show the workload only. To send its metrics to the dashboard, add the Graphite sink options to them, or set them in `metrics.properties`, as described in [Configure Apache Spark](#configure-apache-spark).

Example on a YARN cluster:

```bash
TPCDS_PYSPARK=$(which tpcds_pyspark_run.py)

spark-submit --master yarn \
  --conf spark.log.level=error \
  --conf spark.executor.cores=8 \
  --conf spark.executor.memory=64g \
  --conf spark.driver.memory=16g \
  --conf spark.driver.extraClassPath=tpcds_pyspark/spark-measure_2.13-0.27.jar \
  --conf spark.dynamicAllocation.enabled=false \
  --conf spark.executor.instances=32 \
  --conf spark.sql.shuffle.partitions=512 \
  $TPCDS_PYSPARK -d hdfs://<PATH>/tpcds_10000_parquet_1.13.1
```

Example on Kubernetes with S3 storage and Spark plugins:

```bash
TPCDS_PYSPARK=$(which tpcds_pyspark_run.py)

spark-submit --master k8s://https://<kubernetes-api-server>:6443 \
  --conf spark.kubernetes.container.image=apache/spark \
  --conf spark.kubernetes.namespace=<namespace> \
  --conf spark.eventLog.enabled=false \
  --conf spark.task.maxDirectResultSize=2000000000 \
  --conf spark.shuffle.service.enabled=false \
  --conf spark.executor.cores=8 \
  --conf spark.executor.memory=32g \
  --conf spark.driver.memory=4g \
  --packages org.apache.hadoop:hadoop-aws:3.4.3,ch.cern.sparkmeasure:spark-measure_2.13:0.27,ch.cern.sparkmeasure:spark-plugins_2.13:0.4 \
  --conf spark.plugins=ch.cern.HDFSMetrics,ch.cern.CgroupMetrics,ch.cern.CloudFSMetrics \
  --conf spark.cernSparkPlugin.cloudFsName=s3a \
  --conf spark.dynamicAllocation.enabled=false \
  --conf spark.executor.instances=4 \
  --conf spark.hadoop.fs.s3a.secret.key=$SECRET_KEY \
  --conf spark.hadoop.fs.s3a.access.key=$ACCESS_KEY \
  --conf spark.hadoop.fs.s3a.endpoint="https://<s3-endpoint>" \
  --conf spark.hadoop.fs.s3a.impl="org.apache.hadoop.fs.s3a.S3AFileSystem" \
  --conf spark.executor.metrics.fileSystemSchemes="file,hdfs,s3a" \
  --conf spark.hadoop.fs.s3a.fast.upload=true \
  --conf spark.hadoop.fs.s3a.path.style.access=true \
  --conf spark.hadoop.fs.s3a.list.version=1 \
  $TPCDS_PYSPARK -d s3a://<bucket>/tpcds_100
```

`$SECRET_KEY` and `$ACCESS_KEY` are environment variables with your S3 credentials. Set them in your shell, not in a script that you share or commit.

---

## Repository layout

| Path | Content |
|---|---|
| [dockerfiles_v2](dockerfiles_v2) | Container image of Spark Dashboard v2: Dockerfile, entrypoint, configuration of Telegraf and Grafana, dashboards |
| [charts_v2](charts_v2) | Helm chart that deploys the v2 image on Kubernetes |
| [legacy](legacy) | Spark Dashboard v1, based on InfluxDB: container image and Helm chart |

The repository contains no settings of a specific site. Keep the values file of your own deployment, with host names and login configuration, outside the repository, and its passwords and keys in Kubernetes Secrets.

---

## Legacy implementation (v1)

Spark Dashboard v1 is the original implementation. It uses InfluxDB as the time-series backend, in place of Telegraf and VictoriaMetrics. It is kept for existing deployments; use v2 for new ones.

The [legacy README](legacy/README.md) shows how to run v1 in a container and on Kubernetes, and how to add graph annotations, a feature available only in v1.

---

## Resources

- [Demo and tutorial video](https://www.youtube.com/watch?v=sLjAyDwpg80)
- [Notes on Spark Dashboard](https://github.com/LucaCanali/Miscellaneous/tree/master/Spark_Dashboard), with [example graphs](https://github.com/LucaCanali/Miscellaneous/tree/master/Spark_Dashboard#example-graphs)
- [Building an Apache Spark Performance Lab](https://db-blog.web.cern.ch/building-an-apache-spark-performance-lab-tools-and-techniques-for-spark-optimization/)
- [Blog post on Spark Dashboard](https://db-blog.web.cern.ch/2019-02-performance-dashboard-apache-spark/)
- [Talk at Data + AI Summit 2021](https://databricks.com/session_na21/monitor-apache-spark-3-on-kubernetes-using-metrics-and-plugins), [slides](http://canali.web.cern.ch/docs/Monitor_Spark3_on_Kubernetes_DataAI2021_LucaCanali.pdf)
- [sparkMeasure](https://github.com/LucaCanali/sparkMeasure), a tool for troubleshooting Apache Spark workloads
- [TPCDS_PySpark](https://github.com/LucaCanali/Miscellaneous/tree/master/Performance_Testing/TPCDS_PySpark), a TPC-DS workload generator for Apache Spark

**Main author and contact:** Luca.Canali@cern.ch
