# Payment Gateway

<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=false} -->

<!-- code_chunk_output -->

- [Payment Gateway](#payment-gateway)
    - [Overview](#overview)
      - [1.payment gateway](#1payment-gateway)
        - [(1) authorize and capture](#1-authorize-and-capture)
      - [2.3DS](#23ds)

<!-- /code_chunk_output -->


### Overview

#### 1.payment gateway
it’s the service that processes credit/debit card payments for online stores and retailers.

![](./imgs/pg_01.png)

##### (1) authorize and capture
* authorization verifies the card and reserves funds
    * e.g. When you hit "Place Order" in checkout page

* capture transfers the reserved funds to the merchant
    * e.g. When you Check-In at the restaurant

![](./imgs/pg_02.png)

#### 2.3DS

3DS (3-D Secure) is an authentication protocol that adds an extra layer of security to online card payments by **verifying the cardholder's identity**—typically via a one-time passcode or biometric check—before **authorizing** the transaction.

3-D stands for Three-Domain:
* Acquirer Domain: Entities that initiate and receive results of 3DS authentication, including merchants, acquirers and payment service providers. WeChat Pay belongs here as a **payment service provider** that initiates and relays 3DS authentication messages.
* Issuer Domain: The bank or financial institution that issued the customer's card.
* Interoperability Domain: The card network infrastructure (like Visa, Mastercard, or American Express) that connects the two sides and runs the protocol.

![](./imgs/pg_03.png)