# Implementation and Integration

## Repository map

| Location | Role |
| --- | --- |
| `audit_protocol/transparency_log.py` | Hash chain, Merkle checkpoints, and serialized-payload integrity checks |
| `audit_protocol/audit_closed_update.py` | Candidate commitment, sequential evaluation, public-log acceptance, and replay |
| `audit_protocol/e_process.py` / `sequential_tests.py` | E-processes and alpha spending |
| `audit_protocol/physical_sentinels.py` | Benchmark branches for a sentinel hierarchy |
| `audit_protocol/drift_localization.py` | Subgraph-local drift localization |
| `audit_protocol/certificate_schema.py` | Structural validation of minimal incorporation certificates |
| `simulations/` | Comparative experiments for each failure mode |
| `benchmarks/` | Integrated harness for baseline versus audit-closed comparisons |
| `tests/` | Fail-closed, tampering, and protocol-extension tests |

## Minimal integration pattern

You do not need to replace an external AI scientist's hypothesis generator. Instead, place its candidates and evaluations inside an auditable interface.

```python
from audit_protocol import AuditClosedScientist, AuditClosedConfig

scientist = AuditClosedScientist(
    AuditClosedConfig(total_alpha=0.05, alpha_decay=0.5),
    seed=42,
)

# The caller supplies candidates, x, and y.
decision = scientist.evaluate_epoch(
    epoch=0,
    candidates=candidates,
    x=x,
    y=y,
)
replay = scientist.replay_epoch(epoch=0)
assert replay["replay_matches"]
assert replay["log_integrity_ok"]
```

The candidate generator, laboratory simulator, and score can be replaced for a domain. Replacing them is not permission to remove the audit contract.

## Contracts to preserve during integration

1. Commit candidate identifiers and candidate count before evaluation.
2. Record all pseudorandom seeds and run configurations.
3. Keep fit, selection, and evaluation data roles separate.
4. State the score range and null hypothesis, and review the e-process assumptions.
5. Retain `alpha_epoch` and `batch_threshold` for every evaluation.
6. Do not turn replay or log-integrity failures into acceptance.
7. In production, anchor checkpoints through independent witnesses, signatures, and immutable storage.

## External benchmark API

The README documents `benchmarks.benchmark.evaluate(my_ai_scientist)`, which evaluates an external adapter in null and signal worlds. Its minimum result contract is:

```text
{"accepted": bool, "winner": str | None}
```

Recommended adapter inputs are `candidates`, `x`, `y`, `alpha`, `seed`, and `signal`. Returned false-discovery and replication metrics are conditional on the harness's data generation and evaluation rules. Before making domain-specific claims, redefine the data-generating process, score, candidate space, and operational threat model.

## Verify the implementation

```bash
python -m unittest discover -s tests -p "test_*.py"
```

In particular, `tests/test_security_audit_protocol.py` checks fail-closed behavior under payload, `prev_hash`, commitment, `alpha_epoch`, and entry-deletion tampering.
