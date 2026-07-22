# Dashboard 00 - Operations Center

This document contains every query used by the Operations Center dashboard.

All panels reference only these queries.

---

# Variables

## Site

Datasource: Loki

Label

```
label_values(site)
```

---

## Cluster

Datasource: Loki

```
label_values(cluster)
```

---

## Environment

Datasource: Loki

```
label_values(environment)
```

---

## Namespace

Datasource: Loki

```
label_values(namespace)
```

---

## Application

Datasource: Loki

```
label_values(application)
```

---

## Component

Datasource: Loki

```
label_values(component)
```

---

## Severity

Datasource: Loki

```
label_values(severity)
```

---

# Overview

## Sites

Prometheus

```
count(count by(site) (up))
```

Description

Number of monitored sites.

---

## Clusters

Prometheus

```
count(count by(cluster)(kube_node_info))
```

---

## Ready Nodes

```
sum(kube_node_status_condition{
condition="Ready",
status="true"
})
```

---

## Running Pods

```
sum(kube_pod_status_phase{
phase="Running"
})
```

---

## CPU Utilization

```
100 -
(
avg(
rate(
node_cpu_seconds_total{
mode="idle"
}[5m]
)
) * 100
)
```

---

## Memory Utilization

```
100 -
(
avg(
node_memory_MemAvailable_bytes
/
node_memory_MemTotal_bytes
) * 100
)
```

---

## Filesystem Usage

```
100 -
(
sum(node_filesystem_avail_bytes)
/
sum(node_filesystem_size_bytes)
*100
)
```

---

## Critical Alerts

```
count(ALERTS{
alertstate="firing",
severity="critical"
})
```

---

## Warning Alerts

```
count(ALERTS{
alertstate="firing",
severity="warning"
})
```

---

## Log Rate

Loki

```
sum(
rate(
{
cluster=~"$cluster"
}[5m]
)
)
```

Logs/sec

---

# Site Health

Prometheus

```
sum by(site)(
kube_node_status_condition{
condition="Ready",
status="true"
}
)
```

Future versions will calculate a health score using:

- Ready nodes
- Active alerts
- Pod restarts
- Error rate

---

# Cluster Health

```
sum by(cluster)(
kube_node_status_condition{
condition="Ready",
status="true"
}
)
```

---

# Top Applications

Loki

```
topk(
10,
sum by(application)(
count_over_time(
{
cluster=~"$cluster"
}[5m]
)
)
)
```

---

# Top Components

Loki

```
topk(
10,
sum by(component)(
count_over_time(
{
cluster=~"$cluster"
}[5m]
)
)
)
```

---

# Error Rate

```
sum by(severity)
(
rate(
{
severity=~"ERROR|WARN|CRITICAL"
}[5m]
)
)
```

---

# Log Volume

```
sum by(application)
(
rate(
{
cluster=~"$cluster"
}[5m]
)
)
```

---

# Recent Critical Events

```
{
cluster=~"$cluster",
severity="CRITICAL"
}
```

Limit

100

Newest first

Columns

- Time
- Site
- Cluster
- Namespace
- Component
- Application
- Message

---

# Live Logs

```
{
cluster=~"$cluster",
site=~"$site"
}
```

Columns

- Timestamp
- Site
- Cluster
- Namespace
- Application
- Component
- Severity
- Log Message

Refresh

5 seconds

Newest first

---

# Pod Restarts

Prometheus

```
topk(
20,
increase(
kube_pod_container_status_restarts_total[24h]
)
)
```

---

# Image Pull Errors

```
count by(namespace)(
kube_pod_container_status_waiting_reason{
reason="ImagePullBackOff"
}
)
```

---

# CrashLoopBackOff

```
count by(namespace)(
kube_pod_container_status_waiting_reason{
reason="CrashLoopBackOff"
}
)
```

---

# OOMKilled

```
increase(
kube_pod_container_status_last_terminated_reason{
reason="OOMKilled"
}[24h]
)
```

---

# Node Pressure

Memory Pressure

```
sum(
kube_node_status_condition{
condition="MemoryPressure",
status="true"
}
)
```

Disk Pressure

```
sum(
kube_node_status_condition{
condition="DiskPressure",
status="true"
}
)
```

PID Pressure

```
sum(
kube_node_status_condition{
condition="PIDPressure",
status="true"
}
)
```

Network Unavailable

```
sum(
kube_node_status_condition{
condition="NetworkUnavailable",
status="true"
}
)
```

---

# Future Panels

Deployment Availability

PVC Usage

Ingress Errors

Envoy Metrics

Longhorn

Fleet

Rancher

API Server

Scheduler

Controller Manager

etcd

Audit

SELinux

Certificate Expiration

Backup Status

UPS Status

Power Consumption