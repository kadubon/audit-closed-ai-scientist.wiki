# Core Model

## What audit closure means

In the protocol paper, an update rule is audit-closed when acceptance at time `t` can be determined solely from the public log prefix:

```text
Accept_t = f(Log_0:t)
```

The function `f` is deterministic. Given the same log, Genesis configuration, and rule, an independent verifier must be able to recompute the same `accepted` value, winning candidate, and threshold.

This condition does not automatically establish that the information in the log is true. It establishes that the acceptance rule does not depend on unrecorded information, and that changes or omissions in the record can be detected and treated as failures.

## Components

### Genesis

Genesis fixes the configuration at the beginning of a run. In this implementation, it records the total significance budget, alpha-spending decay, e-process mixture parameters, training split, and clipping bound. A caller cannot later supply a more favorable `alpha` without violating the recorded configuration.

### Transparency log

[`TransparencyLog`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/audit_protocol/transparency_log.py) links events with a hash chain and produces Merkle-root checkpoints. Each entry includes its predecessor hash and canonical JSON material, so changing a payload, ordering, or predecessor hash breaks integrity verification.

A local hash chain is not sufficient if an attacker can rewrite both the log and every checkpoint. Production use requires anchoring checkpoints in independent witness channels, signed releases, or immutable external storage.

### Candidate commitment

`candidate_commitment` records the candidate identifiers before outcomes are consumed. Without this step, candidate shopping and the true multiplicity of the search remain hidden.

### Separation of data roles

The paper separates data for fitting, evaluation, conservative acceptance, progress, novelty, and garbling. The purpose is to prevent evidence leakage from repeatedly reusing data for model fitting, candidate selection, and final evaluation. The core benchmark represents this principle through committed candidates, evaluation streams, and logged data digests.

### E-values and the acceptance rule

The implementation computes a sequential e-value for each candidate. For `m` candidates in an epoch and an epoch-level alpha allocation `alpha_epoch`, its core rule is:

```text
accept iff max_e_value >= m / alpha_epoch
```

Making the candidate count explicit is intended to provide dependence-robust familywise control within the batch. The conditions and limitations are discussed in [Sequential Inference and E-values](Sequential-Inference).

## Fail closed and fail soft

Critical audit failures prioritize preventing false acceptance over availability. The core implementation fails closed, for example, when:

- Genesis is missing or the hash chain is invalid.
- A candidate commitment is absent, duplicated, or contains duplicate names.
- An evaluation names an uncommitted candidate, is duplicated, or is missing.
- `alpha_epoch` or `batch_threshold` does not match the value recomputed from Genesis.

The paper also describes a fail-soft approach for non-critical witness failures: they may be recorded as neutral evidence contributions, but they must never increase the chance of acceptance.

## Next step

For the event order and replay process, continue to [Decision Lifecycle](Decision-Lifecycle).
