---
layout: default
parent: Applications and protocols
title: External users of OQS
nav_order: 5
---

# External users of OQS

liboqs has been used in the following external projects:

- Meta:
  - <a href="https://engineering.fb.com/2024/05/22/security/post-quantum-readiness-tls-pqr-meta/">Post-quantum readiness for TLS at Meta</a>
  - <a href="https://engineering.fb.com/2024/08/28/security/post-quantum-cryptography-meta/">Meta is getting ready for post-quantum cryptography</a> (podcast, liboqs mentioned at the 25-minute mark)
- <a href="https://hsm.utimaco.com/news/utimaco-evolutionq-set-standards-by-taking-post-quantum-crypto-open-source/">Utimaco Hardware Security Module demo</a> with evolutionQ
- <a href="https://github.com/Microsoft/PQCrypto-VPN">Microsoft Post-Quantum Cryptography VPN</a>: Experimental fork of OpenVPN adding post-quantum cryptography, to evaluate functionality and performance of quantum resistant cryptography in a VPN setting.
- <a href="https://www.mullvad.net/en/blog/2017/12/8/introducing-post-quantum-vpn-mullvads-strategy-future-problem/">Mullvad VPN</a>: Public beta of Mullvad's VPN client using post-quantum key exchange.
- <a href="https://github.com/thales-e-security/goliboqs">Thales eSecurity Go wrapper</a>
- <a href="https://github.com/liesware/coherence/">Liesware Coherence Cryptographic Server</a>
- Senetas/Thales High Speed Encryption: implementation of hybrid RSA/EC and QRA/QKD
- <a href="https://blogs.cisco.com/security/tls-ssh-performance-pq-kem-auth">Cisco: Post-Quantum TLS 1.3 and SSH Performance (preliminary results)</a>
- <a href="https://github.com/strongX509/docker/tree/master/pq-strongswan">strongSwan: Post-Quantum IKEv2 demo</a>
- <a href="https://newsroom.ibm.com/2020-11-30-IBM-Cloud-Delivers-Quantum-Safe-Cryptography-and-Hyper-Protect-Crypto-Services-to-Help-Protect-Data-in-the-Hybrid-Era">IBM Cloud</a>
- <a href="https://github.com/hannestschofenig/mbedtls">mbedTLS</a>
- <a href="https://lists.freebsd.org/pipermail/dev-commits-ports-main/2021-September/018107.html">FreeBSD</a>
- <a href="https://tracker.debian.org/pkg/liboqs">Debian</a>
- Igor Barshteyn:
    - <a href="https://www.linkedin.com/pulse/demonstrating-quantum-safe-tls-13-web-server-client-nist-barshteyn/">Demonstrating a Quantum-Safe TLS 1.3 Web Server-Client Architecture with NIST Level 5 Security</a>
    - <a href="https://www.linkedin.com/pulse/quic-protocol-quantum-safe-cryptography-presenting-future-igor/">The QUIC Protocol and Quantum-Safe Cryptography - Presenting a Platform for Much-Needed Future Experiments</a>
- <a href="https://github.com/buyobuyo404/PQCrypto">Chongqing University PQCrypto project</a>, adding post-quantum cryptography to X.509, TLS, and OCSP in Go crypto
- Entrust:
  - <a href="https://www.entrust.com/newsroom/press-releases/2022/entrust-helps-enterprises-prepare-now-for-post-quantum-security-journey">"Entrust Helps Enterprises Prepare Now for Post Quantum Security Journey With New PQ Testing and Development Solutions"</a>
  - <a href="https://www.entrust.com/digital-security/hsm/products/nshield-software/codesafe">Entrust CodeSafe - supporting the nShield Post-Quantum Cryptography SDK</a>
  - <a href="https://www.entrust.com/podcast-channels/entrust-engage">Entrust Engage Podcasts</a>
- <a href="https://sandboxaq.com/">SandboxAQ</a>:
  - <a href="https://cryptographycaffe.sandboxaq.com/posts/sandwich-release/">Sandwich</a>
  - <a href="https://cryptographycaffe.sandboxaq.com/posts/pq-fido/">End-to-End PQ-Secure Fido2 Protocol</a>
- <a href="https://www.expressvpn.com/blog/lightway-post-quantum/">ExpressVPN</a> (see also story at <a href="https://www.techradar.com/computing/cyber-security/expressvpn-launches-post-quantum-protection">TechRadar</a>)
- SoftIron: <a href="https://blog.softiron.com/engineering/quantum-computers-are-coming-for-your-data-time-to-panic/">post-quantum cryptography</a> in <a href="https://softiron.com/resources/softiron-launches-worlds-first-post-quantum-safe-virtualization-and-private-cloud-solutions-with-q4-2024-updates/">virtualization and private cloud</a>
- Embetrix:
  - <a href="https://github.com/embetrix/meta-oqs">meta-oqs</a>: oqs support for embedded Linux (<a href="https://github.com/embetrix/meta-oqs/blob/scarthgap/README.md">README</a>, <a href="https://github.com/embetrix/meta-oqs/blob/scarthgap/GUIDES.md">Guides</a>)
