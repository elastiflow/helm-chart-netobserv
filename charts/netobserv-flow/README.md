# netObserv Helm Chart

- [netObserv Helm Chart](#netobserv-helm-chart)
  - [Overview](#overview)
  - [Installation](#installation)
  - [Configuration](#configuration)
    - [License Setup](#license-setup)
    - [Prometheus Operator ServiceMonitor](#prometheus-operator-servicemonitor)
    - [Running several replicas](#running-several-replicas)
    - [OpenShift](#openshift)
  - [License](#license)

## Overview

The ElastiFlow Unified Flow Collector receives, decodes, transforms, normalizes, translates and enriches network flow records and telemetry sent from network devices and applications using IPFIX, Netflow, sFlow and AWS VPC Flow Logs. The resulting records can be sent to various platforms and services, including:

- Elasticsearch
- Elastic Cloud
- Elastic Cloud Enterprise
- OpenSearch
- AWS OpenSearch Service
- Apache Kafka
- Confluent Platform
- Redpanda
- Splunk
- Cribl Stream

## Installation

```sh
helm repo add netobserv https://elastiflow.github.io/helm-chart-netobserv/
helm repo update
helm install netobserv netobserv/netobserv
```

## Configuration

### License Setup

To configure an ElastiFlow license key, you can add the following to your `values.yaml`:

```yaml
license:
  createSecret: true
```

Then make sure to use helm's `set` option to configure the license key when installing the chart. For example:

```sh
helm install netobserv netobserv/netobserv \
  --set license.licenseKey="licensekeygoeshere"
```

For additional kubernetes configuration information, please refer to the comments in the [default values file](./charts/netobserv/values.yaml).

For additional environment configurations, please refer to the [configuration reference guide](https://docs.elastiflow.com/flowcoll/configuration).

### Prometheus Operator ServiceMonitor

If you use the Prometheus Operator, you can enable a `ServiceMonitor` to scrape metrics from the flow collector Service.

Quick start:

```yaml
serviceMonitor:
  enabled: true
  # If your Prometheus Operator selects ServiceMonitors by label, add it here
  labels:
    release: prometheus
  # Scrape the Service's named port
  portName: api
  path: /metrics
  interval: 30s
  scrapeTimeout: 10s
```

### Running several replicas

The chart runs one replica by default, so collection stops while that pod moves to another node. To keep a collector running during node drains and pod failures, run at least two:

```yaml
replicaCount: 2
```

A drain evicts one Ready pod at a time (`pdb`). Kubernetes already prefers to place the replicas on separate nodes and zones, so `topologySpreadConstraints` is only needed to require it. A `ScheduleAnyway` constraint on a label that your nodes do not have, such as the zone on many on-premises clusters, turns that preference off.

What several replicas do not give you:

- NetFlow v9 and IPFIX templates are kept in memory by the pod that received them and are not shared. When an exporter lands on a different pod, its flows are dropped until it sends its templates again. A shorter template refresh interval on the exporter shortens that gap. NetFlow v5 and sFlow do not use templates.
- NetFlow, IPFIX and sFlow arrive over UDP, so anything sent to a pod that has just gone away is lost.
- An exporter that keeps the same source port normally stays on one pod. More replicas help with many exporters, and do not split the load of a single busy one.
- The licensed flow rate covers all replicas together. Set `EF_LICENSE_FLOW_RECORDS_PER_SECOND` in `env` to each replica's share. The Community and Basic licenses do not allow several instances.

### OpenShift

The `restricted-v2` SCC assigns the user ID itself and rejects the chart's fixed `runAsUser: 1000`. Unset it, and unset the group so the pod runs with group 0, which can write to `/var/lib/elastiflow`:

```yaml
podSecurityContext:
  runAsUser: null
  runAsGroup: null
securityContext:
  runAsUser: null
```

These values have not been run on a real OpenShift cluster. The MaxMind and dashboard import containers use other images and were not checked.

## License

This project is licensed under the [Apache 2.0 License](./LICENSE).
