# Bot Control & WAF Token

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Bot Control & WAF Token](#bot-control--waf-token)
    - [Bot Control (AWSManagedRulesBotControlRuleSet)](#bot-control-awsmanagedrulesbotcontrolruleset)
      - [1.Inspection levels](#1inspection-levels)
        - [(1) Actions in Targeted Level](#1-actions-in-targeted-level)
      - [2.Labels (without rule)](#2labels-without-rule)
      - [3.Rules](#3rules)
        - [(1) Common Level](#1-common-level)
        - [(2) Targeted Level (adds on top of Common)](#2-targeted-level-adds-on-top-of-common)
    - [WAF token](#waf-token)
      - [1.How it is issued](#1how-it-is-issued)
      - [2.Validity](#2validity)
      - [3.Who uses it](#3who-uses-it)
      - [4.Limitation & Application Integration SDK](#4limitation--application-integration-sdk)

<!-- /code_chunk_output -->

### Bot Control (AWSManagedRulesBotControlRuleSet)

#### 1.Inspection levels

Set with `InspectionLevel` (default `COMMON`). **Targeted = Common + `TGT_*`**: it "includes the common-level protections" ([doc](https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-bot.html)).

| | **Common** | **Targeted** (adds on top of Common) |
|---|---|---|
| Detects | Bots that **identify themselves** (curl, scrapers, search engines) | Bots that **pretend to be browsers** |
| How | Each request on its own: bot identity, source IP | Tracks a client across requests: WAF token, browser fingerprint, request volume, ML |
| Rules | `Category*`, `Signal*` | `TGT_*` |
| Labels | `bot:*`, `signal:*` | `targeted:*`, token labels |
| Default actions | **Block** (unverified bots only, except `CategoryAI`) | Mixed: Count / Challenge / CAPTCHA / Block |

##### (1) Actions in Targeted Level

| Action | What happens on match |
|---|---|
| **Count** | Adds the label, request goes on to the next rule |
| **Challenge** | Valid token → goes on like Count<br>No / expired token → **202**, browser runs a silent JS check, gets a token, retries |
| **CAPTCHA** | Valid token → goes on like Count<br>No / expired token → **405**, user solves a puzzle, gets a token, retries |
| **Block** | **403**, evaluation stops |

* Challenge

  ```http
  HTTP/1.1 202 Request Accepted
  x-amzn-waf-action: challenge
  access-control-allow-origin: *
  access-control-allow-methods: OPTIONS,GET,POST
  access-control-max-age: 86400
  access-control-expose-headers: x-amzn-waf-action

  <html> … challenge JS: solves silently, sets aws-waf-token cookie, reloads … </html>
  ```

* CAPTCHA

  ```http
  HTTP/1.1 405 Method Not Allowed
  x-amzn-waf-action: captcha
  access-control-allow-origin: *
  access-control-allow-methods: OPTIONS,GET,POST
  access-control-max-age: 86400
  access-control-expose-headers: x-amzn-waf-action

  <html> … CAPTCHA puzzle: user solves it, sets aws-waf-token cookie, reloads … </html>
  ```

* The HTML page is only sent when the request accepts `text/html` (browser page loads). API calls (`fetch` / XHR) get no page to run, so the client must check the status and `x-amzn-waf-action` itself.
* `access-control-*`: CORS headers, so JS on another domain can read the response; `expose-headers` lets it read `x-amzn-waf-action`.

#### 2.Labels (without rule)

The group first labels the request with **facts**; its rules then **match on these labels**. They appear even when no rule matches. You can't add labels this way yourself; custom labels always come from a rule's `RuleLabels`.

| Label | Meaning | Level |
|---|---|---|
| `bot:name:<name>`<br>`bot:category:<category>`<br>`bot:organization:<org>` | Which bot it is, its kind, who runs it (verified **and** unverified bots) | Common |
| `bot:verified`<br>`bot:unverified`<br>`bot:user_triggered:verified` | Identity confirmed / only self-claimed (can be faked) / user-triggered (treated like unverified) | Common |
| `signal:non_browser_user_agent`<br>`signal:automated_browser`<br>`signal:known_bot_data_center`<br>`signal:cloud_service_provider:<provider>` | Sign of automation; not added to verified bots | Common |
| `targeted:signal:automated_browser`<br>`targeted:signal:browser_inconsistency`<br>`targeted:signal:browser_automation_extension` | Token's browser data shows automation / is inconsistent / an automation extension (e.g. Selenium IDE) is installed. Needs a token | Targeted |
| `targeted:aggregate:volumetric:ip:token_absent` | ≥ 5 requests without a valid token from one client IP in 5 min (counted per IP, unlike `token:absent`, which marks one request) | Targeted |
| `targeted:aggregate:volumetric:session:low`<br>`targeted:aggregate:volumetric:session:medium`<br>`targeted:aggregate:volumetric:session:high`<br>`targeted:aggregate:volumetric:session:maximum` | Abnormal request volume from one session (token) in 5 min vs AWS baselines; `maximum` = highest confidence. `low`/`medium`: label only, no rule acts on them. Needs a token | Targeted |
| `targeted:aggregate:volumetric:session:token_reuse:ip:<level>`<br>`targeted:aggregate:volumetric:session:token_reuse:country:<level>`<br>`targeted:aggregate:volumetric:session:token_reuse:asn:<level>` | One token used from many IPs (> 2 / 5 / 8) / countries (> 1 / 2 / 3) / ASNs (> 1 / 2 / 3) in 5 min, for low / medium / high | Targeted |
| `targeted:aggregate:coordinated_activity:<level>` | ML: confidence (low / medium / high) that the requests are part of a distributed, coordinated attack. Only with ML enabled | Targeted |
| `bot_signal`<br>`token_provenance`<br>`device_id` | Extra detail; `bot_signal` only with a targeted detection | Targeted |
| `awswaf:managed:token:accepted`<br>`awswaf:managed:token:rejected:*`<br>`awswaf:managed:token:absent` | State of the request's WAF token (added by WAF, own prefix) | Targeted |

#### 3.Rules

Each rule **matches on the labels from section 2**, then adds **its rule label** (`<RuleName>`) and applies its action. The rule label is added even when overridden to **Count**. Prefix: `awswaf:managed:aws:bot-control:`

##### (1) Common Level

19 rules, all **Block** by default:

| Rule | Matches on (likely) | Label added on match | Action on match |
|---|---|---|---|
| `CategoryAdvertising`<br>`CategoryArchiver`<br>`CategoryContentFetcher`<br>`CategoryEmailClient`<br>`CategoryHttpLibrary`<br>`CategoryLinkChecker`<br>`CategoryMiscellaneous`<br>`CategoryMonitoring`<br>`CategoryPagePreview`<br>`CategoryScrapingFramework`<br>`CategorySearchEngine`<br>`CategorySecurity`<br>`CategorySeo`<br>`CategorySocialMedia`<br>`CategoryWebhooks` | `bot:category:<category>`<br>AND NOT `bot:verified` | `Category<Name>`, e.g. `CategorySeo` | Block |
| `CategoryAI` | `bot:category:ai` (verified or not) | `CategoryAI` | Block |
| `SignalNonBrowserUserAgent` | `signal:non_browser_user_agent` | `SignalNonBrowserUserAgent` | Block |
| `SignalAutomatedBrowser` | `signal:automated_browser` | `SignalAutomatedBrowser` | Block |
| `SignalKnownBotDataCenter` | `signal:known_bot_data_center` | `SignalKnownBotDataCenter` | Block |

* None Match → next rule

##### (2) Targeted Level (adds on top of Common)

| Rule | Matches on (likely) | Label added on match | Action on match |
|---|---|---|---|
| `TGT_TokenAbsent` | NOT `awswaf:managed:token:accepted` | `TGT_TokenAbsent` | Count |
| `TGT_VolumetricIpTokenAbsent` | `targeted:aggregate:volumetric:ip:token_absent` | `TGT_VolumetricIpTokenAbsent` | Challenge |
| `TGT_VolumetricSession` | `targeted:aggregate:volumetric:session:high` | `TGT_VolumetricSession` | CAPTCHA |
| `TGT_VolumetricSessionMaximum` | `targeted:aggregate:volumetric:session:maximum` | `TGT_VolumetricSessionMaximum` | Block |
| `TGT_SignalAutomatedBrowser` | `targeted:signal:automated_browser` | `TGT_SignalAutomatedBrowser` | CAPTCHA |
| `TGT_SignalBrowserInconsistency` | `targeted:signal:browser_inconsistency` | `TGT_SignalBrowserInconsistency` | CAPTCHA |
| `TGT_SignalBrowserAutomationExtension` | `targeted:signal:browser_automation_extension` | `TGT_SignalBrowserAutomationExtension` | CAPTCHA |
| `TGT_ML_CoordinatedActivityLow`<br>`TGT_ML_CoordinatedActivityMedium`<br>`TGT_ML_CoordinatedActivityHigh` | `targeted:aggregate:coordinated_activity:<low\|medium\|high>` | `TGT_ML_CoordinatedActivity<Level>` | Low: Challenge<br>Medium: CAPTCHA<br>High: CAPTCHA |
| `TGT_TokenReuseIpLow`<br>`TGT_TokenReuseIpMedium`<br>`TGT_TokenReuseIpHigh` | `targeted:aggregate:volumetric:session:token_reuse:ip:<level>` | `TGT_TokenReuseIp<Level>` | Low: Count<br>Medium: CAPTCHA<br>High: Block |
| `TGT_TokenReuseCountryLow`<br>`TGT_TokenReuseCountryMedium`<br>`TGT_TokenReuseCountryHigh` | `targeted:aggregate:volumetric:session:token_reuse:country:<level>` | `TGT_TokenReuseCountry<Level>` | Low: Count<br>Medium: CAPTCHA<br>High: Block |
| `TGT_TokenReuseAsnLow`<br>`TGT_TokenReuseAsnMedium`<br>`TGT_TokenReuseAsnHigh` | `targeted:aggregate:volumetric:session:token_reuse:asn:<level>` | `TGT_TokenReuseAsn<Level>` | Low: Count<br>Medium: CAPTCHA<br>High: Block |

* None Match → next rule

***

### WAF token

A **WAF token** (cookie `aws-waf-token`) proves the client passed a **Challenge** or **CAPTCHA**, so it isn't asked again on every request.

#### 1.How it is issued

Either way, the client solves a challenge and gets `aws-waf-token`:

| Who solves it | When |
|---|---|
| **Interstitial page** (browser page load) | After WAF returns 202 / 405 with the page; the browser runs it, then retries |
| **Application Integration SDK** (JS in the page, iOS, Android) | Challenge: in the background, before calls are sent, so no 202 is needed<br>CAPTCHA: the JS CAPTCHA API shows the puzzle in your own page |

Request with a valid token → passes the Challenge / CAPTCHA rule → next rule.

#### 2.Validity

The client sends the encrypted token on each request (`aws-waf-token` cookie or `x-aws-waf-token` header). WAF decrypts it and checks:

| Item | Comes from | Check |
|---|---|---|
| Timestamps | Token: last solved Challenge<br>Token: last solved CAPTCHA | — |
| Immunity time | Web ACL (default **300s**), rule can override | now − timestamp < immunity time → pass, else asked again |
| Token domain | Token<br>Request `Host`<br>Web ACL token domain list | Token domain = `Host` or in the list → accepted |

e.g.

```http
GET /api/cart HTTP/1.1
Host: api.example.com                  ← request Host
Cookie: aws-waf-token=9f3c…:AQoA…      ← encrypted token
```

```
Token (decrypted by WAF, conceptual; real format not published)
  challenge timestamp: 10:00
  domain:              example.com

Web ACL: challenge immunity time 300s, token domains [example.com]
Now: 10:03 (WAF's clock when the request arrives)

1. Domain:    api.example.com is a subdomain of example.com (in the list) → accepted
2. Timestamp: 10:03 − 10:00 = 180s < 300s → passes the Challenge rule
   (at 10:06: 360s > 300s → 202, challenged again)
```

#### 3.Who uses it

* Challenge / CAPTCHA actions
* Bot Control (Targeted), ATP, ACFP
* Token labels you can match on:
  * `awswaf:managed:token:accepted`
  * `awswaf:managed:token:rejected:*`
  * `awswaf:managed:token:absent`

#### 4.Limitation & Application Integration SDK

* The challenge page only runs for requests that accept `text/html` (browser page loads). API calls (`fetch` / XHR, mobile apps) can't solve it and fail.
* Fix: the **Application Integration SDK** (JavaScript, iOS, Android) gets the token in the background; send it on API calls as the cookie or the `x-aws-waf-token` header.
