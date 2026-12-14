# Tailscale

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Tailscale](#tailscale)
    - [Concepts](#concepts)
      - [1.Basic](#1basic)
        - [(1) device](#1-device)
        - [(2) service](#2-service)
        - [(3) subnet router](#3-subnet-router)
        - [(4) exit node](#4-exit-node)
        - [(5) app connector](#5-app-connector)
        - [(6) funnel](#6-funnel)
      - [2.Identity](#2identity)
      - [3.Infrastructure](#3infrastructure)

<!-- /code_chunk_output -->


### Concepts

#### 1.Basic

##### (1) device

A machine running the Tailscale client that has joined the tailnet.

* **Address**: a stable IP from `100.64.0.0/10` and a MagicDNS name `<machine>.<tailnet>.ts.net`
* **Owner**: what ACLs match on
  * **user**: logged in by a person
  * **tag** (e.g. `tag:k8s`): for servers; no key expiry, survives the user leaving
* **Connectivity**: direct WireGuard between peers; falls back to a **DERP** relay

##### (2) service

A Tailscale Service (`svc:<name>`) is a named address **with its own VIP and DNS name** that isn't tied to one device.

* **Hosts**: one or more **tagged** devices advertise it; if one goes away, clients move to another and the VIP stays the same
* **Approval**: by an admin, or via `autoApprovers` in the policy file
* **Access**: grants with the service as `dst`

```json
"autoApprovers": { "services": { "svc:web": ["tag:web"] } },
"grants": [ { "src": ["group:dev"], "dst": ["svc:web"], "ip": ["tcp:443"] } ]
```

```shell
tailscale serve --service=svc:web --https=443 127.0.0.1:8080
```

* `autoApprovers` example: any device tagged `tag:web` that advertises `svc:web` is approved as a host of that service automatically
  * without it:
    1. a device runs `tailscale serve --service=svc:web ...`
    2. the device is listed as a host, but it's **pending**
    3. an admin has to approve it in the admin console before it gets any traffic

##### (3) subnet router

A device that advertises routes to a private network, so tailnet clients can reach machines there that don't run Tailscale.

* **Approval**: by an admin, or via `autoApprovers.routes`
* **Access**: grants with the CIDR as `dst`

```shell
tailscale up --advertise-routes=10.0.0.0/16
```

##### (4) exit node

A device that sends all of a client's internet traffic out through itself.

* **Approval**: by an admin, or via `autoApprovers.exitNode`
* **Access**: grants with `autogroup:internet` as `dst`

```shell
tailscale up --advertise-exit-node          # on the exit node
tailscale set --exit-node=<device>          # on the client
```

##### (5) app connector

A device that routes traffic for specific domains (e.g. a SaaS app), so the app sees a fixed source IP.

* configured in the policy file under `nodeAttrs` with the `tailscale.com/app-connectors` attribute

```shell
tailscale up --advertise-connector
```

##### (6) funnel

Opens a device's or service's endpoint to the public internet, outside the tailnet.

* needs the `funnel` attribute in `nodeAttrs`

```shell
tailscale funnel 8080
```

#### 2.Identity

What the policy file matches on:

* **user**: a person, e.g. `alice@example.com`
* **group**: a named set of users, e.g. `group:dev`
* **tag**: an identity for a device that a person doesn't own, e.g. `tag:k8s`
* **autogroup**: a built-in set, e.g. `autogroup:admin`, `autogroup:internet`

#### 3.Infrastructure

* **tailnet**: your private network
* **coordination server**: the control plane; shares keys and the policy
* **DERP**: relays used when a direct connection fails
* **MagicDNS**: gives each device and service a name under `<tailnet>.ts.net`
