# Tailscale Operator

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Tailscale Operator](#tailscale-operator)
    - [Overview](#overview)
      - [1.ProxyClass](#1proxyclass)
      - [2.ProxyGroup](#2proxygroup)
      - [3.k8s Service](#3k8s-service)
      - [4.device vs ProxyGroup](#4device-vs-proxygroup)

<!-- /code_chunk_output -->


### Overview

#### 1.ProxyClass

A ProxyClass is a Tailscale Operator custom resource (tailscale.com/v1alpha1). It's a named set of settings for the proxy pods the operator creates.

#### 2.ProxyGroup

a Tailscale Operator custom resource (tailscale.com/v1alpha1) that runs a set of N Tailscale proxy pods (a StatefulSet). 

A Tailscale Service (svc:<name>) is a named address **with its own VIP and DNS name** on the tailnet that isn't tied to one device.
* If a host disappears, clients are told to use another host, and the VIP stays the same.

#### 3.k8s Service

Annotations on a k8s Service connect it to the tailnet.

Direction:
* **ingress** (tailnet → cluster): `tailscale.com/expose: "true"` or `loadBalancerClass: tailscale`
* **egress** (cluster → tailnet): `tailscale.com/tailnet-fqdn: <fqdn>`

Proxy type (both work for ingress and egress):
* **device** (default): one proxy pod per Service
* **ProxyGroup**: proxy pods shared by many Services, add `tailscale.com/proxy-group: <pg>`

Ingress to an external DNS name (e.g. RDS): `type: ExternalName` + `expose`, device only. DNS is refreshed every 10 min, so an RDS failover can take that long to follow.

#### 4.device vs ProxyGroup

Essential difference: the tailnet address belongs to the **pod** (device) or to the **Service** (ProxyGroup, a VIP that any pod in the group can serve).

```
device:             address = pod ──→ target

ProxyGroup:         VIP A ─┐            ┌─→ target A
                           ├─ any pod ──┤
                    VIP B ─┘            └─→ target B
```

| | device | ProxyGroup |
|-|-|-|
| Proxy pods | one per Service | shared by many Services |
| HA | no | yes, with `replicas` >= 2 |
| Ingress target | ClusterIP or `ExternalName` (e.g. RDS) | ClusterIP only |
| `kubectl` access | through the operator pod | `type: kube-apiserver` |

Use ProxyGroup by default; device for `ExternalName` ingress, or when HA doesn't matter.
