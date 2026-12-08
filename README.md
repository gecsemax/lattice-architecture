# Lattice: Decentralized Privacy-Preserving Authentication & Session Security Architecture

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24983020.svg)](https://doi.org/10.5281/zenodo.24983020)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Status: Open Public Standard](https://img.shields.io/badge/Status-Open%20Public%20Standard-blue.svg)](#documentation)

**Author:** Max Gecse, Principal Cybersecurity Architect ([blackanalytica.com](https://blackanalytica.com))  
**ORCID:** [0009-0008-3296-XXXX](https://orcid.org/) *(replace with your full 16-digit ORCID)*

---

## Overview

Modern digital identity architectures force a false trade-off between user privacy and platform security. Centralized identity providers create systemic tracking vectors and single points of failure, while purely anonymous systems remain exposed to automated Sybil farms, credential stuffing, and session hijacking.

**Lattice** decouples human uniqueness verification from day-to-day service authentication. Every user holds a single hardware-sealed link secret ($s$), deriving unlinkable domain-scoped pseudonyms, strict one-account-per-person guarantees per relying party, and hardware-bound sessions—without any issuer, operator, or relying party ever holding a cross-service activity map.

## Core Architectural Pillars

* **Local-First Identity Sovereignty:** Identity attributes remain exclusively inside an encrypted, user-controlled local wallet. Accredited Personhood Issuers blind-sign credentials over BLS12-381 using **BBS signatures**, enabling zero-knowledge predicate proofs (e.g., `unique_human`, `age_over_18`) without disclosing PII.
* **Unlinkable Per-Service Uniqueness:** A **Threshold-OPRF (RFC 9497)** deduplication committee prevents multi-credential farming at issuance, while deterministic, origin-scoped pseudonyms ($\text{nym}_{RP} = H_2C(\text{"lattice/v1"} \parallel \text{scope}_{RP})^s$) enforce a strict one-account-per-person ceiling per service with zero cross-service linkability.
* **Hardware-Bound Session Integrity:** Phishing-resistant FIDO2/WebAuthn passkeys gate onboarding and high-risk actions, while **Device Bound Session Credentials (DBSC)** anchor short-lived session cookies (5–10 min TTL) to TPM 2.0 / Secure Enclave keys so exfiltrated cookies expire within one refresh window.
* **Censorship-Resistant Revocation:** Replaces correlatable bitstring status lists with pairing-based **ZK accumulators** fetched over **Oblivious HTTP (RFC 9458)**, governed by federated trust registries and public transparency logs.
* **Crypto-Agile Post-Quantum Path:** Pairs information-theoretically unconditional proof unlinkability with a phased transition to **ML-KEM, ML-DSA, SLH-DSA**, and lattice-based anonymous credentials.

## Documentation

* **[Technical Architecture Specification (Full Blueprint, §1–§10)](./lattice_architecture_specification.pdf)** — Complete protocol flows, five-zone trust model (`Z1–Z5`), formal security invariants (`I-1–I-6`), threat mitigation matrix, and post-quantum migration roadmap.
* **[Executive Summary & Architectural Abstract](./Lattice%20Architecture%20Executive%20Summary.pdf)** — High-level 2-page overview for decision-makers and architectural review.

## Architecture & Standards Stack

| Layer | Standards & Primitives |
| :--- | :--- |
| **Credentials & ZK Proofs** | W3C VC 2.0, IRTF CFRG BBS Suite (BLS12-381), Pedersen + Schnorr PoK, Pairing-based ZK Accumulators |
| **Deduplication & Privacy** | Threshold 2HashDH OPRF (RFC 9497), Oblivious HTTP (RFC 9458), Privacy Pass (RFC 9576–9578) |
| **Authentication & Sessions** | FIDO2 / WebAuthn Level 3, W3C Digital Credentials API, Device Bound Session Credentials (DBSC), OAuth DPoP (RFC 9449) |
| **Network Integrity** | RPKI / ROA / ROV (RFC 6811), ASPA, DNSSEC, Certificate Transparency (RFC 9162) |
| **Post-Quantum Migration** | ML-KEM-768 (FIPS 203), ML-DSA-65 (FIPS 204), SLH-DSA (FIPS 205), LaBRADOR / SHAKE-256 |

## How to Cite

If you reference Lattice in research, architectural reviews, or standardization discussions, please cite the Zenodo archival record:

```bibtex
@techreport{gecse2026lattice,
  author       = {Gecse, Max},
  title        = {{Lattice: Decentralized Privacy-Preserving Authentication \& Session Security Architecture}},
  year         = {2026},
  month        = dec,
  institution  = {Blackanalytica},
  version      = {1.0.0},
  doi          = {10.5281/zenodo.24983020},
  url          = {[https://doi.org/10.5281/zenodo.24983020](https://doi.org/10.5281/zenodo.24983020)}
}
