# Shield

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Shield](#shield)
    - [Overview](#overview)
      - [1.Shield Standard (what we have now)](#1shield-standard-what-we-have-now)
      - [2.Shield Advanced (and when to use it)](#2shield-advanced-and-when-to-use-it)
      - [3.Best practice in prod](#3best-practice-in-prod)

<!-- /code_chunk_output -->


### Overview

**AWS Shield** protects AWS resources against **DDoS** attacks. Two tiers: **Standard** (free, always on) and **Advanced** (paid).

#### 1.Shield Standard (what we have now)

| | |
|---|---|
| Cost | Free |
| Enable | Automatic for every AWS customer and resource; nothing to configure |
| Protects | **L3/L4** floods: SYN floods, UDP reflection |
| Best on | CloudFront, Route 53 (absorbed at the edge) |
| Doesn't protect | **L7** (HTTP request floods) → use **WAF** |
| Visibility | No per-resource attack alerts or reports (Advanced only) |

#### 2.Shield Advanced (and when to use it)

| | |
|---|---|
| Cost | **$3,000/month** per payer account (covers the whole Organization), 1-year commitment<br>+ data transfer out fees |
| Enable | Subscribe, then **add each resource** |
| Resources | CloudFront<br>Route 53 hosted zones<br>Global Accelerator<br>ALB / CLB<br>EC2 / NLB (via Elastic IP) |
| Requires | Business / Enterprise Support plan |

What it adds on top of Standard:

| Feature | What it does |
|---|---|
| L7 automatic mitigation | Adds WAF rules to block HTTP floods (since 2026-03-26 the default is the WAF rule group `AWSManagedRulesAntiDDoSRuleSet`) |
| Shield Response Team (SRT) | AWS DDoS experts help 24/7 during an attack |
| Proactive engagement | SRT contacts you when a protected resource is attacked |
| Detection & reports | Attack alerts, metrics, health-based detection (Route 53 health checks) |
| Cost protection | Credits for scaling charges caused by a DDoS |
| WAF fees included | Web ACL, rules, requests on protected resources (not Bot Control, CAPTCHA, Marketplace rules) |

**Need it when**:

* DDoS downtime costs much more than $3,000/month (e.g. large e-commerce, payments)
* You need **expert help during an attack** (no in-house DDoS skills)
* A DDoS could cause a **large scaling bill** (cost protection)
* Compliance / contracts require DDoS protection with reporting

Otherwise, Standard + WAF is enough.

#### 3.Best practice in prod

1. **Expose only edge services**: put apps behind **CloudFront** (or Global Accelerator), DNS on **Route 53**, so Standard absorbs L3/L4 at the edge
2. **Lock the origin**: allow only CloudFront to reach the ALB / S3 (CloudFront prefix list, origin access control); no public EC2
3. **WAF on CloudFront / ALB**:
   * rate-based rule (per IP)
   * `AWSManagedRulesAntiDDoSRuleSet` for HTTP floods
   * start new rules in **Count**, then switch to Block
4. **Absorb what gets through WAF**:
   * Cache as much as possible in CloudFront, so fewer requests reach the origin
   * ALB scales itself; scale the targets behind it (EC2 Auto Scaling group, ECS service auto scaling, or EKS HPA + Karpenter)
5. **Monitor**: CloudWatch alarms on WAF blocked / allowed requests and origin 5xx
6. **Add Shield Advanced** only if the criteria in section 2 apply
