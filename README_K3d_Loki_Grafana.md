# K3d Loki and Grafana Monitoring Lab

A hands-on Kubernetes observability lab that deploys **Grafana Loki** for log aggregation and **Grafana** for log exploration and visualization on a local **K3d Kubernetes cluster**.

The lab demonstrates how to create a Kubernetes cluster, deploy Loki and Grafana with Helm, connect Grafana to Loki, send a test log to Loki, and retrieve that log through Grafana Explore.

## Project Overview

### Objectives

- Create a lightweight Kubernetes cluster using K3d.
- Deploy Loki using Helm.
- Enable persistent storage for Loki.
- Deploy Grafana using Helm.
- Configure Loki as a Grafana data source.
- Push a sample log to Loki through its HTTP API.
- Query and view the log in Grafana Explore.

### Architecture

```text
                    Sample application / curl
                              |
                              | HTTP push
                              v
                    Loki Gateway Service
                              |
                              v
                         Loki (Pod)
                              |
                              v
                    Persistent Volume (PVC)
                              |
                              | LogQL query
                              v
                    Grafana (Explore UI)
                              |
                              v
                       Displayed Logs
```

**Components**

| Component | Purpose |
|---|---|
| K3d | Runs a lightweight Kubernetes cluster using Docker |
| Kubernetes | Orchestrates Loki and Grafana workloads |
| Helm | Installs and manages the Kubernetes applications |
| Loki | Collects, stores, and queries log data |
| Grafana | Provides a user interface to explore and visualize logs |
| PersistentVolumeClaim (PVC) | Provides persistent storage for Loki data |

## Environment and Versions

Versions used while completing this lab:

| Tool / Component | Version |
|---|---|
| Docker | 29.9.2 |
| K3d | v5.9.0 |
| kubectl | v1.37.2 |
| Helm | v4.3.1 |
| Loki Helm chart | 21.6.5 |
| Loki application | 3.7.11 |
| Grafana Helm chart | 14.7.1 |
| Grafana application | 13.3.2 |

> Versions and outputs above describe this lab environment. Your versions may differ if you use a newer environment.

## 1. Create the K3d Cluster

Create a cluster named `loki-grafana-lab` with one server node and one agent node:

```bash
k3d cluster create loki-grafana-lab \
  --servers 1 \
  --agents 1 \
  --port "8080:80@loadbalancer"
```

Check the cluster:

```bash
kubectl cluster-info
kubectl get nodes -o wide
```

Both Kubernetes nodes should show `Ready`.

## 2. Create the Monitoring Namespace

```bash
kubectl create namespace monitoring
```

Verify:

```bash
kubectl get namespaces
```

## 3. Add the Helm Repositories

Add the Grafana Community chart repository:

```bash
helm repo add grafana-community https://grafana-community.github.io/helm-charts
helm repo update
```

The lab uses the Grafana Community charts for both Loki and Grafana.

## 4. Configure Loki

Create a file named `loki-values.yaml` in the project directory.

```yaml
deploymentMode: Monolithic

loki:
  auth_enabled: false

  commonConfig:
    replication_factor: 1

  schemaConfig:
    configs:
      - from: "2024-04-01"
        store: tsdb
        object_store: filesystem
        schema: v13
        index:
          prefix: index_
          period: 24h

  useTestSchema: false

  storage:
    type: filesystem
    filesystem:
      chunks_directory: /var/loki/chunks
      rules_directory: /var/loki/rules

  limits_config:
    allow_structured_metadata: true
    volume_enabled: true

  pattern_ingester:
    enabled: true

singleBinary:
  replicas: 1
  persistence:
    enabled: true
    size: 5Gi

backend:
  replicas: 0

read:
  replicas: 0

write:
  replicas: 0

gateway:
  enabled: true
  replicas: 2

chunksCache:
  enabled: false

resultsCache:
  enabled: false
```

### Important Loki settings

