# Spark Dashboard v2 Helm Chart

This chart installs Spark Dashboard v2 on Kubernetes. It runs the v2 container image in one pod, with:

- Grafana for visualization, on port `3000`
- Telegraf for Graphite ingestion, on port `2003`
- VictoriaMetrics for metrics storage, on port `8428`

Contents:

- [Install](#install)
- [Endpoints](#endpoints)
- [Exposing the dashboard](#exposing-the-dashboard)
- [Combining options](#combining-options)
- [Grafana admin password](#grafana-admin-password)
- [Grafana HTTPS](#grafana-https)
- [Choosing the dashboards](#choosing-the-dashboards)
- [Other Grafana settings](#other-grafana-settings)
- [Values](#values)
- [Upgrade and uninstall](#upgrade-and-uninstall)
- [Troubleshooting](#troubleshooting)

## Install

Run the commands from the root of the repository.

```bash
helm install spark-dashboard ./charts_v2
```

By default the chart keeps the metrics on a persistent volume, which needs a storage class. If your cluster has no default storage class, or you do not need to keep metrics when the pod restarts, install without persistence. The metrics are then kept in the pod and are lost when it restarts:

```bash
helm install spark-dashboard ./charts_v2 --set persistence.enabled=false
```

To use a specific storage class:

```bash
helm install spark-dashboard ./charts_v2 --set persistence.storageClass=<your-storage-class>
```

Check that the pod is `Running`:

```bash
kubectl get pods -l app.kubernetes.io/name=spark-dashboard-v2
kubectl get svc spark-dashboard-v2
```

The Deployment, the Service and the other resources are named `spark-dashboard-v2`, whatever the name of the Helm release. Set `fullnameOverride` to change the name, for example to install the chart twice in one namespace.

## Endpoints

The address of Grafana and of the Graphite endpoint for Spark depends on where you connect from:

| Connecting from | Graphite endpoint for Spark | Grafana |
|---|---|---|
| Inside the cluster, same namespace | `spark-dashboard-v2:2003` | `http://spark-dashboard-v2:3000` |
| Outside, with the default `NodePort` service | `<node-address>:<node-port>` | `http://<node-address>:<node-port>` |
| Outside, with a `LoadBalancer` service | `<external-ip>:2003` | `http://<external-ip>:3000` |
| Your machine, with port-forwarding | `localhost:2003` | `http://localhost:3000` |

`<node-address>` is the IP or DNS name of any cluster node. `kubectl get svc spark-dashboard-v2` shows the node ports and, for a `LoadBalancer` service, the external IP. If HTTPS is enabled, the Grafana addresses start with `https://`.

For a quick test from your machine, use port-forwarding:

```bash
kubectl port-forward svc/spark-dashboard-v2 3000:3000 2003:2003
```

Use the Graphite endpoint as the host and port of the Graphite sink in the Spark configuration, see [Configure Apache Spark](../README.md#configure-apache-spark) in the main README.

The default login is `admin` / `admin`. See [Grafana admin password](#grafana-admin-password) to change it.

## Exposing the dashboard

### Fixed node ports

With a `NodePort` service, Kubernetes assigns random node ports, and they change each time the service is recreated, for example after `helm uninstall` and `helm install`. To keep the same endpoints, set the node ports explicitly:

```bash
helm upgrade --install spark-dashboard ./charts_v2 \
  --set persistence.enabled=false \
  --set service.grafana.nodePort=30300 \
  --set service.graphite.nodePort=32003
```

Grafana is then available at `http://<node-address>:30300` and Spark sends metrics to `<node-address>:32003`. The ports must be free and inside the node port range of the cluster, `30000-32767` by default. `service.victoriametrics.nodePort` sets the node port of VictoriaMetrics in the same way.

### Load balancer

To expose Grafana and Graphite outside the cluster with a stable external address, use a `LoadBalancer` service:

```bash
helm install spark-dashboard ./charts_v2 \
  --set persistence.enabled=false \
  --set service.type=LoadBalancer
```

Wait for the external IP with `kubectl get svc spark-dashboard-v2 -w`. To accept connections only from some networks, list them in `service.loadBalancerSourceRanges`.

### VictoriaMetrics port

VictoriaMetrics has no authentication: anyone who reaches port `8428` can read and delete all metrics. Grafana and Telegraf reach it inside the pod, so it does not need to be exposed.

- With a `NodePort` or `ClusterIP` service, the port is part of the service by default. To leave it out, set `service.victoriametrics.enabled=false`. This is recommended with `NodePort`, which opens the port on every node.
- With a `LoadBalancer` service, the port is left out by default. To expose it, set `service.victoriametrics.exposeOnLoadBalancer=true`.

To reach VictoriaMetrics when it is not exposed, for example its web interface at `http://localhost:8428/vmui/`, forward the port of the pod:

```bash
kubectl port-forward deploy/spark-dashboard-v2 8428:8428
```

## Combining options

Each `helm upgrade --install` command applies only the options given with it; anything set by an earlier command goes back to the chart default. The examples in this document each show one option on its own. To use several options together, put them in one values file, for example:

```yaml
# my-values.yaml
persistence:
  enabled: false
service:
  type: LoadBalancer
grafana:
  https:
    enabled: true
    secretName: spark-dashboard-grafana-tls
  envFromSecret: spark-dashboard-grafana
```

```bash
helm upgrade --install spark-dashboard ./charts_v2 -f my-values.yaml
```

Keep the values file of a deployment outside this repository, or under a name that `.gitignore` excludes, such as `my-values.yaml`. Do not write passwords in it: put them in a Kubernetes Secret and reference it with `grafana.envFromSecret`, see [Other Grafana settings](#other-grafana-settings).

## Grafana admin password

Grafana uses `admin` as the default username and password. There are two ways to set the password.

**With a Secret that you create**, which keeps the password out of values files and of the Helm release:

```bash
kubectl create secret generic spark-dashboard-grafana \
  --from-literal=GF_SECURITY_ADMIN_PASSWORD='<password>'

helm upgrade --install spark-dashboard ./charts_v2 \
  --set grafana.envFromSecret=spark-dashboard-grafana
```

**With the value `grafana.adminPassword`**, which is simpler for a test:

```bash
helm upgrade --install spark-dashboard ./charts_v2 \
  --set grafana.adminPassword='<password>'
```

The chart then creates a Kubernetes Secret with the password and configures Grafana to read it from a mounted file. The password is also stored in the values of the Helm release, where `helm get values` shows it.

The password is applied when the pod starts. After changing it on an existing release, restart the pod:

```bash
kubectl rollout restart deployment/spark-dashboard-v2
```

## Grafana HTTPS

By default, Grafana listens with HTTP on port `3000`. To use HTTPS, first get a certificate for the name that users open in the browser. For testing, `openssl` can be used to generate a self-signed certificate:

```bash
openssl req -x509 -newkey rsa:4096 -nodes -days 365 \
  -keyout tls.key \
  -out tls.crt \
  -subj "/CN=dashboard.example.com" \
  -addext "subjectAltName=DNS:dashboard.example.com"
```

The certificate is valid only for the names listed in `subjectAltName`. Use a DNS name that points to the external IP of the service, or add `IP:<external-ip>` to `subjectAltName`. Browsers warn about a self-signed certificate until you trust it.

With a certificate issued by a certificate authority, put the certificate of the server first in `tls.crt`, followed by the intermediate certificates of the authority, so that Grafana serves the full chain.

Then create a Kubernetes TLS secret and enable the chart option:

```bash
kubectl create secret tls spark-dashboard-grafana-tls \
  --cert=./tls.crt \
  --key=./tls.key

helm upgrade --install spark-dashboard ./charts_v2 \
  --set persistence.enabled=false \
  --set grafana.https.enabled=true \
  --set grafana.https.secretName=spark-dashboard-grafana-tls
```

Do not commit `tls.key`. The `.gitignore` of this repository excludes `*.key` files and the `certs` directory.

The chart expects the secret keys to be `tls.crt` and `tls.key`. If your secret uses different key names, set:

```bash
helm upgrade --install spark-dashboard ./charts_v2 \
  --set grafana.https.enabled=true \
  --set grafana.https.secretName=spark-dashboard-grafana-tls \
  --set grafana.https.certFile=grafana.crt \
  --set grafana.https.certKey=grafana.key
```

Set `grafana.https.rootUrl` when Grafana is served through a DNS name or external URL:

```bash
helm upgrade --install spark-dashboard ./charts_v2 \
  --set grafana.https.enabled=true \
  --set grafana.https.secretName=spark-dashboard-grafana-tls \
  --set grafana.https.rootUrl=https://dashboard.example.com:3000/
```

Grafana reads the certificate when the pod starts. To replace it, update the Secret and restart the pod:

```bash
kubectl create secret tls spark-dashboard-grafana-tls \
  --cert=./tls.crt --key=./tls.key \
  --dry-run=client -o yaml | kubectl apply -f -
kubectl rollout restart deployment/spark-dashboard-v2
```

HTTPS applies to the Grafana web interface only. Spark still sends metrics to port `2003` as plain Graphite, and VictoriaMetrics on port `8428` uses plain HTTP.

## Choosing the dashboards

The chart installs all the dashboards in its `grafana_dashboards` directory. To install only some of them, list their file names in `grafana.dashboards`:

```yaml
grafana:
  dashboards:
    - Spark_Perf_Dashboard_v04_PromQL.json
```

`Spark_Perf_Dashboard_v04_PromQL.json` is the page shown after login and must be in the list.

To add a dashboard of your own, put its JSON file in `grafana_dashboards` and upgrade the release.

## Other Grafana settings

For Grafana settings that the chart has no option for, such as single sign-on, use these two values:

- `grafana.extraConfig`: text added to the end of `grafana.ini`.
- `grafana.envFromSecret`: name of an existing Secret. Each key becomes an environment variable of the pod. Grafana reads variables named `GF_<SECTION>_<KEY>` as settings, so the Secret can hold values that should not be in a values file.

For example, to log in through an OAuth provider, keep the client secret in a Kubernetes Secret:

```bash
kubectl create secret generic spark-dashboard-grafana \
  --from-literal=GF_AUTH_GENERIC_OAUTH_CLIENT_SECRET='<client secret>'
```

and put the other settings in a values file:

```yaml
grafana:
  envFromSecret: spark-dashboard-grafana
  extraConfig: |
    [auth.generic_oauth]
    enabled = true
    name = My SSO
    client_id = spark-dashboard
    scopes = openid profile email
    auth_url = https://sso.example.com/auth
    token_url = https://sso.example.com/token
    api_url = https://sso.example.com/userinfo
```

OAuth logins need HTTPS and `grafana.https.rootUrl`, see [Grafana HTTPS](#grafana-https). The admin password can be set in the same Secret with the key `GF_SECURITY_ADMIN_PASSWORD`, instead of `grafana.adminPassword`.

The same Secret can hold `VM_ADMIN_AUTH_KEY`, which protects the metrics from being deleted by users with read-only access to Grafana. See [Protect the metrics from deletion](../dockerfiles_v2/README.md#protect-the-metrics-from-deletion).

To add or change a key of the Secret later:

```bash
kubectl patch secret spark-dashboard-grafana --type merge \
  -p '{"stringData":{"VM_ADMIN_AUTH_KEY":"<key>"}}'
```

These settings are applied when the pod starts. After changing them on an existing release, restart the pod:

```bash
kubectl rollout restart deployment/spark-dashboard-v2
```

## Values

| Value | Default | Description |
|---|---|---|
| `image.repository` | `lucacanali/spark-dashboard` | Container image |
| `image.tag` | `v02` | Image tag |
| `image.pullPolicy` | `IfNotPresent` | Use `Always` to pick up a tag that was pushed again |
| `fullnameOverride` | `spark-dashboard-v2` | Name of the Deployment, the Service and the other resources |
| `nameOverride` | `""` | Replaces the chart name in the `app.kubernetes.io/name` label |
| `grafana.adminPassword` | `""` | Password of the Grafana `admin` user. When empty, the password is `admin`, or the one set through `grafana.envFromSecret` |
| `grafana.dashboards` | `[]` | File names of the dashboards to install. When empty, all of them |
| `grafana.extraConfig` | `""` | Text added to the end of `grafana.ini` |
| `grafana.envFromSecret` | `""` | Name of an existing Secret whose keys become environment variables of the pod |
| `grafana.https.enabled` | `false` | Serve Grafana with HTTPS |
| `grafana.https.secretName` | `""` | TLS Secret with the certificate and the key. Required with HTTPS |
| `grafana.https.certFile` | `tls.crt` | Key of the certificate in the Secret |
| `grafana.https.certKey` | `tls.key` | Key of the private key in the Secret |
| `grafana.https.mountPath` | `/etc/grafana/certs` | Where the Secret is mounted in the pod |
| `grafana.https.rootUrl` | `""` | Public URL of Grafana, needed for OAuth logins |
| `service.type` | `NodePort` | `NodePort`, `LoadBalancer` or `ClusterIP` |
| `service.grafana.port` | `3000` | Service port of Grafana |
| `service.grafana.nodePort` | `""` | Fixed node port of Grafana. When empty, Kubernetes assigns one |
| `service.graphite.port` | `2003` | Service port of the Graphite endpoint |
| `service.graphite.nodePort` | `""` | Fixed node port of the Graphite endpoint |
| `service.victoriametrics.enabled` | `true` | Include the VictoriaMetrics port in a `NodePort` or `ClusterIP` service |
| `service.victoriametrics.exposeOnLoadBalancer` | `false` | Include the VictoriaMetrics port in a `LoadBalancer` service |
| `service.victoriametrics.port` | `8428` | Service port of VictoriaMetrics |
| `service.victoriametrics.nodePort` | `""` | Fixed node port of VictoriaMetrics |
| `service.loadBalancerSourceRanges` | `[]` | Networks allowed to connect to a `LoadBalancer` service |
| `persistence.enabled` | `true` | Keep the metrics on a persistent volume. When `false`, they are lost when the pod restarts |
| `persistence.storageClass` | `""` | Storage class of the volume. When empty, the default of the cluster |
| `persistence.accessMode` | `ReadWriteOnce` | Access mode of the volume |
| `persistence.size` | `5Gi` | Size of the volume |
| `resources` | `{}` | CPU and memory requests and limits of the container |
| `podAnnotations` | `{}` | Annotations of the pod |
| `nodeSelector`, `tolerations`, `affinity` | empty | Scheduling constraints of the pod |

The `targetPort` values under `service` are the ports of the container and do not normally change.

## Upgrade and uninstall

```bash
helm upgrade --install spark-dashboard ./charts_v2
```

An upgrade that changes the pod stops the running pod before starting the new one, so the dashboard is unavailable for a short time. Metrics sent by Spark during that time are lost. Without persistence, the metrics collected so far are lost as well.

```bash
helm uninstall spark-dashboard
```

Uninstalling removes the persistent volume claim of the chart, and with it the stored metrics, unless the storage class retains volumes.

## Troubleshooting

If the pod stays `Pending`, check whether the persistent volume claim is waiting for a storage class:

```bash
kubectl get pvc
kubectl describe pod -l app.kubernetes.io/name=spark-dashboard-v2
kubectl get storageclass
```

If your cluster has no suitable storage class, reinstall with:

```bash
helm uninstall spark-dashboard
helm install spark-dashboard ./charts_v2 --set persistence.enabled=false
```

If the pod restarts or Grafana does not answer, read the log of the pod. The container prints which component failed to start:

```bash
kubectl logs deploy/spark-dashboard-v2
```

If the service exists but external `NodePort` access is refused, verify that the pod and service work inside the cluster first:

```bash
kubectl get endpoints spark-dashboard-v2
kubectl run netcheck --rm -it --image=busybox:1.36 --restart=Never -- sh
```

From the debug shell:

```sh
nc -vz spark-dashboard-v2 3000
nc -vz spark-dashboard-v2 2003
```

If those in-cluster checks pass, the chart is working and the remaining issue is external cluster networking, firewall rules, or `NodePort` exposure.

If you install with `service.type=LoadBalancer` and `EXTERNAL-IP` stays pending, your cluster likely does not have load balancer integration configured. In that case, use `NodePort`, install a load balancer solution such as MetalLB, or ask your cluster administrators for the supported external exposure mechanism.
