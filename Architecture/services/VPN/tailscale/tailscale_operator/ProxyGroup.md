# ProxyGroup

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [ProxyGroup](#proxygroup)
    - [Usage](#usage)
      - [1.ProxyGroup Type](#1proxygroup-type)
      - [2.kube-apiserver](#2kube-apiserver)
        - [Tags and ACL](#tags-and-acl)

<!-- /code_chunk_output -->


### Usage

All fields: [ProxyGroupSpec API reference](https://github.com/tailscale/tailscale/blob/main/k8s-operator/api.md#proxygroupspec)

```yaml
apiVersion: tailscale.com/v1alpha1
kind: ProxyGroup
metadata:
  name: ts-proxies
spec:
  type: ingress                   # egress | ingress | kube-apiserver (immutable)
  replicas: 3                     # number of proxy pods (StatefulSet replicas), default 2
  hostnamePrefix: k8s-ingress     # devices are named <prefix>-0, <prefix>-1, ...
  tags:                           # tags of the proxy devices, default tag:k8s
    - tag:k8s
  proxyClass: infra-proxy         # ProxyClass applied to the proxy pods
```

* Each replica is a **separate tailnet device** with its own state Secret (`<name>-<n>`) and auth key.
* One ProxyGroup is shared by many Services / Ingresses: no extra pod per exposed resource.
* Check status: `kubectl get proxygroup` (`READY` shows when all replicas are up).

#### 1.ProxyGroup Type

`spec.type` sets what the proxies do. It can't be changed after creation.

| Type | Traffic direction | Used by | Clients reach it at |
|---|---|---|---|
| `egress` | Cluster → tailnet | Service with `tailscale.com/proxy-group` + `tailscale.com/tailnet-fqdn` | `<svc>.<ns>.svc.cluster.local` (from pods) |
| `ingress` | Tailnet → cluster | Ingress / LoadBalancer Service with `tailscale.com/proxy-group` | Tailscale Service `svc:<name>` → `<name>.<tailnet>.ts.net` |
| `kube-apiserver` | Tailnet → cluster API server | Nothing: the ProxyGroup itself is the proxy | Tailscale Service `svc:<hostname>` → `<hostname>.<tailnet>.ts.net` |

* **egress:** pods call something on the tailnet (a DB on a VM, a service in another cluster).
* **ingress:** tailnet users/devices call an app in the cluster. HA via one VIP across replicas, also across clusters.
* **kube-apiserver:** tailnet users run `kubectl`. In `auth` mode, RBAC comes from ACL grants.

#### 2.kube-apiserver

Runs the Kubernetes API server proxy as an HA ProxyGroup, so `kubectl` reaches the cluster over the tailnet.

```yaml
apiVersion: tailscale.com/v1alpha1
kind: ProxyGroup
metadata:
  name: k8s-api
spec:
  type: kube-apiserver
  replicas: 2
  tags:                                           # tags of the proxy devices, default [tag:k8s]
    - tag:k8s-api                                 # cannot be changed after the devices are created
  kubeAPIServer:
    mode: auth                                    # auth (default): impersonate the tailnet identity | noauth: pass through
    hostname: k-cluster                           # Tailscale Service name -> k-cluster.tailxyz.ts.net (default: ProxyGroup name, unique in tailnet)
```

* Generate a kubeconfig: `tailscale configure kubeconfig k-cluster`.

##### Tags and ACL

The tag is set in `spec.tags`: it tags the **proxy devices**, and every ACL rule below targets that tag.

```json
{
  "tagOwners": {
    "tag:k8s-operator": [],
    "tag:k8s-api": ["tag:k8s-operator"]               // the operator must own the ProxyGroup's tags
  },
  "autoApprovers": {
    "services": {
      "svc:k-cluster": ["tag:k8s-api"]                // let the proxies advertise the Tailscale Service
    }
  },
  "grants": [
    {                                                 // network access to the proxy
      "src": ["group:sre"],
      "dst": ["tag:k8s-api"],
      "ip":  ["tcp:443"]
    },
    {                                                 // auth mode: which k8s groups the caller is impersonated as
      "src": ["group:sre"],
      "dst": ["tag:k8s-api"],                         // must be the ProxyGroup's tag (tag:k8s-operator only for in-process mode)
      "app": {
        "tailscale.com/cap/kubernetes": [
          { "impersonate": { "groups": ["sre-readers"] } }
        ]
      }
    }
  ]
}
```

Then bind the impersonated group to a role in the cluster:

```sh
kubectl create clusterrolebinding sre-readers --group=sre-readers --clusterrole=view
```

* Users are impersonated as their login (`alice@example.com`) plus the groups from the grants.
* Tagged devices with no matching grant are impersonated as groups named after their tags (e.g. `--group="tag:ci"`).
* The Helm chart needs `apiServerProxyConfig.allowImpersonation="true"` for the operator's impersonation RBAC.
