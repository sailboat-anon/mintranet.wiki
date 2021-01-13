# High Availability
Deployments through kubernetes ensure [high-availability](https://microk8s.io/docs), low-latency services to keep our **mintranet** functional under any load.

# Stability
BSD has long proven the stalwart of stability, and [FreeBSD](https://www.freebsd.org/) has always been accessible to the novice/intermediate unix enthusiast.

# Security
## OS
* [FreeBSD](https://en.wikipedia.org/wiki/FreeBSD#Security) provides several security-related features including access control lists (ACLs), security event auditing, extended file system attributes, mandatory access controls (MAC) and fine-grained capabilities.

## VPN
* [WireGuard](https://www.wireguard.com/) manages VPN traffic and serves as the edge server

## Transport
* TLS 1.3 ([RFC 8446](https://tools.ietf.org/html/rfc8446)) where-ever possible; 1.2 [RFC 5246](https://tools.ietf.org/html/rfc5246) otherwise; never [1.1](https://security.stackexchange.com/questions/57878/what-are-the-main-vulnerabilities-of-tls-v1-1);

## Encryption
* [OpenSSL](https://www.openssl.org/) with [AES-256](https://tools.ietf.org/html/rfc3565) cypher
* At rest: [VeraCrypt](https://sourceforge.net/projects/veracrypt/)

## Public Key Infrastructure
* OpenXPKI: [Features](http://www.openxpki.org/features.html) | [GitHub](https://github.com/openxpki/openxpki/)

## Architecture
* [Serverless design](https://en.wikipedia.org/wiki/Serverless_computing) / [Microservices](https://en.wikipedia.org/wiki/Microservices)
* Each microservice is [containerized](https://www.docker.com/) to ensure security, dependency compliance, low-bloat, and high-availability