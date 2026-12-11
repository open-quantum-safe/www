---
layout: default
parent: liboqs
title: Algorithms
nav_order: 2
has_children: true
has_toc: false
---

# Algorithms in liboqs

## Key encapsulation mechanisms (KEMs)

### NIST standards

- [**ML-KEM** (FIPS 203 version)](kem/ml-kem)

### NIST selections

- [**HQC**](kem/hqc)
- [**Kyber** (Round 3 version)](kem/kyber)

### Other algorithms

- [**BIKE**](kem/bike)
- [**Classic McEliece**](kem/classic_mceliece) <span class="label label-red">deprecated</span> Disabled by default since liboqs 0.17.0; planned for removal in liboqs 0.18.0.
- [**FrodoKEM**](kem/frodokem)
- [**NTRU**](kem/ntru)
- [**NTRU-Prime**](kem/ntruprime)

## Signature schemes

### NIST standards

- [**ML-DSA** (FIPS 204 version)](sig/ml-dsa)
- [**SLH-DSA** (FIPS 205 version)](sig/slh-dsa)

### NIST selections

- [**Falcon**](sig/falcon)

### NIST PQ signatures on-ramp

- [**CROSS**](sig/cross)
- [**FAEST**](sig/faest)
- [**MAYO**](sig/mayo)
- [**MQOM**](sig/mqom)
- [**QR-UOV**](sig/qruov)
- [**SDitH**](sig/sdith)
- [**SNOVA**](sig/snova)
- [**SQIsign**](sig/sqisign)
- [**UOV**](sig/uov)

## Stateful hash-based signature schemes

{: .warning }
XMSS and LMS are not built by default; they can be enabled with the `OQS_ENABLE_SIG_STFL_XMSS` and `OQS_ENABLE_SIG_STFL_LMS` build options.  Even when they are enabled, only signature verification is available by default.  Key generation and signing require the additional build option `OQS_HAZARDOUS_EXPERIMENTAL_ENABLE_SIG_STFL_KEY_SIG_GEN`, and should only be used in non-production experiments and with extreme care: the application must manage the secret key's state, and signing twice with the same state can reveal the key to an attacker.  See the [overview of stateful signatures in liboqs](sig_stfl/overview) before using them.

- [**LMS**](sig_stfl/lms)
- [**XMSS**](sig_stfl/xmss)
