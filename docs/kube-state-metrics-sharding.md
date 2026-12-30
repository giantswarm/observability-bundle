# Sharding kube-state-metrics

By default the bundle runs kube-state-metrics as a single pod. On a large cluster that pod can
serve more series than the monitoring agent scrapes within its timeout, and all kube-state-metrics
data goes missing. Sharding splits the series across several pods.

## When to enable it

As a rule of thumb, one kube-state-metrics pod should serve at most 200k series. This query shows
how many each pod served at most over the last day:

```promql
max_over_time(scrape_samples_post_metric_relabeling{job="kube-state-metrics", endpoint="http"}[1d])
```

It counts the series left after the bundle's drop rules, so the pod serves somewhat more, and a
failed scrape counts as 0, hence the maximum over a day.

Pick `replicas` so that each shard stays below that number.

## How to enable it

Set these values on the bundle:

```yaml
kubeStateMetrics:
  sharding:
    enabled: true
    replicas: 5
```

The bundle passes them to kube-prometheus-stack as `kube-state-metrics.autosharding.enabled` and
`kube-state-metrics.replicas`. kube-state-metrics then runs as a StatefulSet whose pods
[split the series among themselves][automated-sharding].

When `enabled` is `true`, these values override `autosharding` and `replicas` set for
kube-state-metrics through `userConfig.kubePrometheusStack.configMap`. Values from
`userConfig.kubePrometheusStack.secret`, or from an entry of `apps.kubePrometheusStack.extraConfigs`
that is a Secret or has a priority above 100, are merged later and still win. When `enabled` is
`false`, the bundle sets neither, and all of these apply as before.

## What to expect when changing it

- Enabling or disabling sharding replaces the Deployment with a StatefulSet or the other way
  round. kube-state-metrics data is missing until the new pods are scraped.
- Enabling or disabling it where kube-state-metrics already runs needs a manual step. With
  sharding the chart makes the kube-state-metrics Service headless, and Kubernetes does not let a
  Service change between having a cluster IP and being headless. The kube-prometheus-stack upgrade
  fails until the Service is deleted on the workload cluster; the next attempt creates it again:

  ```sh
  kubectl --namespace kube-system delete service kube-prometheus-stack-kube-state-metrics
  ```

- Changing `replicas` reassigns objects among the shards: each object belongs to the shard given
  by a hash of its UID and the number of shards. Some series can be missing while the shards pick
  up the new number. This is why the bundle does not scale the shards by itself.
- A StatefulSet replaces its pods one at a time, so during every rollout each shard is down for a
  moment and a scrape at that time misses its series.

[automated-sharding]: https://github.com/kubernetes/kube-state-metrics#automated-sharding
