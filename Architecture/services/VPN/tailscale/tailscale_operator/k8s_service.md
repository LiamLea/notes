# K8s Service

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [K8s Service](#k8s-service)
    - [Usage](#usage)
      - [1.Ingress: device](#1ingress-device)
      - [2.Ingress: Tailscale Service (HA)](#2ingress-tailscale-service-ha)
      - [3.Egress](#3egress)
      - [4.Annotations](#4annotations)

<!-- /code_chunk_output -->


### Usage

Docs: [cluster ingress](https://tailscale.com/kb/1439/kubernetes-operator-cluster-ingress), [cluster egress](https://tailscale.com/kb/1438/kubernetes-operator-cluster-egress)

#### 1.Ingress: device

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
  annotations:
    tailscale.com/expose: "true"          # or spec.type: LoadBalancer + loadBalancerClass: tailscale
    tailscale.com/hostname: web           # device name -> web.<tailnet>.ts.net
    tailscale.com/tags: tag:k8s-app       # tags of the proxy device (the operator must own them)
    tailscale.com/proxy-class: infra-proxy  # ProxyClass applied to the proxy pod
spec:
  selector:
    app: web
  ports:
    - port: 80
```

* The operator runs **one proxy pod per Service** (in the `tailscale` namespace); the pod is one tailnet device.
* Not HA: if the pod restarts, the device is briefly unreachable.
* `expose` works on any Service type; `loadBalancerClass` only on `type: LoadBalancer`, and shows the tailnet address in the Service's status.

To an external target (e.g. RDS), use `type: ExternalName`: the proxy forwards tailnet traffic to the DNS name.

```yaml
spec:
  type: ExternalName
  externalName: mydb.cluster-xxxx.ap-northeast-1.rds.amazonaws.com
  ports:
    - port: 5432
```

* The proxy resolves the name again only every 10 min: after an RDS failover it may hit the old writer for up to 10 min.

#### 2.Ingress: Tailscale Service (HA)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web
  annotations:
    tailscale.com/proxy-group: ingress-pg   # a ProxyGroup with spec.type: ingress
spec:
  type: LoadBalancer
  loadBalancerClass: tailscale
  selector:
    app: web
  ports:
    - port: 80
```

* The ProxyGroup's pods host one Tailscale Service `svc:<name>` -> `<name>.<tailnet>.ts.net`; the VIP stays the same if a pod goes away.
* No extra pod per Service: one ProxyGroup serves many Services.
* The ProxyGroup's tag must be allowed to host the service (`autoApprovers.services`), otherwise its hosts stay **pending**.

#### 3.Egress

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db-on-tailnet
  annotations:
    tailscale.com/tailnet-fqdn: db.<tailnet>.ts.net   # full MagicDNS name of a device or Tailscale Service
    tailscale.com/proxy-group: egress-pg              # optional: a ProxyGroup with spec.type: egress, for HA
spec:
  type: ExternalName
  externalName: placeholder                           # the operator rewrites this
```

* Pods connect to `db-on-tailnet.<namespace>.svc.cluster.local`.
* The proxy is a device that sends traffic out; no Tailscale Service is created.

#### 4.Annotations

| Annotation | Used in | Meaning |
|---|---|---|
| `tailscale.com/expose: "true"` | ingress | expose this Service on the tailnet |
| `tailscale.com/hostname` | ingress | device name (`<hostname>.<tailnet>.ts.net`) |
| `tailscale.com/tags` | ingress, egress | tags of the proxy device |
| `tailscale.com/proxy-class` | ingress, egress | [ProxyClass](./00_ProxyClass.md) applied to the proxy pod |
| `tailscale.com/proxy-group` | ingress, egress | use a [ProxyGroup](./ProxyGroup.md) instead of a pod per Service |
| `tailscale.com/tailnet-fqdn` | egress | the tailnet target to reach |

ACL setup: see [tailscale_operator.md](./tailscale_operator.md#4acl).
