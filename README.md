# Lattice: Decentralized Privacy-Preserving Authentication & Session Security Architecture

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24983020.svg)](https://doi.org/10.5281/zenodo.24983020)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Open%20Architectural%20Blueprint%20(v1.7)-blue.svg)](./Lattice_Architecture_Specification_v1.7.pdf)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--3294--1119-A6CE39.svg)](https://orcid.org/0009-0008-3294-1119)

**Author:** Max Gecse, Principal Cybersecurity Architect ([blackanalytica.com](https://blackanalytica.com))  
**Latest version:** v1.7 (December 8, 2026), archived at [10.5281/zenodo.24983020](https://doi.org/10.5281/zenodo.24983020)

---

## Overview

Modern digital identity architectures force a false trade-off between user privacy and platform security. Centralized identity providers create systemic tracking vectors and single points of failure, while purely anonymous systems remain exposed to automated Sybil farms, credential stuffing, and session hijacking.

**Lattice** is a 10-section architecture blueprint that decouples human uniqueness verification from day-to-day service authentication. Each user holds a single hardware-sealed link secret $s$ and a blinded device key commitment $H(pk_{\text{dev}})$ in a user-controlled wallet, and derives an unlinkable, domain-scoped pseudonym $\text{nym}_{RP}$ for each Relying Party. This enforces a bounded one-account-per-human ceiling per service without cross-service correlation.

> **Terminology note:** The codename **Lattice** refers to the multi-zone trust mesh topology. It is distinct from post-quantum *lattice-based* cryptographic primitives (ML-KEM, ML-DSA, SLH-DSA, LaBRADOR), which appear in the §10 migration roadmap.

---

## Repository Contents

- **[Lattice Architecture Specification (v1.7)](./Lattice%20Architecture%20Specification%20%28v1.7%29%20%282%29.pdf)**: the complete blueprint, covering Trust Zones (`Z1`–`Z5`), issuance and Threshold-OPRF deduplication, presentation and device-binding bridge proofs, DBSC session continuity, formal invariants (`I-1`–`I-6`), the residual threat matrix, unobservable ZK accumulator revocation, and post-quantum migration.
- **[Executive Summary](./Lattice%20Architecture%20Executive%20Summary.pdf)**: a high-level overview and alignment with eIDAS 2.0 and GDPR data minimization principles.

---

## Core Architectural Pillars

- **Local-First Identity Sovereignty (Z1 & Z2):** Accredited Personhood Issuers verify identity evidence once, immediately purge raw PII, and issue a blind BBS signature (BLS12-381) over a hardware-wrapped link secret s and a blinded device public key commitment H(pkdev).
- **Unlinkable Per-Service Uniqueness (Z3 & Z4):** Domain-scoped deterministic pseudonyms $\text{nym}_{RP} = \mathrm{H2C}(\text{"lattice/v1"} \parallel \text{scope}_{RP})^{s}$, combined with a federated $t$-of-$n$ Threshold-OPRF (RFC 9497) deduplication committee, enforce a bounded one-account-per-human ceiling per Relying Party without cross-service tracking.
- **Cross-Device Continuity & Recovery (D-1):** Secondary device enrollment and device-loss recovery preserve existing RP accounts via zero-knowledge link-secret equality proofs (πlink) against a public initial commitment Cs,0, backed by threshold Shamir shares or HSM-sealed backups of (s,r0), with a rate-limited catastrophic-loss fallback and credential seasoning predicates.
- **Hardware-Bound Session Integrity:** Phishing-resistant FIDO2/WebAuthn passkeys and ZK device-binding bridge proofs (πbridge) during onboarding are paired with Device Bound Session Credentials (DBSC): short-lived (5–10 minute TTL) cookies refreshed via TPM 2.0 / Secure Enclave keys, preventing exfiltrated session cookies from remaining valid across refresh cycles on remote hosts.
- **Unobservable Revocation:** Replaces correlatable bitstring status lists with pairing-based ZK accumulators queried via Oblivious HTTP (RFC 9458), under non-colluding relay/gateway assumptions.
- **Crypto-Agile Post-Quantum Roadmap:** Separates the statistical zero-knowledge of presentation transcripts from Harvest-Now-Decrypt-Later (HNDL) exposure of persisted DLP-based pseudonyms and OPRF tags, and defines a phased transition to symmetric SHAKE-256 pseudonyms, PQ-OPRF, NIST PQC standards (FIPS 203/204/205), and lattice-based anonymous credentials.

---

## Status and Limitations

Lattice is an **architectural blueprint**, not a deployed system:

- There is no reference implementation yet, and performance figures for the bridge proof ($\pi_{\text{bridge}}$) on mobile hardware have not yet been benchmarked.
- The design has not undergone formal security analysis or independent peer review.
- Out-of-band account rental, coercion, multiple citizenships, and the catastrophic-loss fallback are bounded rather than eliminated, and are documented as residual risks in the threat matrix.

Feedback, critique, and review from the cryptography and identity community are very welcome. Please open an issue.

---

## Changelog

- **v1.7 (2026-12-08)**
  - **Protocol hardening:** Added the blinded device key commitment $H(pk_{\text{dev}})$ at issuance. Raw ECDSA signatures ($\sigma_{\text{dev}}$) must remain private witnesses inside $\pi_{\text{bridge}}$. Added cross-credential link-secret equality proofs ($\pi_{\text{link}}$) for multi-device use and recovery. Updated `D-1` backups to include $(s, r_0)$ and aligned the `I-1` export exception. Restored the rate-limited catastrophic-loss fallback with credential seasoning predicates.
  - **Post-quantum precision (§10.1):** Separated the zero-knowledge of interactive proof transcripts from the HNDL retroactive linkability risk of persisted DLP pseudonyms ($\text{nym}_{RP}$) and `RFC 9497` OPRF deduplication tags ($T$).
  - **Editorial revisions:** Reclassified the document as an *Open Architectural Blueprint*, clarified the `Lattice` codename versus lattice-based PQC, restored the residual threat matrix entries, and corrected the references (`ZKAttest`, `Chase et al. 2022`, `RFC 9497`, `RFC 9458`, `W3C DBSC`, `NIST FIPS 203–205`).
- **v1.1–v1.6 (2026-12-08):** Intermediate revisions, consolidated into v1.7.
- **v1.0 (2026-12-04):** Initial public release and Zenodo archival deposit.

---

## Citation

If you reference or build upon this specification, please cite:

```bibtex
@techreport{gecse2026lattice,
  author      = {Gecse, Max},
  title       = {{Lattice: Decentralized Privacy-Preserving Authentication \& Session Security Architecture (Version 1.7)}},
  institution = {Blackanalytica},
  year        = {2026},
  month       = dec,
  doi         = {10.5281/zenodo.24983020},
  url         = {[https://doi.org/10.5281/zenodo.24983020](https://doi.org/10.5281/zenodo.24983020)}
}
---

## License

> Licensed under the MIT License. Copyright (c) 2026 Max Gecse. See the LICENSE file for details.
