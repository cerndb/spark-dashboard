# Spark Dashboard v1 (legacy)

This folder contains Spark Dashboard v1, the original implementation. It uses InfluxDB as the time-series backend and Grafana for the dashboards. It is kept for existing deployments.

For new deployments use v2, described in the [main README](../README.md), with the assets in `dockerfiles_v2/` and `charts_v2/`.

| Path | Content |
|---|---|
| [dockerfiles_v1](dockerfiles_v1) | Container image of v1, based on InfluxDB and Grafana |
| [charts_v1](charts_v1) | Helm chart of v1 for Kubernetes |

[Architecture diagram of v1](https://raw.githubusercontent.com/LucaCanali/Miscellaneous/master/Spark_Dashboard/images/Spark_metrics_dashboard_arch.PNG)

## Run Spark Dashboard v1 in a container

```bash
docker run -p 3000:3000 -p 2003:2003 -d lucacanali/spark-dashboard:v01
```

- Port `2003` is the Graphite ingestion endpoint of InfluxDB
- Port `3000` is Grafana
- Port `8086` is the HTTP endpoint of InfluxDB. Publish it as well, with `-p 8086:8086`, to use graph annotations

Spark is configured as for v2, with the Graphite sink pointing at port `2003`. See [Configure Apache Spark](../README.md#configure-apache-spark) in the main README.

More options, including persistence across restarts and building the image: [dockerfiles_v1/README.md](dockerfiles_v1/README.md)

## Run Spark Dashboard v1 on Kubernetes with Helm

```bash
helm install spark-dashboard https://github.com/cerndb/spark-dashboard/raw/master/legacy/charts_v1/spark-dashboard-0.3.0.tgz
```

Spark sends its metrics to the service `spark-dashboard-influx`, port `2003`. From another namespace, use its full DNS name, for example `spark-dashboard-influx.default.svc.cluster.local`. To find the address of the service:

```bash
kubectl get service spark-dashboard-influx
```

More details: [charts_v1/README.md](charts_v1/README.md)

## Graph annotations

Optionally, you can add annotations for query, job, and stage start and end times in the v1 dashboard. This uses the InfluxDB sink of [sparkMeasure](https://github.com/LucaCanali/sparkMeasure) and is available only in v1.

```bash
INFLUXDB_HTTP_ENDPOINT="http://$(hostname):8086"

<spark-submit config>
--packages ch.cern.sparkmeasure:spark-measure_2.13:0.27 \
--conf spark.sparkmeasure.influxdbURL=$INFLUXDB_HTTP_ENDPOINT \
--conf spark.extraListeners=ch.cern.sparkmeasure.InfluxDBSink
```
