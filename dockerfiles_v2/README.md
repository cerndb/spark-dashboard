# Spark Dashboard v2 container image

This directory contains the container image of Spark Dashboard v2. One container runs Telegraf, VictoriaMetrics and Grafana. The image is published on [Docker Hub](https://hub.docker.com/r/lucacanali/spark-dashboard) as `lucacanali/spark-dashboard`.

This page describes the options of the container. For an overview of the project, see the [main README](../README.md); for how to make Spark send its metrics to the dashboard, see [Configure Apache Spark](../README.md#configure-apache-spark).

- [How to run](#how-to-run)
- [Settings](#settings)
- [Set the Grafana admin password](#set-the-grafana-admin-password)
- [Run Grafana with HTTPS](#run-grafana-with-https)
- [Protect the metrics from deletion](#protect-the-metrics-from-deletion)
- [Persisting VictoriaMetrics data across restarts](#persisting-victoriametrics-data-across-restarts)
- [Build the image](#build-the-image)

## How to run

The container uses three ports:

| Port | Component | Use |
|---|---|---|
| `2003` | Telegraf | Spark sends its metrics here, in Graphite format |
| `3000` | Grafana | Web interface with the dashboards |
| `8428` | VictoriaMetrics | Metrics storage and query API, used by Telegraf and Grafana inside the container |

Publish the ports of Grafana and Graphite:

```bash
docker run -p 3000:3000 -p 2003:2003 -d lucacanali/spark-dashboard
```

Or use the network of the host, which makes all three ports reachable on the host:

```bash
docker run --network=host -d lucacanali/spark-dashboard
```

Port `8428` is not needed outside the container. VictoriaMetrics has no authentication, so publish it only on a machine that others cannot reach, for example to use its web interface at `http://localhost:8428/vmui/`:

```bash
docker run -p 3000:3000 -p 2003:2003 -p 127.0.0.1:8428:8428 -d lucacanali/spark-dashboard
```

Grafana is at `http://localhost:3000`. The default login is `admin` / `admin`.

The commands also work with `podman` in place of `docker`. On hosts with SELinux, add the `Z` option to the volumes, for example `-v ./certs:/etc/grafana/certs:ro,Z`.

## Settings

The container reads these environment variables when it starts:

| Variable | Default | Description |
|---|---|---|
| `GRAFANA_ADMIN_PASSWORD` | `admin` | Password of the Grafana `admin` user. `GF_SECURITY_ADMIN_PASSWORD` is accepted as well |
| `GRAFANA_HTTPS_ENABLED` | `false` | Set to `true` to serve Grafana with HTTPS |
| `GRAFANA_CERT_FILE` | `/etc/grafana/certs/tls.crt` | Certificate for HTTPS |
| `GRAFANA_CERT_KEY` | `/etc/grafana/certs/tls.key` | Private key for HTTPS |
| `GRAFANA_ROOT_URL` | not set | Public URL of Grafana, when it is served through a DNS name |
| `VM_ADMIN_AUTH_KEY` | not set | Key required to delete metrics, see [Protect the metrics from deletion](#protect-the-metrics-from-deletion) |

Grafana also reads its own variables, named `GF_<SECTION>_<KEY>`, which set any option of `grafana.ini`.

The metrics are stored in `/victoria-metrics-data` inside the container.

## Set the Grafana admin password

Grafana uses `admin` as the default username and password. Set `GRAFANA_ADMIN_PASSWORD` to configure the admin password at container startup:

```bash
docker run -p 3000:3000 -p 2003:2003 \
  -e GRAFANA_ADMIN_PASSWORD='<password>' \
  -d lucacanali/spark-dashboard:v02
```

`GF_SECURITY_ADMIN_PASSWORD` is also supported for compatibility with Grafana's native environment variable.

A password given on the command line is stored in the history of the shell and is visible with `docker inspect`. To avoid the first, put the variables in a file that only you can read and pass it with `--env-file`:

```bash
docker run -p 3000:3000 -p 2003:2003 \
  --env-file ./dashboard.env \
  -d lucacanali/spark-dashboard:v02
```

with `dashboard.env` containing lines such as `GRAFANA_ADMIN_PASSWORD=<password>`. The `.gitignore` of this repository excludes `*.env` files.

## Run Grafana with HTTPS

For testing, `openssl` can be used to generate a self-signed certificate. Mount the certificate and key into the container, then enable HTTPS with environment variables:

```bash
mkdir -p certs
openssl req -x509 -newkey rsa:4096 -nodes -days 365 \
  -keyout certs/tls.key \
  -out certs/tls.crt \
  -subj "/CN=localhost" \
  -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"

docker run -p 3000:3000 -p 2003:2003 \
  -v ./certs:/etc/grafana/certs:ro \
  -e GRAFANA_HTTPS_ENABLED=true \
  -d lucacanali/spark-dashboard:v02
```

Grafana will be available at:

```text
https://localhost:3000
```

The certificate is valid only for the names listed in `subjectAltName`. To open Grafana from another machine, replace `localhost` with the server's host name in both `-subj` and `subjectAltName`. Browsers warn about a self-signed certificate until you trust it.

With a certificate issued by a certificate authority, put the certificate of the server first in `tls.crt`, followed by the intermediate certificates of the authority, so that Grafana serves the full chain.

`certs/tls.key` is a private key: do not commit it. The `.gitignore` of this repository excludes the `certs` directory.

By default, the container expects `/etc/grafana/certs/tls.crt` and `/etc/grafana/certs/tls.key`.
Use `GRAFANA_CERT_FILE`, `GRAFANA_CERT_KEY`, and optionally `GRAFANA_ROOT_URL` to override them:

```bash
docker run -p 3000:3000 -p 2003:2003 \
  -v ./certs:/etc/grafana/certs:ro \
  -e GRAFANA_HTTPS_ENABLED=true \
  -e GRAFANA_CERT_FILE=/etc/grafana/certs/grafana.crt \
  -e GRAFANA_CERT_KEY=/etc/grafana/certs/grafana.key \
  -e GRAFANA_ROOT_URL=https://dashboard.example.com:3000/ \
  -d lucacanali/spark-dashboard:v02
```

Grafana reads the certificate when the container starts. Restart the container after replacing it.

HTTPS applies to the Grafana web interface only. Spark still sends metrics to port `2003` as plain Graphite, and VictoriaMetrics on port `8428` uses plain HTTP.

## Protect the metrics from deletion

VictoriaMetrics has no authentication, and Grafana forwards requests to it for every user who is allowed to view dashboards. A logged-in user with read-only access to Grafana can therefore still delete metrics by calling the Grafana API directly.

Set `VM_ADMIN_AUTH_KEY` to close this. The VictoriaMetrics endpoints that delete data or change its state then answer only to requests that pass the key in the `authKey` query argument:

```bash
docker run -p 3000:3000 -p 2003:2003 \
  -e VM_ADMIN_AUTH_KEY='<key>' \
  -d lucacanali/spark-dashboard:v02
```

Any random string works as the key, for example the output of `openssl rand -hex 16`.

This covers deleting series, snapshots, forced merges and flushes, and cache resets. Queries are not affected. Writing metrics is not restricted either: Spark needs it on port `2003`, which has no authentication.

## Persisting VictoriaMetrics data across restarts

By default, VictoriaMetrics does not retain data when the container is removed: a new container starts with an empty dataset.
To preserve historical metrics, mount a volume for data storage.

Below is an example of how to do this using a local directory:

```bash
# Create a directory to store VictoriaMetrics data
mkdir metrics_data

# Run the container with the local directory mounted as the data volume.
# This ensures your metrics history survives container restarts.
docker run -p 3000:3000 -p 2003:2003 \
  -v ./metrics_data:/victoria-metrics-data \
  -d lucacanali/spark-dashboard:v02
```

The `.gitignore` of this repository excludes `metrics_data` directories.

## Build the image

```bash
cd dockerfiles_v2
docker build -t spark-dashboard:v02 .
```

The versions of Grafana, Telegraf, VictoriaMetrics and the VictoriaMetrics data source plugin are build arguments, with defaults in the `Dockerfile`. To build with another version:

```bash
docker build --build-arg GRAFANA_VERSION=<version> -t spark-dashboard:v02 .
```

Multi-architecture build and push (needs a buildx builder with arm64 support):

```bash
cd dockerfiles_v2
docker buildx build --platform linux/amd64,linux/arm64 \
  -t lucacanali/spark-dashboard:v02 --push .
```

The files of the image:

| File | Content |
|---|---|
| `Dockerfile` | Installs Grafana, Telegraf, VictoriaMetrics and the data source plugin |
| `entrypoint.sh` | Applies the settings and starts the three components |
| `telegraf.conf` | Graphite input with the templates that map Spark metric names to tags, and output to VictoriaMetrics |
| `grafana.ini` | Grafana configuration |
| `victoriametrics-metrics-datasource.yml` | Grafana data source |
| `spark.yaml` | Tells Grafana to load the dashboards |
| `grafana_dashboards/` | The dashboards. The Helm chart has a copy in `charts_v2/grafana_dashboards`; keep the two in sync |
