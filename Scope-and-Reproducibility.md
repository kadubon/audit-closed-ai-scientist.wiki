# Scope and Reproducibility

## Reproduce a run

For a released version, install the exact package version and record it with the output:

```bash
python -m pip install "audit-closed-ai-scientist==0.2.0"
audit-closed-ai-scientist run --profile standard --output results/experiment_results.json
```

For a source revision, install from the checkout and use the same command:

```bash
git clone https://github.com/kadubon/audit-closed-ai-scientist
cd audit-closed-ai-scientist
python -m pip install .
audit-closed-ai-scientist run --profile standard
python -m unittest discover -s tests -p "test_*.py"
```

The legacy `run_all_experiments.py` and `regenerate_figures.py` scripts remain available for source
workflows. The package CLI is the recommended portable interface.

## What is recorded

The run artifacts record:

- A seed registry.
- A sample-size manifest.
- The run profile and SHA-256 of its configuration.
- A SHA-256 manifest for core source files.
- Benchmark-result JSON and regenerable figures.

When using a custom configuration, preserve the exact configuration and bind its digest to the audit record. A setting should not merely be described in documentation; it must be fixed and recorded for each decision-bearing run.

## Paper-to-code scope

| Capability | Status |
| --- | --- |
| `Accept_t = f(Log_0:t)`, candidate commitment, fail-closed replay | Implemented and tested in benchmark form |
| Hash chain, Merkle checkpoint, and payload verification | Implemented and tested; independent anchoring remains an operational responsibility |
| Optional stopping, multiplicity, candidate shopping, and adversarial submissions | Evaluated in simulations |
| Hierarchical sentinels, drift localization, and certificate schema | Implemented and evaluated as benchmark abstractions |
| Complete physical-attestation lifecycle and hardware-in-the-loop sentinels | Not implemented |
| Complete root-memory-erosion transition controller | Not implemented |
| Full appendix-level cryptographic certificate verification | Not implemented |
| Byzantine multi-agent evidence aggregation | Not benchmarked in this repository |

This table is not a caveat to hide; it defines the scientific scope of the claims. Do not conflate a proposal in the paper with a capability that the repository implements and evaluates.

## Minimum requirements before production or laboratory use

1. Independently review the domain's measurement model and uncertainty analysis.
2. Pre-register or log candidate generation, data roles, stopping rules, and scores.
3. Anchor transparency-log checkpoints through independent witnesses and immutable storage.
4. Verify device identity, firmware, calibration, nonces, and signatures using an actual trust infrastructure.
5. Define operational quarantine, maintenance, and operator-escalation procedures for verification failures.
6. Treat external validity, ethics, regulation, and physical safety as gates distinct from statistical acceptance.

For the detailed paper-to-code mapping and residual risks, see [`docs/paper_alignment_audit.md`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/paper_alignment_audit.md) and [`docs/security_audit.md`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/security_audit.md).