- `deploymentMode: Monolithic` runs Loki as a single-binary deployment, suitable for this small lab.
- `useTestSchema: false` uses the explicitly configured schema instead of the chart's test schema.
- `schemaConfig` defines the TSDB index schema and filesystem object storage.
- `storage.type: filesystem` stores Loki data on the configured filesystem.
- `volume_enabled: true` enables the volume-related LogQL functionality.
- `allow_structured_metadata: true` enables structured metadata.
- `singleBinary.persistence.enabled: true` enables persistent storage for the Loki pod.
- `size: 5Gi` requests a 5 GiB persistent volume.
- `replication_factor: 1` is appropriate for this single-replica lab, not a highly available production deployment.
- The gateway provides an HTTP endpoint for log ingestion and queries.

## 5. Install Loki Using Helm

```bash
helm upgrade --install loki grafana-community/loki \
  --version 21.6.5 \
  --namespace monitoring \
  -f loki-values.yaml \
  --wait \
  --timeout 10m
```

Check the Helm release and Kubernetes resources:

```bash
helm status loki -n monitoring
kubectl get pods -n monitoring -o wide
kubectl get services -n monitoring
kubectl get pvc -n monitoring
```

Expected checks:

- Loki pod is `Running` and ready.
- Loki gateway pods are `Running` and ready.
- Loki PVC is `Bound`.

The in-cluster Loki gateway URL is:

```text
http://loki-gateway.monitoring.svc.cluster.local
```

The log push endpoint is:

```text
http://loki-gateway.monitoring.svc.cluster.local/loki/api/v1/push
```

## 6. Configure Grafana

Create a file named `grafana-values.yaml`.

```yaml
replicas: 2

adminUser: admin
adminPassword: "ChangeMe-For-Lab-Only"

service:
  type: ClusterIP
  port: 80

persistence:
  enabled: false

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 512Mi

datasources:
  datasources.yaml:
    apiVersion: 1
    datasources:
      - name: Loki
        type: loki
        access: proxy
        url: http://loki-gateway.monitoring.svc.cluster.local
        isDefault: true
```

### Important Grafana settings

- `adminUser` and `adminPassword` define the lab login credentials.
- The Loki data source is provisioned automatically through Helm values.
- `access: proxy` makes Grafana send data-source requests from the Grafana server.
- The Loki URL uses Kubernetes service DNS, so Grafana can reach Loki inside the cluster.
- Grafana persistence is disabled for this temporary lab. Dashboard and UI changes may not survive pod replacement.

> **Security:** `ChangeMe-For-Lab-Only` is a demonstration password only. Do not use it in production. Use a Kubernetes Secret or an appropriate secret-management solution for real environments. Do not commit real credentials to GitHub.

## 7. Install Grafana Using Helm

```bash
helm upgrade --install grafana grafana-community/grafana \
  --version 14.7.1 \
  --namespace monitoring \
  -f grafana-values.yaml \
  --wait \
  --timeout 10m
```

Verify:

```bash
helm status grafana -n monitoring
kubectl get deployments -n monitoring
kubectl get pods -n monitoring
```

Grafana and Loki gateway deployments should become ready.

## 8. Access Grafana in GitHub Codespaces

Start port forwarding:

```bash
kubectl port-forward -n monitoring svc/grafana 3000:80
```

Keep this terminal running.

In GitHub Codespaces:

1. Open the **Ports** tab.
2. Find port `3000`.
3. Select **Open in Browser**.

Log in with the lab credentials:

```text
Username: admin
Password: ChangeMe-For-Lab-Only
```

If you need to retrieve the password stored in the Kubernetes Secret:

```bash
kubectl get secret grafana -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 --decode
echo
```

## 9. Verify the Loki Data Source in Grafana

1. Open Grafana.
2. Navigate to **Connections → Data sources** (the menu wording may vary slightly by Grafana version).
3. Open the data source named **Loki**.
4. Confirm the URL is:

   ```text
   http://loki-gateway.monitoring.svc.cluster.local
   ```

5. Select **Save & test**.
6. Confirm Grafana reports that the data source is successfully connected.

## 10. Send a Test Log to Loki

Open a separate terminal and start port forwarding for the Loki gateway:

```bash
kubectl port-forward -n monitoring svc/loki-gateway 3100:80
```

Keep this terminal running. The Kubernetes Service listens on port `80` and forwards traffic to the gateway container port.

From another terminal, push a sample log:

