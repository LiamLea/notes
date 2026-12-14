# Tailscale Operator

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Tailscale Operator](#tailscale-operator)
    - [Overview](#overview)
      - [1.ProxyClass](#1proxyclass)
      - [2.ProxyGroup](#2proxygroup)
      - [3.k8s Service](#3k8s-service)

<!-- /code_chunk_output -->


### Overview

#### 1.ProxyClass

A ProxyClass is a Tailscale Operator custom resource (tailscale.com/v1alpha1). It's a named set of settings for the proxy pods the operator creates.

#### 2.ProxyGroup

a Tailscale Operator custom resource (tailscale.com/v1alpha1) that runs a set of N Tailscale proxy pods (a StatefulSet). 

A Tailscale Service (svc:<name>) is a named address **with its own VIP and DNS name** on the tailnet that isn't tied to one device.
* If a host disappears, clients are told to use another host, and the VIP stays the same.

#### 3.k8s Service

How the operator connects a k8s Service to the tailnet.

> Not the same as a Tailscale Service (`svc:<name>`): only an ingress ProxyGroup creates one. Every other proxy is a device.

Two questions: what appears on the tailnet (**device** or **Tailscale Service**), and which way traffic goes (**ingress** or **egress**):

| | device (per-Service proxy) | Tailscale Service (ProxyGroup) |
|-|-|-|
| **ingress** (tailnet → cluster) | `tailscale.com/expose: "true"` or `loadBalancerClass: tailscale`; not HA | + `tailscale.com/proxy-group: <pg>`; VIP survives a pod going away |
| **egress** (cluster → tailnet) | `tailscale.com/tailnet-fqdn: <fqdn>`; the proxy is a device that sends out (add `tailscale.com/proxy-group: <egress-pg>` for HA) | — (no egress Tailscale Service) |

* Ingress to an external target: `type: ExternalName` + `tailscale.com/expose: "true"`. The proxy forwards tailnet traffic to the external DNS name (e.g. RDS)
  * the proxy resolves the name again only every 10 min, so after an RDS failover it may hit the old writer for up to 10 min
