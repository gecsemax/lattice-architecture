# UPAS: Unlinkable Personhood & Authentication Stack

[![IETF Draft](https://img.shields.io/badge/IETF-draft--gecse--upas--architecture--00-blue.svg)](https://datatracker.ietf.org/doc/draft-gecse-upas-architecture/)
[![Version](https://img.shields.io/badge/version-v1.9%20review%20draft-informational.svg)](#changelog)
[![Zenodo](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25076322-blue.svg)](https://doi.org/10.5281/zenodo.25076322)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--3294--1119-A6CE39.svg)](https://orcid.org/0009-0008-3294-1119)
[![Author](https://img.shields.io/badge/Author-Max%20Gecse%20%7C%20Blackanalytica-black.svg)](https://blackanalytica.com)

**Author:** Max Gecse, Principal Cybersecurity Architect (https://blackanalytica.com)  
**IETF & Specification Inquiries:** `ietf@blackanalytica.com`  
**Latest version:** v1.9 (review draft, December 2026)  
**IETF Internet-Draft:** `draft-gecse-upas-architecture-00` (Individual Submission, 2026-12-11; `https://datatracker.ietf.org/doc/draft-gecse-upas-architecture/`)  
**Previous versions:** v1.8 (archived at `10.5281/zenodo.25076322`) · v1.7, published as *Lattice* (archived at `10.5281/zenodo.24983020`)  
**ORCID:** `0009-0008-3294-1119`

> **Naming note:** Up to `v1.7`, this project was called *Lattice*. It was renamed to **UPAS** to avoid confusion with post-quantum lattice-based cryptography (ML-KEM, ML-DSA, SLH-DSA, LaBRADOR), which appears only in the §10 migration roadmap. Old links to `gecsemax/lattice-architecture` redirect here.

## Overview

Most identity systems force users to choose between privacy and security. Centralized identity providers can track users across services and are single points of failure. Fully anonymous systems, on the other hand, remain exposed to Sybil farms, credential stuffing, and session hijacking.

UPAS separates one-time personhood deduplication from day-to-day authentication at individual services. Each user holds a hardware-sealed link secret `s` (`K_wrap` in a TPM 2.0 or Secure Enclave) and a P-256 device key pair `(sk_dev, pk_dev)` whose coordinates are carried as four 128-bit limbs. From `s`, the wallet derives an origin-scoped pseudonym `nym_RP` for each relying party (RP). Each RP sees the same pseudonym across visits—supporting one account per credential per service—while distinct RPs cannot link pseudonyms across origins under the stated assumptions.

## Repository Contents

- **UPAS Architecture Specification (v1.9 review draft):** Covers trust zones (`Z1`–`Z5`), `upas-profile-1`, issuance and Threshold-OPRF deduplication, `nym_RP` and the circuit-free device-binding proof (`π_bridge`), the end-to-end flow, WebAuthn and DBSC sessions, security goals (`I-1`–`I-6`), threat model and residual risks, revocation epochs, infrastructure hardening, post-quantum migration, and open problems.
- **IETF Internet-Draft (`draft-gecse-upas-architecture-00`):** Individual submission snapshot published on 2026-12-11 as the IETF baseline alongside ongoing working revisions in this repository.
- **Earlier versions (`archive/`):** `v1.8` and `v1.7` (*Lattice*) kept for reference.

## Core Architectural Pillars

- **Blind issuance (`Z1` & `Z2`):** Accredited issuers verify government identity evidence once (such as an ICAO 9303 eMRTD or an EUDI PID) plus liveness, query `Z3` for a deduplication tag, blind-sign a BBS credential (BLS12-381) over committed values (`s` and the four 128-bit limbs of `pk_dev`), and delete raw identity data after issuance.
- **One account per service (`Z3` & `Z4`):** Pseudonyms are derived as `nym_RP = s · H2C("upas/v1" || scope_RP)`. A `t`-of-`n` Threshold-OPRF committee (RFC 9497) deduplicates enrollments over identity anchors via an append-only log (`Z5`), giving at most one live credential per anchor outside explicit reset or multi-nationality rules.
- **Recovery and re-issuance (`D-1` & reset):** Adding a device or recovering with a `D-1` backup (`(s, r_0)` via Shamir shares or an HSM-backed, rate-limited store) preserves `s` and existing `nym_RP` values using a linking proof (`π_link`). Unbacked device loss is handled via a rate-limited `catastrophic_reset` (at most once per 12 months per anchor, logged publicly, with prior credentials revoked and minimum credential-age predicates at RPs).
- **Hardware-bound sessions:** At onboarding and step-up, the wallet produces a device-binding proof (`π_bridge`, following `draft-cllz-cfrg-ecdsa-pop-00` with a companion Tom curve and Sigma proofs) without revealing `pk_dev`, and the RP registers a WebAuthn passkey bound to `nym_RP`. Subsequent sessions use Device Bound Session Credentials (DBSC, 5–10 minute cookie refresh intervals) and DPoP (RFC 9449) tokens.
- **Private revocation:** Instead of static bitstring status lists that can act as cross-RP correlation identifiers, UPAS uses a dynamic accumulator published in epochs by `Z5`. Wallets fetch witness updates over Oblivious HTTP (RFC 9458) and RPs enforce a freshness rule (e.g. `witness_epoch ≥ current_epoch - 1`).
- **Post-quantum roadmap:** The specification separates statistical zero-knowledge proof transcripts from long-term discrete-log identifiers (`nym_RP` and `T`) exposed to harvest-now, decrypt-later attacks, defining a two-phase transition toward NIST PQC standards (FIPS 203/204/205), `SHAKE-256(s || scope_RP)` pseudonyms, post-quantum OPRF, and lattice-based anonymous credentials.

## Status and Limitations

UPAS v1.9 is a review draft and an open architectural blueprint, not a deployed system or a formal security proof of the composed protocol:

- Several building blocks (`BBS`, `Blind BBS`, `Modular BBS`, `ECDSA PoP`, `Sigma protocols`, `Fiat-Shamir`, `Digital Credentials API`, `DBSC`) are still evolving drafts.
- §11 documents open problems, including blind-issuance P-256 curve-point and range validity proofs over 128-bit limbs, formal composition of `π_bridge` with `nym_RP` and `π_link`, zero-knowledge hardware key attestation, `Z3` key rotation, multi-nationality deduplication, public log batch metadata, witness update sizing, `Z2` issuer accreditation, `Z3`/OHTTP operational independence and funding, and recovery UX.
- Out-of-band account rental, coercion, multiple citizenships, endpoint OS compromise, and reset/renewal edge cases are bounded rather than eliminated and tracked in §6–§7.

Feedback, critique, and review from the cryptography and identity community are welcome. Please open an issue or write to `ietf@blackanalytica.com`.

## Changelog

- **v1.9 (December 2026, review draft):** Device binding updated to `draft-cllz-cfrg-ecdsa-pop-00` with four 128-bit device-key limbs and a circuit-free Sigma-protocol proof over a companion Tom curve; removed the incorrect v1.8 Longfellow ZK ECDSA circuit reference; added pinned `upas-profile-1`, EUDI Wallet comparison (§1.1), honest-secure-element assumption (§6), and updated open problems (§11).
- **v1.8 (2026-12-11):** Renamed from *Lattice* to *UPAS*; updated domain-separation tags to `upas-anchor/v1` and `upas/v1`; added end-to-end flow (§4.2), passkey-bound DBSC registration rules, and revocation epochs/freshness (§8).
- **v1.7 (2026-12-08):** Consolidated intermediate revisions (`v1.1`–`v1.6`), added `D-1` `(s, r_0)` backups and `π_link`, refined post-quantum HNDL analysis (§10.1), and updated references.
- **v1.0 (2026-12-04):** Initial public release and Zenodo archival deposit.

## Citation

For the archived v1.8 release:

```bibtex
@techreport{gecse2026upas_v1_8,
  author      = {Gecse, Max},
  title       = {{UPAS: Unlinkable Personhood \& Authentication Stack, Architecture Specification (Version 1.8)}},
  institution = {Blackanalytica},
  year        = {2026},
  month       = dec,
  doi         = {10.5281/zenodo.25076322},
  url         = {[https://doi.org/10.5281/zenodo.25076322](https://doi.org/10.5281/zenodo.25076322)}
}
