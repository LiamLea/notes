# ProxyClass

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [ProxyClass](#proxyclass)
    - [Usage](#usage)
      - [1.`tailscale up` equivalents](#1tailscale-up-equivalents)

<!-- /code_chunk_output -->


### Usage

```yaml
apiVersion: tailscale.com/v1alpha1
kind: ProxyClass
metadata:
  name: infra-proxy
spec:
  statefulSet:
    pod:
      labels:                     # extra labels on the proxy pod
        team: sre
      nodeSelector:               # which nodes the pod runs on
        node-role: infra
      tolerations:                # allow scheduling on tainted nodes
        - key: dedicated
          value: infra
          effect: NoSchedule
      tailscaleContainer:         # the tailscale container in the pod
        resources:
          requests:
            cpu: 50m
            memory: 64Mi
          limits:
            memory: 256Mi
        env:
          - name: TS_DEBUG_FIREWALL_MODE
            value: nftables
  metrics:
    enable: true                  # expose Prometheus metrics
```

#### 1.`tailscale up` equivalents

| `tailscale up` flag | Operator equivalent |
|---|---|
| `--accept-routes` | ProxyClass `spec.tailscale.acceptRoutes: true` |
| `--hostname` | Service annotation `tailscale.com/hostname`, Connector `spec.hostname`, ProxyGroup `spec.hostnamePrefix` |
| `--advertise-tags` | Service annotation `tailscale.com/tags`, Connector / ProxyGroup `spec.tags`, Helm `proxyConfig.defaultTags` |
| `--advertise-routes` | Connector `spec.subnetRouter.advertiseRoutes` |
| `--advertise-exit-node` | Connector `spec.exitNode: true` |
| `--auth-key` | Not needed: the operator creates auth keys with its OAuth client |