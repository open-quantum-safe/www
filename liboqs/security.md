---
layout: default
parent: liboqs
title: Security policy
nav_order: 3
---

# Security policy

The [liboqs security policy document](https://github.com/open-quantum-safe/liboqs/blob/main/SECURITY.md) lists the supported versions of liboqs, explains which problems should be reported privately and which publicly, sets out the criteria for a valid security report, and describes the threat model that liboqs aims to protect against.  The [liboqs threat model](https://github.com/open-quantum-safe/liboqs/blob/main/.github/THREAT_MODEL.md) describes in more detail the security boundaries used to assess reports.

Security reports for liboqs will be handled in accordance with the [OQS security response process](https://github.com/open-quantum-safe/tsc/blob/main/security/response-process.md).

## Reporting security bugs

Before reporting a security bug in liboqs, please read [how to decide how to report](https://github.com/open-quantum-safe/liboqs/blob/main/SECURITY.md#deciding-how-to-report) in the liboqs security policy.  Because liboqs is intended for prototyping and experimentation, many bugs, such as crashes without memory corruption, memory leaks, and hardening suggestions, should be reported publicly as a GitHub issue or as a pull request with a fix.  Problems in the categories that the policy lists for private reporting, such as memory-safety violations that attacker-controlled input can trigger or disclosure of secret key material, should be submitted as a [draft security advisory on GitHub](https://github.com/open-quantum-safe/liboqs/security/advisories/new).  Reports that do not meet the policy's criteria may be closed and redirected to the public issue tracker.

For oqs-provider, please submit a [security disclosure on GitHub](https://github.com/open-quantum-safe/oqs-provider/security).

We do not run a bug bounty program.

## General principles

We do aim to create reliable, secure software implementing post-quantum cryptography.  However, we are primarily a research project focused on prototyping and evaluating post-quantum cryptography, not on creating products, so our response to security issues will be on a best-effort basis, and we do not make guarantees on timelines.  Note that many algorithm implementations included in OQS are obtained from other projects; resolving issues may require coordination with other parties and this may affect resolution time.

Note that a cryptanalytic flaw in an algorithm may result in an algorithm being temporarily removed until its creators issue a fix, or permanently removed if broken.

The goal of these integration is to provide easy prototyping of quantum-resistant cryptography and should not be considered "production quality".  Please see more about [limitations of our prototype software](../about#limitations).

## Security audits and reviews

Trail of Bits carried out a review of portions of liboqs in 2024.  Their report can be found at [https://github.com/trailofbits/publications/blob/master/reviews/2025-04-quantum-open-safe-liboqs-securityreview.pdf](https://github.com/trailofbits/publications/blob/master/reviews/2025-04-quantum-open-safe-liboqs-securityreview.pdf).