- [Rosenpass](https://github.com/rosenpass/rosenpass)
- <a href="https://www.vesvault.com">VESvault</a>:
  - <a href="https://github.com/vesvault/libVES.c">libVES.c</a>: end-to-end encryption / key exchange library in C, with the `ves` CLI — ML-KEM-768 via liboqs as the default key algorithm
  - <a href="https://github.com/vesvault/libVES">libVES.js</a>: the same library for browser and Node (npm `libves`), with liboqs compiled to WebAssembly embedded in the package
  - <a href="https://github.com/vesvault/subtlepq">subtlepq</a>: post-quantum polyfill for the Web Cryptography API (npm `subtlepq`) — ML-KEM and ML-DSA per the WICG modern-algos draft, powered by a minimal liboqs WebAssembly build (75 KB for all six ML-KEM/ML-DSA parameter sets)
- <a href="https://qanum.org/">Qanum</a>: proof-of-work layer-1 blockchain in Rust (public testnet) that uses liboqs through liboqs-rust for ML-DSA and SLH-DSA transaction signatures and for ML-KEM-1024 in its hybrid X25519 + ML-KEM-1024 peer-to-peer transport (<a href="https://qanum.org/docs/benchmarks/2026-10-14_x86-64/">signature benchmarks</a>)
- <a href="https://polaris-id.org/">Polaris ID</a>: open-core identity-credential system; signs credentials with ML-DSA-65 through <a href="https://github.com/open-quantum-safe/liboqs-python">liboqs-python</a>, and issues no signature that a second, independent implementation (pyca/cryptography on OpenSSL) does not also verify (<a href="https://github.com/EgorKhaklin/polaris-id">source</a>)

If you're using liboqs, please get in touch and we'll add you to the list!

## Former users

<details markdown="block">
<summary>Click here to see an archive of former users of OQS.</summary>

- wolfSSL:
  - <a href="https://www.wolfssl.com/nist-announces-post-quantum-algorithm-standardization/">NIST Announces Post-Quantum Algorithm Standardization</a>
  - <a href="https://www.wolfssl.com/end-summer-post-quantum-round/">End of Summer Post-Quantum Round Up</a>
  - <a href="https://www.wolfssl.com/wolfssl-liboqs-integration/">wolfSSL liboqs integration</a>
  - <a href="https://www.wolfssl.com/hybrid-post-quantum-groups-tls-1-3/">wolfSSL hybrid post-quantum groups in TLS 1.3</a>
  - <a href="https://www.wolfssl.com/post-quantum-curl/">wolfSSL post-quantum cURL</a>
  - <a href="https://www.wolfssl.com/integration-falcon-signature-scheme-wolfssl/">Integration of the Falcon signature scheme into wolfSSL</a>
  - <a href="https://www.wolfssl.com/post-quantum-research-results-pq-wolfssl-team/">Post-quantum research results from the pq-wolfssl team</a>
  - <a href="https://www.wolfssl.com/open-quantum-safe-wolfssl-joint-wireshark-integration/">Open Quantum Safe and wolfSSL Joint Wireshark Integration</a>
  - <a href="https://www.wolfssl.com/post-quantum-performance-research-results/">Post-Quantum Performance Research Results</a>
  - <a href="https://qiita.com/kj1/items/8531feac2f3a56e6d6d9">Trying Post-Quantum Cryptography with TLS (Part 1: Key Exchange) (Japanese)</a>
  - <a href="https://qiita.com/kj1/items/f311c0eb2baf049b3cc3">Trying Post-Quantum Cryptography with TLS (Part 2: Authentication) (Japanese)</a>
  - <a href="https://www.wolfssl.com/post-quantum-goodies-wolfssl-5-1-1-falcon/">Post-Quantum Goodies in wolfSSL 5.1.1: FALCON</a>
  - <a href="https://www.youtube.com/watch?v=0gveI0_9HYo">Post-quantum demo of wolfSSL</a>
  - <a href="https://www.wolfssl.com/post-quantum-tls-1-3-key-establishment-comes-stm32-cortex-m4/">Post-Quantum TLS 1.3 Key Establishment comes to STM32 Cortex M4</a> (<a href="https://www.youtube.com/watch?v=OK6MKXYiVBY">Youtube video</a>)
  - <a href="https://www.wolfssl.com/post-quantum-ssh-v2-0-wolfssh/">Post-Quantum SSH v2.0 with wolfSSH</a>
  - <a href="https://www.wolfssl.com/wolfmqtt-post-quantum-kyber-falcon/">wolfMQTT with Post-Quantum KYBER and FALCON</a>
  - <a href="https://www.wolfssl.com/deprecation-notice-liboqs-integration/">wolfSSL deprecation notice for liboqs

</details>