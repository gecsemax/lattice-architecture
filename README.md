# Lattice Architecture

**Status:** Public Executive Summary  
**Author:** Max Gecse  
**Date:** December 5, 2026  
**License:** Open Standard Proposal (See LICENSE for details)

## Overview
Lattice is a decentralized, privacy-preserving authentication and session security architecture designed to resolve the tension between user privacy and platform security. It enables individuals to prove eligibility and unique personhood across independent services without revealing personally identifiable information (PII) or creating cross-service correlation trails.

## Key Features
- **Sybil Resistance:** Prevents fake accounts via privacy-preserving deduplication without central tracking.
- **Unlinkable Pseudonyms:** Users derive isolated, domain-specific aliases (`nym`) from a single hardware-protected root secret.
- **Hardware-Bound Sessions:** Authentication relies on phishing-resistant passkeys (WebAuthn/FIDO2) and Device Bound Session Credentials (DBSC), anchored to TPM/Secure Enclave.
- **EU Compliance:** Fully aligned with **eIDAS 2.0**, **GDPR**, and the **European Digital Identity Wallet (EUDIW)** framework.
- **Quantum Readiness:** Crypto-agile design with a phased migration path to Post-Quantum Cryptography (PQC).

## Architecture Pillars
1. **Local-First Identity Sovereignty:** Sensitive attributes remain in the user's encrypted wallet.
2. **Zero-Knowledge Proofs:** Services receive only cryptographic proofs of eligibility (e.g., age > 18), not underlying data.
3. **Hardware-Bound Integrity:** Session tokens expire quickly and cannot be replayed from unauthorized endpoints.

## Documentation
- [Lattice: Public Architecture Abstract & Whitepaper Summary](./Lattice_ID_Executive_Summary.pdf)

## Contact
For technical licensing, advisory, or full specification access:
- **Email:** contact@blackanalytica.com
- **Web:** https://blackanalytica.com

## Disclaimer
This repository contains a high-level conceptual abstract. Detailed cryptographic constructions, protocol state machines, and proprietary implementation specifications remain the intellectual property of the author.
