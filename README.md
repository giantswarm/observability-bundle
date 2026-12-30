[![CircleCI](https://dl.circleci.com/status-badge/img/gh/giantswarm/observability-bundle/tree/main.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/gh/giantswarm/observability-bundle/tree/main)

# observability-bundle chart

The observability bundle provides all necessary components to enable observability capabilities in a workload cluster.

## Apps

* alloy-app
* prometheus-operator-crd
* kube-prometheus-stack-app
* prometheus-agent
* promtail-app
* grafana-agent-app

## Installing

You can install this app onto a workload cluster by creating an [App resource](https://docs.giantswarm.io/reference/platform-api/crd/apps.application.giantswarm.io/) in the management cluster, as explained in [Getting started deploying an app with the App Platform](https://docs.giantswarm.io/tutorials/fleet-management/app-platform/deploy-app/).

## Upgrading

See our [upgrade guide](./docs/upgrade.md).

## Configuring

### values.yaml

for each app you can use `userConfig` to supply values
or `extraConfigs` as secret or configmap

On large clusters, see [Sharding kube-state-metrics](./docs/kube-state-metrics-sharding.md).
