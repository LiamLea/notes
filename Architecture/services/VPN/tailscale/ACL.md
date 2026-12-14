# ACL

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [ACL](#acl)
    - [Overview](#overview)
      - [1.Rule model](#1rule-model)
      - [2.Identity](#2identity)
    - [Usage](#usage)
      - [1.Define identities: groups, hosts, tagOwners](#1define-identities-groups-hosts-tagowners)
      - [2.Grant access: grants, acls, ssh](#2grant-access-grants-acls-ssh)
      - [3.Manage devices: autoApprovers, nodeAttrs](#3manage-devices-autoapprovers-nodeattrs)
      - [4.Verify: tests](#4verify-tests)

<!-- /code_chunk_output -->


### Overview

The tailnet policy file (`policy.hujson`, JSON with comments) decides who can reach what.

* **Default deny**, allow rules only; access is the union of all matching rules
* `src` → `dst` only: `dst` can't start a connection back

#### 1.Rule model

Every rule says: **subject** may do **action** on **object**.

| Part | Field | Meaning | Values |
|---|---|---|---|
| Subject | `src` | who connects | user, `group:`, `tag:`, `autogroup:member`, IP / CIDR, `*` |
| Object | `dst` | what is reached | `tag:`, `svc:`, host alias, IP / CIDR, `autogroup:self` (own devices), `autogroup:internet` (exit node), `*` |
| Action | `ip` (grants), `<target>:<ports>` (acls) | which ports / protocols | `tcp:443`, `udp:53`, `*` |
| Permission | `app` (grants), `users` (ssh) | what the subject may do inside the app / host | k8s RBAC groups, local login users |
| Effect | `action` (acls, ssh) | allow or allow after re-auth | `accept`, `check` (ssh only) |

```json
{ "src": ["group:sre"], "dst": ["tag:k8s"], "ip": ["tcp:443"] }
//  subject              object               action
```

#### 2.Identity

* **user**: a person, e.g. `alice@example.com`
* **group**: users listed in `groups`, e.g. `group:sre`
* **tag**: a device identity for servers, defined in `tagOwners`; a tagged device belongs to the tag, not a user
* **autogroup**: built-in sets, e.g. `autogroup:member`, `autogroup:admin`, `autogroup:self`, `autogroup:internet`

### Usage

#### 1.Define identities: groups, hosts, tagOwners

Name the subjects and objects that rules refer to.

```json
"groups":    { "group:sre": ["alice@example.com", "bob@example.com"] },
"hosts":     { "vpc-prod": "10.0.0.0/16" },
"tagOwners": {
  "tag:k8s-operator": ["group:sre"],          // group:sre may apply this tag
  "tag:k8s":          ["tag:k8s-operator"]    // the operator tags the proxies it creates
}
```

* A tag must be in `tagOwners` before it's used anywhere else
* A tag is applied with `tailscale up --advertise-tags=tag:k8s` or an auth key

#### 2.Grant access: grants, acls, ssh

```json
"grants": [
  { "src": ["group:dev"], "dst": ["svc:web"],  "ip": ["tcp:443"] },
  { "src": ["group:sre"], "dst": ["tag:k8s-api"],
    "app": { "tailscale.com/cap/kubernetes": [{ "impersonate": { "groups": ["system:masters"] } }] } }
],
"acls": [   // legacy form of grants; dst is <target>:<ports>
  { "action": "accept", "src": ["group:sre"], "dst": ["vpc-prod:*"] }
],
"ssh": [    // Tailscale SSH, and as which local user
  { "action": "check", "src": ["group:sre"], "dst": ["tag:prod"], "users": ["root"] }
]
```

* `app`: capabilities passed to the app at `dst` (e.g. k8s RBAC)
* ssh `accept`: allow; `check`: re-authenticate in a browser first

#### 3.Manage devices: autoApprovers, nodeAttrs

```json
"autoApprovers": {   // approve what a device advertises, without an admin
  "routes":   { "10.0.0.0/16": ["tag:subnet-router"] },
  "exitNode": ["tag:exit-node"],
  "services": { "svc:web": ["tag:k8s"] }
},
"nodeAttrs": [       // extra attributes on devices
  { "target": ["tag:public-web"], "attr": ["funnel"] }
]
```

#### 4.Verify: tests

Checked before the policy is saved; a failing test blocks the change.

```json
"tests": [
  { "src": "alice@example.com", "accept": ["tag:k8s:443"], "deny": ["tag:prod:22"] }
]
```
