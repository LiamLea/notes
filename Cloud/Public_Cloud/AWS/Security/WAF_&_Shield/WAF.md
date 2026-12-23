# WAF

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [WAF](#waf)
    - [Overview](#overview)
      - [1.Where it attaches](#1where-it-attaches)
      - [2.Rules](#2rules)
        - [(1) Structure](#1-structure)
        - [(2) Types](#2-types)
        - [(3) Evaluation](#3-evaluation)
      - [3.Managed rule groups](#3managed-rule-groups)
      - [4.Labels](#4labels)
        - [(1) Adding labels](#1-adding-labels)
        - [(2) Matching labels](#2-matching-labels)

<!-- /code_chunk_output -->


### Overview

AWS WAF is a **Layer 7 (HTTP) firewall**: it inspects each web request and decides to allow, block or challenge it.

#### 1.Where it attaches

A **Web ACL** is attached to a resource:

| Scope | Resources | Create in |
|---|---|---|
| `CLOUDFRONT` | CloudFront | **us-east-1** |
| `REGIONAL` | ALB, API Gateway (REST), AppSync, Cognito user pool, App Runner, Verified Access | Same region as the resource |

#### 2.Rules

##### (1) Structure

```
Web ACL
├─ DefaultAction      Allow / Block when no rule stops the request
├─ Token settings     TokenDomains, immunity time (ChallengeConfig / CaptchaConfig)
└─ Rules, by priority
   ├─ rule: Statement + Action
   └─ rule: rule group + OverrideAction
            └─ the group's rules, each with its own Action
```

| Field | What it is |
|---|---|
| `Name` | Unique name in the Web ACL |
| `Priority` | Evaluation order: **lower number runs first** |
| `Statement` | Match condition; combine with `And` / `Or` / `Not` |
| `Action` | On match: Allow / Block / Count / CAPTCHA / Challenge |
| `OverrideAction` | For a rule group instead of `Action`: `None` keeps the group's actions, `Count` makes the whole group count-only |
| `RuleLabels` | Labels to add on match (optional) |
| `VisibilityConfig` | CloudWatch metric, sampled requests |

##### (2) Types

| Type | Matches on |
|---|---|
| Custom rule | IP set, geo, header, URI, query string, body, regex, size, label |
| Rate-based rule | A key (IP, header, ...) over N requests per window |
| Managed rule group | Rules maintained by AWS or Marketplace vendors, see [Managed rule groups](#3managed-rule-groups) |

##### (3) Evaluation

```
request → for each rule, in priority order:
            1. Match?  no → next rule
            2. Label   add the rule's labels
            3. Action  terminating → stop | non-terminating → next rule
        → no rule stopped it → DefaultAction
```

| Action | Effect | Stops evaluation? |
|---|---|---|
| Allow | Forward to origin | ✅ |
| Block | Return 403 (or custom response) | ✅ |
| Count | Log + label only | ❌ (use it to test a rule) |
| CAPTCHA | Puzzle for the user (HTTP 405) | ✅ no valid token / ❌ valid token |
| Challenge | Silent browser check (HTTP 202) | ✅ no valid token / ❌ valid token |

#### 3.Managed rule groups

All groups follow the same flow: **detect → label → action** (Block by default; set a rule to Count to keep only the label).

| Rule group | How it matches | Use when |
|---|---|---|
| `AWSManagedRulesAmazonIpReputationList` | Source IP in Amazon threat-intel lists (malicious, recon, DDoS) → label `amazon-ip-list:<list>` → Block | Almost always: cheap, few false positives |
| `AWSManagedRulesKnownBadInputsRuleSet` | Signatures of known exploits in headers / URI / body (Log4j `${jndi:`, Java deserialization, `Host: localhost`) → label `known-bad-inputs:<rule>` → Block | Almost always, especially Java apps |
| `AWSManagedRulesSQLiRuleSet` | SQL injection patterns in query string, body, cookies, URI → label `sql-database:<rule>` → Block | App builds SQL from user input; little value if it uses an ORM / parameterized queries |
| `AWSManagedRulesCommonRuleSet` | Generic signatures: XSS, path traversal (LFI), remote file include (RFI), EC2 metadata SSRF, size limits (body > 8 KB), missing User-Agent → label `core-rule-set:<rule>` → Block | Optional. Modern frameworks auto-escape output, so XSS is rare, and its size / User-Agent rules cause many false positives (uploads, API clients). Use it for legacy apps or with the noisy rules set to Count |
| `LinuxRuleSet`, `PHPRuleSet`, `WordPressRuleSet`, `WindowsRuleSet`, ... | Exploit signatures for that OS / language / CMS in path, query, headers, body (e.g. `/proc/version`, `$_GET`, `xmlrpc.php`) → label → Block (newer CVE rules: Count) | Only if your stack matches |
| `AWSManagedRulesAnonymousIpList` | Source IP in VPN / Tor / proxy / hosting-provider lists → label `anonymous-ip-list:<rule>` → Block | No legit users or callers from VPNs or cloud IPs (it can block webhooks, B2B); start in Count |
| `AWSManagedRulesBotControlRuleSet` | 1. **Detect**: User-Agent, IP, reverse DNS (targeted level adds WAF token, browser fingerprint, behaviour) <br> 2. **Label**: `bot:category:*`, `bot:name:*`, `bot:verified`, `signal:*` <br> 3. **Action**: Common: Block unverified bots in every category and requests with bad signals; verified bots (Googlebot) pass, except `CategoryAI`; targeted level Challenges / CAPTCHAs suspicious clients. See [Bot Control](WAF_bot_control.md#bot-control) | Scraping / bot traffic is a real problem; scope down to key paths |
| `AWSManagedRulesATPRuleSet` | 1. **Detect**: reads username / password from requests to your login path; checks them against a stolen-credential database; counts failed logins per IP / session <br> 2. **Label**: `atp:signal:credential_compromised`, `atp:aggregate:volumetric:*` <br> 3. **Action**: Block | Public login page facing credential stuffing; scope down to the login path |
| `AWSManagedRulesACFPRuleSet` | 1. **Detect**: requests to your sign-up path; checks WAF token, stolen credentials, risky email / phone / address, sign-up volume <br> 2. **Label**: `acfp:signal:*`, `acfp:aggregate:*` <br> 3. **Action**: Block / CAPTCHA / Challenge | Sign-up abuse (fake accounts, promo farming); scope down to the sign-up path |

#### 4.Labels

A tag on a request that **later rules** can match. Shown in WAF logs (`labels` field), not forwarded to the origin, never removed.

| Source | Example |
|---|---|
| Your rule's `RuleLabels` (when the request matches that rule) | `awswaf:<account_id>:webacl:<web_acl_name>:geo:jp` |
| A managed group's rule (when the request matches that rule) | `awswaf:managed:aws:bot-control:CategoryHttpLibrary` |
| A managed group or WAF (**without a rule** [details](WAF_bot_control.md#3labels-without-rule)) | `awswaf:managed:aws:bot-control:bot:verified`<br>`awswaf:managed:token:absent` |

##### (1) Adding labels

* `RuleLabels` is the **only way** to add your own labels
* A request that matches the rule gets the label, whatever the action; a request that doesn't match gets nothing
* Later rules see the label only if evaluation continues: **Count**, or CAPTCHA / Challenge with a valid token. So pair it with **Count**

```json
"Statement": { "GeoMatchStatement": { "CountryCodes": ["JP"] } },
"Action": { "Count": {} },
"RuleLabels": [{ "Name": "geo:jp" }]
```

##### (2) Matching labels

In a **later** rule (higher priority number):

```json
"Statement": { "LabelMatchStatement": { "Scope": "LABEL", "Key": "geo:jp" } }
```

* `LABEL`: one label; `NAMESPACE`: every label under a prefix, e.g. `awswaf:managed:aws:bot-control:bot:category:`
