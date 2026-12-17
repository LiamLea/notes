# CloudFront

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [CloudFront](#cloudfront)
    - [Overview](#overview)
      - [1.Viewer vs Origin](#1viewer-vs-origin)
      - [2.Requests to the origin](#2requests-to-the-origin)
        - [(1) Always done (not configurable)](#1-always-done-not-configurable)
        - [(2) Changed unless forwarded by the origin request policy](#2-changed-unless-forwarded-by-the-origin-request-policy)
        - [(3) Opt-in `CloudFront-*` headers (list them in the origin request policy)](#3-opt-in-cloudfront--headers-list-them-in-the-origin-request-policy)

<!-- /code_chunk_output -->


### Overview

#### 1.Viewer vs Origin
![](./imgs/cf_01.png)

||Viewer Request|Origin Request|
|-|-|-|
|When it runs|Every time a user (viewer) makes a request to CloudFront.|**Only on a cache miss**. If the file is already in the CloudFront cache, this never runs.|

#### 2.Requests to the origin

What CloudFront sends to a custom origin. The **origin request policy** decides which viewer headers are forwarded; the **cache policy** only decides the cache key.

##### (1) Always done (not configurable)

|Header|Behavior|
|-|-|
|`X-Forwarded-For`|Adds the viewer IP; if the viewer sent one, **appends** to it (so the leftmost entry can be spoofed)|
|`X-Amz-Cf-Id`|Adds a unique request ID|
|`Connection`|Replaced with `Keep-Alive`|
|`X-Forwarded-Proto`, `X-Real-IP`|Removed|

`Connection` header
* `Viewer ══connection A══> CloudFront ══connection B══> Origin (Envoy)`
* a viewer sends Connection: close. That means "close connection A when you're done with me". If CloudFront forwarded it, the origin would close connection B too. But connection B is shared by many viewers' requests, so it shouldn't close because of one viewer.

##### (2) Changed unless forwarded by the origin request policy

|Header|Default|
|-|-|
|`Host`|Origin's domain name|
|`User-Agent`|`Amazon CloudFront`|
|`Cookie`, `Accept-*`, `Referer`, …|Removed|

##### (3) Opt-in `CloudFront-*` headers (list them in the origin request policy)
  * client IP: `CloudFront-Viewer-Address` (IP:port, can't be faked by the viewer)
  * scheme: `CloudFront-Forwarded-Proto`
  * location: `CloudFront-Viewer-Country`, `-City`, `-ASN`, …
  * device: `CloudFront-Is-Mobile-Viewer`, …
  * TLS: `CloudFront-Viewer-TLS`, `-JA3-Fingerprint`, `-JA4-Fingerprint`