```bash
curl -H "Content-Type: application/json" \
  -XPOST -s "http://127.0.0.1:3100/loki/api/v1/push" \
  --data-raw "{\"streams\": [{\"stream\": {\"job\": \"test\", \"environment\": \"dev\"}, \"values\": [[\"$(date +%s)000000000\", \"Hello from K3d Loki Grafana monitoring lab\"]]}]}"
```

A successful push normally returns an empty response body.

## 11. Query Loki from the Terminal

Run:

```bash
curl -G -s "http://127.0.0.1:3100/loki/api/v1/query_range" \
  --data-urlencode 'query={job="test"}' | jq .
```

Expected result includes:

```json
{
  "status": "success",
  "data": {
    "resultType": "streams"
  }
}
```

The returned stream should contain labels similar to:

```text
environment=dev
job=test
service_name=test
```

And the log message:

```text
Hello from K3d Loki Grafana monitoring lab
```

## 12. View Logs in Grafana Explore

1. Open Grafana.
2. Select **Explore** from the left navigation.
3. Select the **Loki** data source.
4. Enter this LogQL query:

   ```logql
   {job="test"}
   ```

5. Run the query. If the time range is adjustable, choose a range that includes the time when the test log was sent (for example, **Last 15 minutes**).
6. Confirm the log line appears in the results.

### Verified Grafana result

The lab successfully displayed:

```text
Hello from K3d Loki Grafana monitoring lab
```

The Explore results showed one matching log line and labels including:

```text
environment=dev
job=test
service_name=test
```

This confirms that the sample log was ingested by Loki and retrieved through Grafana Explore.

## 13. Useful Troubleshooting Commands

Check all monitoring pods:

```bash
kubectl get pods -n monitoring -o wide
```

Check deployments and StatefulSets:

```bash
kubectl get deployments,statefulsets -n monitoring
```

Check services:

```bash
kubectl get services -n monitoring
```

Check Loki persistent volume claims:

```bash
kubectl get pvc -n monitoring
```

Inspect Loki logs:

```bash
kubectl logs -n monitoring loki-0
```

Inspect Grafana logs:

```bash
kubectl logs -n monitoring deployment/grafana
```

Describe a pod if it is not starting:

```bash
kubectl describe pod <pod-name> -n monitoring
```

Check recent namespace events:

```bash
kubectl get events -n monitoring --sort-by=.lastTimestamp
```

If a port-forward command is already running, use a different terminal for commands that need that forwarded port. Keep the port-forward terminal open while accessing the service.

## 14. Screenshots

Add your actual lab screenshots to a folder named `screenshots/` in this repository. Suggested filenames:

```text
screenshots/
├── k3d-nodes-ready.png
├── loki-pods-and-pvc.png
├── grafana-pods-running.png
├── grafana-loki-datasource-connected.png
└── grafana-explore-test-log.png
```

Then reference them in this README:

```markdown
![K3d nodes ready](screenshots/k3d-nodes-ready.png)

![Loki pods and PVC](screenshots/loki-pods-and-pvc.png)

![Grafana Loki data source connected](screenshots/grafana-loki-datasource-connected.png)

![Grafana Explore showing the test log](screenshots/grafana-explore-test-log.png)
```

Only add screenshots that you have actually captured and committed to the repository.

## 15. Clean Up the Lab

When you no longer need the lab, remove the Helm releases and cluster:

```bash
helm uninstall grafana -n monitoring
helm uninstall loki -n monitoring
k3d cluster delete loki-grafana-lab
```

> Deleting the cluster removes its Kubernetes resources and lab data. Back up anything you want to keep before cleanup.

## Key Learnings

- Created and inspected a Kubernetes cluster using K3d.
- Used Helm to install and manage Loki and Grafana.
- Configured Loki filesystem storage and a persistent volume claim.
- Connected Grafana to Loki using Kubernetes service DNS.
- Sent logs to Loki using its HTTP push API.
- Queried logs using LogQL.
- Verified log ingestion and visualization in Grafana Explore.

---

**Lab status:** Loki deployment, Grafana deployment, data-source connection, test-log ingestion, terminal query, and Grafana Explore verification completed successfully.
