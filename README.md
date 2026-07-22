
# Operations Center

Version: 0.1.0

Grafana: 11.x

Datasource Requirements:

- Prometheus
- Loki

---

## Purpose

The Operations Center dashboard is intended to become the main landing page for Kubernetes operators.

Instead of exposing hundreds of unrelated metrics, this dashboard answers five operational questions:

1. Is anything broken?
2. Which site is affected?
3. Which cluster is affected?
4. Infrastructure or application?
5. Where should I investigate next?

Every panel exists to answer one of these questions.

---

## Dashboard Variables

| Variable | Description |
|------------|------------|
| site | Physical or logical site |
| cluster | Kubernetes cluster |
| environment | Production / Test / Dev |
| namespace | Kubernetes namespace |
| application | Application name |
| component | Logical component |
| severity | Log severity |

---

## Dashboard Layout

```
+-------------------------------------------------------------+
| Operations Center                                           |
+-------------------------------------------------------------+
| Global Variables                                             |
+-------------------------------------------------------------+
| Overview                                                     |
+-------------------------------------------------------------+
| Site Health             Error Trend                         |
+-------------------------------------------------------------+
| Cluster Health          Resource Usage                      |
+-------------------------------------------------------------+
| Top Applications        Top Components                      |
+-------------------------------------------------------------+
| Critical Events                                          |
+-------------------------------------------------------------+
| Live Logs                                                  |
+-------------------------------------------------------------+
```

---

## Required Prometheus Metrics

Node Exporter

- node_cpu_seconds_total
- node_memory_MemAvailable_bytes
- node_memory_MemTotal_bytes
- node_filesystem_avail_bytes
- node_filesystem_size_bytes

kube-state-metrics

- kube_node_info
- kube_node_status_condition
- kube_pod_status_phase
- kube_namespace_status_phase
- kube_deployment_status_replicas_available
- kube_persistentvolumeclaim_resource_requests_storage_bytes

Alertmanager

- ALERTS

---

## Required Loki Labels

Every log should contain:

site

cluster

environment

application

component

severity

namespace

container

node

---

## Navigation

Dashboard Links

Operations Center

↓

Sites

↓

Clusters

↓

Nodes

↓

Applications

↓

Logs

↓

Alerts

---

## Refresh

Recommended refresh:

30 seconds

Recommended time range:

Last 6 hours

---

## Status Panels

Overview

- Sites
- Clusters
- Nodes
- Pods
- CPU
- Memory
- Storage
- Critical Alerts
- Warning Alerts
- Log Rate

---

## Health Panels

Site Health

Cluster Health

Resource Usage

Error Trend

Critical Events

Live Logs

---

## Future Improvements

Version 0.2

- Drill-down navigation
- Cluster health score
- Site health score
- Alert correlation
- Maintenance mode

Version 0.3

- Capacity prediction
- Incident timeline
- SLO overview
Version: 0.1.0

Grafana: 11.x

Datasource Requirements:

- Prometheus
- Loki

---

## Purpose

The Operations Center dashboard is intended to become the main landing page for Kubernetes operators.

Instead of exposing hundreds of unrelated metrics, this dashboard answers five operational questions:

1. Is anything broken?
2. Which site is affected?
3. Which cluster is affected?
4. Infrastructure or application?
5. Where should I investigate next?

Every panel exists to answer one of these questions.

---

## Dashboard Variables

| Variable | Description |
|------------|------------|
| site | Physical or logical site |
| cluster | Kubernetes cluster |
| environment | Production / Test / Dev |
| namespace | Kubernetes namespace |
| application | Application name |
| component | Logical component |
| severity | Log severity |

---

## Dashboard Layout

```
+-------------------------------------------------------------+
| Operations Center                                           |
+-------------------------------------------------------------+
| Global Variables                                             |
+-------------------------------------------------------------+
| Overview                                                     |
+-------------------------------------------------------------+
| Site Health             Error Trend                         |
+-------------------------------------------------------------+
| Cluster Health          Resource Usage                      |
+-------------------------------------------------------------+
| Top Applications        Top Components                      |
+-------------------------------------------------------------+
| Critical Events                                          |
+-------------------------------------------------------------+
| Live Logs                                                  |
+-------------------------------------------------------------+
```

---

## Required Prometheus Metrics

Node Exporter

- node_cpu_seconds_total
- node_memory_MemAvailable_bytes
- node_memory_MemTotal_bytes
- node_filesystem_avail_bytes
- node_filesystem_size_bytes

kube-state-metrics

- kube_node_info
- kube_node_status_condition
- kube_pod_status_phase
- kube_namespace_status_phase
- kube_deployment_status_replicas_available
- kube_persistentvolumeclaim_resource_requests_storage_bytes

Alertmanager

- ALERTS

---

## Required Loki Labels

Every log should contain:

site

cluster

environment

application

component

severity

namespace

container

node

---

## Navigation

Dashboard Links

Operations Center

↓

Sites

↓

Clusters

↓

Nodes

↓

Applications

↓

Logs

↓

Alerts

---

## Refresh

Recommended refresh:

30 seconds

Recommended time range:

Last 6 hours

---

## Status Panels

Overview

- Sites
- Clusters
- Nodes
- Pods
- CPU
- Memory
- Storage
- Critical Alerts
- Warning Alerts
- Log Rate

---

## Health Panels

Site Health

Cluster Health

Resource Usage

Error Trend

Critical Events

Live Logs

---

## Future Improvements

Version 0.2

- Drill-down navigation
- Cluster health score
- Site health score
- Alert correlation
- Maintenance mode

Version 0.3

- Capacity prediction
- Incident timeline
- SLO overview