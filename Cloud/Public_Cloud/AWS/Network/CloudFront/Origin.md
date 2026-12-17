# Origin

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Origin](#origin)
    - [Overview](#overview)
      - [1.Origin types](#1origin-types)
    - [Restrict access to the origin](#restrict-access-to-the-origin)
      - [1.S3: OAC (Origin Access Control)](#1s3-oac-origin-access-control)
        - [(1) How it works](#1-how-it-works)
        - [(2) Configure](#2-configure)
        - [(3) origin_access_control_origin_type](#3-origin_access_control_origin_type)
        - [(4) signing_behavior](#4-signing_behavior)
      - [2.Private resources: VPC origin](#2private-resources-vpc-origin)
        - [(1) How it works](#1-how-it-works-1)
        - [(2) Configure](#2-configure-1)

<!-- /code_chunk_output -->


### Overview

#### 1.Origin types

|Backend|Origin domain|Origin type|Restrict access with|
|-|-|-|-|
|S3 bucket (private)|`<bucket>.s3.<region>.amazonaws.com` (REST endpoint)|S3|OAC + bucket policy|
|S3 static website|`<bucket>.s3-website-<region>.amazonaws.com`|Custom, **HTTP only**|secret `Referer` header (weak)|
|Public ALB / NLB|own DNS name, e.g. `origin.example.com`|Custom|CloudFront prefix list + secret header|
|Internal ALB / NLB / EC2|the private resource|VPC origin|stays private, no public exposure|
|API Gateway|`<id>.execute-api.<region>.amazonaws.com` (origin path = stage, e.g. `/prod`)|Custom|secret header / WAF|
|Lambda function URL|`<id>.lambda-url.<region>.on.aws`|Custom|OAC (`lambda`) + auth type `AWS_IAM`|
|Anything else (EKS ingress, on-prem…)|any public DNS name|Custom|secret header / IP allowlist / mTLS|

***

### Restrict access to the origin

Goal: the origin only accepts requests from CloudFront, so WAF, geo restriction, signed URLs and caching can't be bypassed.

S3 (OAC) and VPC origin solve this at **different layers**:

||S3 + OAC|VPC origin|
|-|-|-|
|Layer|Application (HTTP auth)|Network|
|Origin reachable from the internet?|Yes (public S3 endpoint)|No (private subnets)|
|How the origin trusts CloudFront|SigV4 signature + `AWS:SourceArn` in the bucket policy|traffic arrives from CloudFront's ENIs, allowed by the security group|
|Scope of trust|one specific distribution|any distribution in the account|
|Secret to manage|None|None|

#### 1.S3: OAC (Origin Access Control)

CloudFront signs every origin request with SigV4 under its own service identity; S3 only allows requests from this distribution's ARN. Block Public Access stays **on**.

##### (1) How it works

```
[ Client ]
    │ 1. HTTPS GET /image.png
    ▼
[ Amazon CloudFront (Distribution ABC) ]
    │ 2. Check Edge Cache
    │    ├── Cache Hit  ──► Return cached object directly to Client (Done)
    │    └── Cache Miss ──► Continue to Step 3
    │
    │ 3. Obtain Temporary Credentials
    │    └── Short-lived credentials bound to Distribution ABC's identity:
    │        ├── Access Key ID ('ASIA...')
    │        ├── Secret Access Key  (never sent on the wire)
    │        └── Session Token      (sealed blob issued by AWS; carries the
    │                                secret + session metadata + expiry)
    │
    │ 4. Compute SigV4 Signature
    │    ├── Builds canonical request over method, path, and headers —
    │    │   including x-amz-source-arn and x-amz-security-token
    │    ├── Derives K_signing = HMAC chain over Date → Region → Service
    │    └── signature = HMAC-SHA256(K_signing, string-to-sign)
    │
    │ 5. Send HTTPS Request  (HTTPS + SigV4 are mandatory here)
    │    └── GET /image.png
    │        Host: amzn-s3-demo-bucket.s3.us-east-1.amazonaws.com
    │        x-amz-date: 20260916T101500Z
    │        x-amz-content-sha256: e3b0c442...b855
    │        x-amz-security-token: IQoJb3JpZ2luX2Vj...       ◄── sealed envelope
    │        x-amz-source-arn: arn:aws:cloudfront::123456789012:distribution/ABC
    │        x-amz-source-account: 123456789012
    │        Authorization: AWS4-HMAC-SHA256
    │          Credential=ASIA.../20260916/us-east-1/s3/aws4_request,
    │          SignedHeaders=host;x-amz-content-sha256;x-amz-date;
    │                        x-amz-security-token;x-amz-source-arn;
    │                        x-amz-source-account,
    │          Signature=4f2c...
    ▼
[ Amazon S3 ]
    │ 6. Authentication (who is calling?)
    │    ├── Reads Access Key ID ('ASIA...') from the Credential field: the claimed identity
    │    ├── Decrypts x-amz-security-token to recover the temporary secret key
    │    │   and session metadata  (no credential-store lookup — it all
    │    │   arrived with the request)
    │    ├── Recomputes K_signing and the signature over the canonical request
    │    ├── Compares against the Signature header  (match = authentic)
    │    └── Checks the session has not expired
    │
    │ 7. Authorization (is it allowed?) — Evaluate Bucket Policy
    │    ├── Principal Check: Service == 'cloudfront.amazonaws.com'?        (Yes)
    │    ├── Action Check:    's3:GetObject' on 'amzn-s3-demo-bucket/image.png'? (Yes)
    │    └── Condition Check: AWS:SourceArn ==
    │        'arn:aws:cloudfront::123456789012:distribution/ABC'?           (Yes)
    │        └── Value comes from the signed x-amz-source-arn HEADER,
    │            not from the session token. It is inside SignedHeaders,
    │            so it cannot be altered without breaking the signature.
    │
    │ 8. Object Retrieval & Caching
    │    └── S3 returns HTTP 200 OK ──► CloudFront caches at edge ──► Serves to Client
    ▼
[ Client ]
```

##### (2) Configure

```tf
resource "aws_cloudfront_origin_access_control" "oac" {
  name                              = "s3-oac-control"
  description                       = "OAC for CloudFront to S3"
  origin_access_control_origin_type = "s3"
  signing_behavior                  = "always"
  signing_protocol                  = "sigv4"
}

# in aws_cloudfront_distribution
origin {
  origin_id                = "s3"
  domain_name              = aws_s3_bucket.site.bucket_regional_domain_name # REST endpoint
  origin_access_control_id = aws_cloudfront_origin_access_control.oac.id
}
```

Bucket policy: only this distribution may read

```json
{
  "Effect": "Allow",
  "Principal": { "Service": "cloudfront.amazonaws.com" },
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::amzn-s3-demo-bucket/*",
  "Condition": {
    "StringEquals": { "AWS:SourceArn": "arn:aws:cloudfront::123456789012:distribution/ABC" }
  }
}
```

* SSE-KMS bucket: the KMS key policy must also allow `cloudfront.amazonaws.com` (same `AWS:SourceArn` condition)
* SPA: default root object `index.html` + custom error responses 403/404 → `/index.html` (200)
  * S3 returns **403** for a missing key when CloudFront can't `s3:ListBucket`
* subfolder `/foo/` → `/foo/index.html` is **not** automatic on the REST endpoint: rewrite it with a CloudFront Function (viewer request)

##### (3) origin_access_control_origin_type

* s3
* lambda
* mediapackagev2 (live video packaging and distribution)
* elemental-mediastore (video asset storage)

##### (4) signing_behavior

| Value | CloudFront Action | Common Scenario |
| :--- | :--- | :--- |
| **always** | Overwrites/adds CloudFront's SigV4 signature on every request. | Standard private S3 bucket access. |
| **no-override** | Adds CloudFront's signature only if the incoming user request lacks an Authorization header. | Dual-access models (allowing fallback authentication). |
| **never** | Strips/omits CloudFront request signing entirely. | Public origins, end-user presigned URL passthrough, or debugging. |

#### 2.Private resources: VPC origin

CloudFront reaches an **internal** ALB, NLB or EC2 instance through ENIs it places in your private subnets. No request signing: access is controlled at the **network** layer.

##### (1) How it works

```
[ Client ]
    │ 1. HTTPS GET /api/orders
    ▼
[ CloudFront edge ] ── cache miss ──► [ CloudFront regional infrastructure ]
    │
    │ 2. AWS backbone (never the public internet)
    ▼
┌─ Your VPC ─────────────────────────────────────────────────────────────┐
│  [ Service-managed ENIs ]  in the ALB's private subnets                 │
│    ├── created/owned by CloudFront (like Lambda / PrivateLink ENIs)     │
│    └── security group: CloudFront-VPCOrigins-Service-SG                 │
│        │                                                               │
│        │ 3. Connect to the ALB's private IP                            │
│        ▼                                                               │
│  [ Internal ALB ]  SG inbound: allow CloudFront-VPCOrigins-Service-SG   │
│        │  no public IP, no public DNS record needed                     │
│        ▼                                                               │
│  [ Targets ]                                                           │
└────────────────────────────────────────────────────────────────────────┘
```

* who can use it: only distributions in the **owning account** (or accounts it's shared with via AWS RAM), so another customer's distribution can't point at it
* VPC requirement: an **internet gateway** must be attached to the VPC (for CloudFront's control plane), even though the subnets stay private
* TLS: for `https-only`, the origin domain name must match the ALB's certificate (e.g. `internal.example.com` with an ACM cert)

##### (2) Configure

```tf
resource "aws_cloudfront_vpc_origin" "alb" {
  vpc_origin_endpoint_config {
    name                   = "internal-alb"
    arn                    = aws_lb.internal.arn # ALB, NLB or EC2 instance ARN
    http_port              = 80
    https_port             = 443
    origin_protocol_policy = "https-only"
    origin_ssl_protocols {
      items    = ["TLSv1.2"]
      quantity = 1
    }
  }
}

# in aws_cloudfront_distribution
origin {
  origin_id   = "alb"
  domain_name = "internal.example.com" # matches the ALB cert
  vpc_origin_config {
    vpc_origin_id = aws_cloudfront_vpc_origin.alb.id
  }
}

# ALB SG: only CloudFront's VPC origin ENIs may connect
data "aws_security_group" "cf_vpc_origin" {
  name   = "CloudFront-VPCOrigins-Service-SG" # created by CloudFront in the VPC
  vpc_id = var.vpc_id
}

resource "aws_vpc_security_group_ingress_rule" "alb_from_cf" {
  security_group_id            = aws_security_group.alb.id
  referenced_security_group_id = data.aws_security_group.cf_vpc_origin.id
  from_port                    = 443
  to_port                      = 443
  ip_protocol                  = "tcp"
}
```
