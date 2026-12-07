# How to build and run the Spark dashboard in a container image

## How to run
Run the dashboard using a container image from [Dockerhub](https://hub.docker.com/r/lucacanali/spark-dashboard):
- There are a few ports needed and multiple options on how to expose them
- Port 2003 is for Graphite ingestion, port 3000 is for Grafana, port 8428 is used internally by VictoriaMetrics source
- You can expose the ports from the container individually or just make `network=host`.
- Examples:
```
docker run --network=host -d lucacanali/spark-dashboard
or
docker run -p 3000:3000 -p 2003:2003 -d lucacanali/spark-dashboard
or
docker run -p 3000:3000 -p 2003:2003 -p 8428:8428 -d lucacanali/spark-dashboard
```

## Set the Grafana admin password

Grafana uses `admin` as the default username. Set `GRAFANA_ADMIN_PASSWORD` to configure the admin password at container startup:

```bash
docker run -p 3000:3000 -p 2003:2003 \
  -e GRAFANA_ADMIN_PASSWORD='change-me' \
  -d lucacanali/spark-dashboard:v02
```

`GF_SECURITY_ADMIN_PASSWORD` is also supported for compatibility with Grafana's native environment variable.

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

HTTPS applies to the Grafana web interface only. Spark still sends metrics to port `2003` as plain Graphite, and VictoriaMetrics on port `8428` uses plain HTTP.

## Protect the metrics from deletion

VictoriaMetrics has no authentication, and Grafana forwards requests to it for every user who is allowed to view dashboards. A logged-in user with read-only access to Grafana can therefore still delete metrics by calling the Grafana API directly.

Set `VM_ADMIN_AUTH_KEY` to close this. The VictoriaMetrics endpoints that delete data or change its state then answer only to requests that pass the key in the `authKey` query argument:

```bash
docker run -p 3000:3000 -p 2003:2003 \
  -e VM_ADMIN_AUTH_KEY='change-me' \
  -d lucacanali/spark-dashboard:v02
```

This covers deleting series, snapshots, forced merges and flushes, and cache resets. Queries are not affected. Writing metrics is not restricted either: Spark needs it on port `2003`, which has no authentication.

## Persisting VictoriaMetrics Data Across Restarts
By default, VictoriaMetrics does not retain data between container restarts—each time the container starts, it begins with an empty dataset. 
To preserve historical metrics, you need to mount a persistent volume for data storage.

Below is an example of how to do this using a local directory:

```
# Create a directory to store VictoriaMetrics data
mkdir metrics_data

# Run the container with the local directory mounted as the data volume.
# This ensures your metrics history survives container restarts.
docker run --network=host \
  -v ./metrics_data:/victoria-metrics-data \
  -d lucacanali/spark-dashboard:v02
```

## Example of how to build the image:
```
cd dockerfiles_v2
docker build -t spark-dashboard:v02 .
```

Multi-architecture build and push (needs a buildx builder with arm64 support):
```
cd dockerfiles_v2
docker buildx build --platform linux/amd64,linux/arm64 \
  -t lucacanali/spark-dashboard:v02 --push .
```
