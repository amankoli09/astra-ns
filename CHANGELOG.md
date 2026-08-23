# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [Phase 4]

### Added

- Per-address reputation tracking (fulfilled/late/breached counts) as issuer
- Reputation surfaces for counterparties after settlement outcomes

## [Phase 3]

### Added

- `dispute()` — raise a dispute within the 7-day window after attestation
- `resolve_dispute()` — arbitrator-only final resolution with re-dispute prevention

## [Phase 2]

### Added

- `attest()` — counterparty attestation of delivery / performance
- Attestation state transitions wired into the commitment lifecycle

## [Phase 1]

### Added

- Core commitment create/fund/cancel lifecycle (`commitments`)
- Baseline types and error paths for on-chain commitments
