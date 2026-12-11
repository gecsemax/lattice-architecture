# UPAS: Unlinkable Personhood & Authentication Stack

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076322.svg)](https://doi.org/10.5281/zenodo.25076322)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status](https://img.shields.io/badge/Status-Open%20Architectural%20Blueprint%20(v1.8)-blue.svg)](./UPAS_Architecture_Specification_v1.8.pdf)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--3294--1119-A6CE39.svg)](https://orcid.org/0009-0008-3294-1119)

**Author:** Max Gecse, Principal Cybersecurity Architect ([blackanalytica.com](https://blackanalytica.com))  
**Latest version:** v1.8 (December 11, 2026), archived at [10.5281/zenodo.25076322](https://doi.org/10.5281/zenodo.25076322)  
**Previous version:** v1.7, published as *Lattice*, archived at [10.5281/zenodo.24983020](https://doi.org/10.5281/zenodo.24983020)

> **Renamed:** up to v1.7 this project was called **Lattice**. It is now **UPAS**, to avoid confusion with *lattice-based* cryptography (ML-KEM, ML-DSA, SLH-DSA, LaBRADOR), which appears only in the §10 migration roadmap. Old links to `gecsemax/lattice-architecture` redirect here.

---

## Overview

Most identity systems make users choose between privacy and security. Centralized identity providers can track users across services and are single points of failure. Fully anonymous systems, on the other hand, are open to Sybil farms, credential stuffing and session hijacking.

**UPAS** separates the one-time check that a user is a unique human from everyday login at individual services. Each user holds one hardware-sealed link secret $s$ and a hidden commitment to a device key $H(pk_{\text{dev}})$ in a wallet they control. From $s$ the wallet derives a separate pseudonym $\text{nym}_{RP}$ for every relying party. Each RP sees the same pseudonym on every visit, so a credential can hold at most one account per service, while different RPs cannot link their pseudonyms.

---

## Repository Contents


- **[UPAS Architecture Specification (v1.8)](./UPAS_Architecture_Specification_v1.8.pdf)**: the current specification. It covers trust zones (`Z1`–`Z5`), issuance and Threshold-OPRF deduplication, presentation and device-binding proofs, the end-to-end protocol flow, DBSC sessions, security goals (`I-1`–`I-6`), the threat matrix, revocation, post-quantum migration and open problems.
- **[Lattice Architecture Specification (v1.7)](./archive/Lattice%20Architecture%20Specification%20%28v1.7%29%20%282%29.pdf)**: the previous version, kept for reference.
- **[Executive Summary](./archive/Lattice%20Architecture%20Executive%20Summary.pdf)**: a high-level summary written for v1.7, not yet updated for v1.8.

---

## Core Architectural Pillars

---

## Core Architectural Pillars

- **Blind issuance (Z1 & Z2):** Accredited issuers check identity evidence once, delete the raw personal data, and blind-sign a BBS credential (BLS12-381) over the link secret $s$ and the device-key commitment $H(pk_{\text{dev}})$. The issuer never sees either value.
- **One pseudonym per service (Z3 & Z4):** Pseudonyms are computed as $\text{nym}_{RP} = \mathrm{H2C}(\text{"upas/v1"} \parallel \text{scope}_{RP})^{s}$. A $t$-of-$n$ Threshold-OPRF committee (RFC 9497) deduplicates enrollments, so each person gets at most one account per relying party without cross-service tracking.
- **Multiple devices & recovery (D-1):** Adding a device or recovering after loss keeps existing RP accounts. The wallet proves in zero knowledge ($\pi_{\text{link}}$) that it holds the same $s$ as the public commitment $C_0$. Backups of $(s, r_0)$ use threshold Shamir shares or HSM-sealed storage, and a rate-limited fallback with credential-age predicates covers loss without a backup.
- **Device-bound sessions:** At onboarding a zero-knowledge proof ($\pi_{\text{bridge}}$) shows possession of the device key without revealing it, and the RP registers a WebAuthn passkey bound to $\text{nym}_{RP}$. Sessions use Device Bound Session Credentials (DBSC): 5–10 minute cookies refreshed with a TPM 2.0 / Secure Enclave key, so stolen cookies stop working at the next refresh.
- **Private revocation:** Instead of bitstring status lists, which can link users, UPAS uses a pairing-based accumulator. Wallets fetch witnesses over Oblivious HTTP (RFC 9458), and RPs enforce a maximum witness age (one epoch).
- **Post-quantum roadmap:** The spec separates proof transcripts, which remain zero-knowledge, from stored pseudonyms and OPRF tags, which a quantum adversary could link later (harvest now, decrypt later). It defines a two-phase move to SHAKE-256 pseudonyms, a post-quantum OPRF, NIST PQC standards (FIPS 203/204/205) and lattice-based anonymous credentials.

---

## Status and Limitations

UPAS is an **architectural blueprint**, not a deployed system:

- There is no reference implementation yet, and proving time for the bridge proof ($\pi_{\text{bridge}}$) on mobile hardware has not been benchmarked.
- The composed design has not undergone formal security analysis or independent peer review.
- Out-of-band account rental, coercion, multiple citizenships and the catastrophic-loss fallback are bounded rather than eliminated. They are documented as residual risks in the threat matrix.
- §11 of the specification lists further open problems: Z3 key rotation, metadata in the public log, dependence on draft standards, and the cost of witness distribution.

Feedback, critique and review from the cryptography and identity community are very welcome. Please [open an issue](https://github.com/gecsemax/upas-architecture/issues).

---

## Changelog

- **v1.8 (2026-12-11)**
  - **Rename:** Lattice is now UPAS. Domain-separation tags changed to `upas-anchor/v1` and `upas/v1`, so tags derived under v1.7 are not compatible.
  - **Protocol:** Added the end-to-end protocol flow (§4.2). The WebAuthn registration challenge is derived from the onboarding challenge and $\text{nym}_{RP}$, and DBSC keys may only be registered on a passkey-authenticated session (§4.2, §5). Added revocation epochs and a witness freshness rule (§8).
  - **Editorial:** Added a status note (§1) and a list of open problems (§11). Rewrote the text for clarity.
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
@techreport{gecse2026upas,
  author      = {Gecse, Max},
  title       = {{UPAS: Unlinkable Personhood \& Authentication Stack, Architecture Specification (Version 1.8)}},
  institution = {Blackanalytica},
  year        = {2026},
  month       = dec,
  doi         = {10.5281/zenodo.25076322},
  url         = {https://doi.org/10.5281/zenodo.25076322}
}
```

---

## License

> Licensed under the MIT License. Copyright (c) 2026 Max Gecse. See the [LICENSE](./LICENSE) file for details.
