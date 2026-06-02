# Deployment Rollback Rehearsal Audit-95 Contract

This repository defines the public-safe FEAT-162 source contract for moving
`RDY-DIM-006` from `8` to `9` through a second trusted deployment ceremony,
rollback rehearsal, emergency-change rehearsal, and artifact-to-runtime binding
evidence.

Generated deployment proof packages stay in the canonical public repository:

`https://github.com/Hushnetwork-social/Deployment-Proof-Packages`

This repository contains only source contracts and sanitized fixtures consumed by
the FEAT-162 promoter/checker.

## Files

| File | Purpose |
|------|---------|
| `schemas/deployment-rollback-rehearsal-source.schema.json` | Source contract consumed by the FEAT-162 promoter/checker. |
| `schemas/deployment-rollback-rehearsal-package-manifest.schema.json` | Generated public package manifest contract. |
| `examples/release-baseline/deployment-rollback-rehearsal-source.json` | Baseline example anchored to `RDY-REG-v0.1.7`, FEAT-132, FEAT-143, FEAT-144, FEAT-154, FEAT-156, and FEAT-161. |
| `examples/negative/deployment-rollback-rehearsal-negative-fixtures.json` | Public-safe negative fixture catalog for stale refs, missing proof, unsupported classifications, restricted material, and overclaim attempts. |

## Required Boundaries

- FEAT-162 must not replace FEAT-132 deployment proof package ownership.
- FEAT-162 must not mutate the canonical readiness register directly.
- FEAT-162 must not claim production rollout, public/state election readiness,
  certification, independent audit acceptance, or an `8 -> 10` score movement.
- Default validation must use deterministic rehearsal fixtures and must not
  require live deployment credentials.
- Optional live deployment evidence is restricted-only and must be referenced by
  id/hash, not by private payload.
- Public files must not include deployment credentials, provider account ids,
  private deployment settings, raw CI/CD logs, runbook internals, emergency
  payloads, non-public images, operator identities beyond public-safe roles,
  KMS/provider ids, voter data, or private local paths.

## Public-Safe Evidence Model

Public source catalogs may include:

- scenario id and category;
- accepted upstream evidence ids and public package refs;
- component proof ids, proof-set ids, catalog refs, branch refs, and hashes;
- public-safe result categories and result codes;
- public-safe lifecycle impact and residual risk ids;
- hash-only restricted evidence refs;
- no-restricted-material scan status and claim-boundary flags.

Restricted evidence remains outside this repository.
