# Lattice: Decentralized Privacy-Preserving Authentication & Session Security Architecture

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24983020.svg)](https://doi.org/10.5281/zenodo.24983020)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Status](https://img.shields.io/badge/Status-Open%20Architectural%20Blueprint%20(v1.7)-blue.svg)](./Lattice_Architecture_Specification_v1.7.pdf)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--3294--1119-A6CE39.svg)](https://orcid.org/0009-0008-3294-1119)

**Author:** Max Gecse, Principal Cybersecurity Architect ([blackanalytica.com](https://blackanalytica.com))  
**Archival DOI:** [10.5281/zenodo.24983020](https://doi.org/10.5281/zenodo.24983020) (Latest Version: **v1.7** — December 8, 2026)  
**ORCID:** [0009-0008-3294-1119](https://orcid.org/0009-0008-3294-1119)

---

## Overview

Modern digital identity architectures force a false trade-off between user privacy and platform security. Centralized identity providers create systemic tracking vectors and single points of failure, while purely anonymous systems remain exposed to automated Sybil farms, credential stuffing, and session hijacking.

**Lattice** is a 10-section technical architecture blueprint that decouples human uniqueness verification from day-to-day service authentication. Every user holds a single hardware-sealed link secret ($s$) and a blinded device key commitment ($H(pk_{\text{dev}})$) inside a user-controlled wallet, deriving unique, unlinkable domain-scoped pseudonyms ($\text{nym}_{RP}$) per Relying Party while enforcing a strict **1-account-per-human ceiling** without cross-service correlation.

> *Terminology Note:* The architectural codename **Lattice** refers to the multi-zone trust mesh topology and is distinct from post-quantum *lattice-based* cryptographic primitives (ML-KEM, ML-DSA, SLH-DSA, LaBRADOR), which are explicitly specified in the §10 migration roadmap.

---

## Repository Contents

* **[Lattice Architecture Specification (v1.7)](./Lattice_Architecture_Specification_v1.7.pdf)** — Complete 10-section architectural blueprint covering Trust Zones (`Z1`–`Z5`), Issuance & Threshold-OPRF Deduplication, Presentation & Device-Binding Bridge Proofs, DBSC Session Continuity, Formal Invariants (`I-1`–`I-6`), Residual Threat Matrix, Unobservable ZK Accumulator Revocation, and Post-Quantum Migration.
* **[Lattice Architecture Executive Summary](./Lattice%20Architecture%20Executive%20Summary.pdf)** — High-level architectural overview and alignment with eIDAS 2.0 and GDPR data minimization principles.

---

## Core Architectural Pillars

* **Local-First Identity Sovereignty (`Z1` & `Z2`):** Accredited Personhood Issuers verify identity evidence once, immediately purge raw PII, and issue a blind **BBS signature (`BLS12-381`)** over a hardware-wrapped link secret ($s$) and blinded device public key commitment ($H(pk_{\text{dev}})$).
* **Unlinkable Per-Service Uniqueness (`Z3` & `Z4`):** Domain-scoped deterministic pseudonyms ($\text{nym}_{RP} = H_2C(\text{"lattice/v1"} \parallel \text{scope}_{RP})^s$) combined with a federated **$t$-of-$n$ Threshold-OPRF (`RFC 9497`)** deduplication committee enforce a strict one-account-per-human ceiling per Relying Party without cross-service tracking.
* **Cross-Device Continuity & Recovery (`D-1`):** Secondary device enrollment and device-loss recovery preserve existing RP accounts via zero-knowledge link-secret equality proofs ($\pi_{\text{link}}$) against a public initial commitment ($C_{s,0}$) backed by threshold Shamir shares or HSM-sealed backups of $(s, r_0)$, with rate-limited catastrophic loss fallback and credential seasoning predicates.
* **Hardware-Bound Session Integrity:** Phishing-resistant FIDO2/WebAuthn passkeys and ZK device-binding bridge proofs ($\pi_{\text{bridge}}$) during onboarding are paired with **Device Bound Session Credentials (DBSC)**—short-lived (5–10 minute TTL) cookies refreshed via TPM 2.0 / Secure Enclave keys—to neutralize infostealer cookie exfiltration.
* **Unobservable Revocation:** Substitutes correlatable bitstring status lists with pairing-based **ZK accumulators** queried via **Oblivious HTTP (`RFC 9458`)** under non-colluding relay/gateway assumptions.
* **Crypto-Agile Post-Quantum Roadmap:** Explicitly separates unconditional transcript zero-knowledge from Harvest-Now-Decrypt-Later (HNDL) exposure on persisted DLP pseudonyms and OPRF tags, defining a phased transition to symmetric `SHAKE-256` pseudonyms, PQ-OPRF, NIST PQC standards (`FIPS 203/204/205`), and lattice-based anonymous credentials.

---

## Changelog (v1.7)

* **v1.7 (2026-12-08):**
  * **Cryptographic & Protocol Hardening:** Added blinded device key commitment ($H(pk_{\text{dev}})$) at issuance; mandated raw ECDSA signatures ($\sigma_{\text{dev}}$) remain strictly private witnesses inside $\pi_{\text{bridge}}$; added cross-credential link-secret equality proofs ($\pi_{\text{link}}$) for multi-device/recovery continuity; updated `D-1` backups to include $(s, r_0)$ and aligned `I-1` export exceptions; restored rate-limited catastrophic loss fallback with credential seasoning predicates.
  * **Post-Quantum HNDL Precision (§10.1):** Separated unconditional interactive proof zero-knowledge from HNDL retroactive linkability risks on persisted DLP pseudonyms ($\text{nym}_{RP}$) and `RFC 9497` OPRF deduplication tags ($T$).
  * **Peer Review & Standards Alignment:** Updated classification to *Open Architectural Blueprint*, clarified `Lattice` codename vs. lattice-based PQC primitives, restored honest residual threat matrix entries, and verified normative references (`ZKAttest`, `Chase et al. 2022`, `RFC 9497`, `RFC 9458`, `W3C DBSC`, `NIST FIPS 203–205`).
* **v1.0 (2026-12-04):** Initial public release and Zenodo archival deposit.

---

## Citation

If you reference or build upon this specification, please cite:

```bibtex
@techreport{gecse2026lattice,
  author       = {Gecse, Max},
  title        = {{Lattice: Decentralized Privacy-Preserving Authentication \& Session Security Architecture (Version 1.7)}},
  institution  = {Blackanalytica},
  year         = {2026},
  month        = dec,
  doi          = {10.5281/zenodo.24983020},
  url          = {[https://doi.org/10.5281/zenodo.24983020](https://doi.org/10.5281/zenodo.24983020)}
}
