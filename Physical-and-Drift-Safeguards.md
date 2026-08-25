# Physical Measurement and Drift Safeguards

## The paper's position

The protocol paper explicitly states that a digitally signed record does not prove physical truth. Attestation can bind device identity, firmware, calibration, protocol, nonce, payload digest, and a signature into **digital provenance**, but it does not by itself prove that a sensor measured the correct physical quantity.

The paper therefore proposes multi-sensor physical-coherence witnesses, primary and secondary sentinels, auditable calibration transitions, drift modes, and exogenous-only root-memory decay.

## What this repository implements

### Hierarchical sentinel branches

[`evaluate_hierarchical_sentinels`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/audit_protocol/physical_sentinels.py) takes a spoof score, primary and secondary sentinel health scores, a sensor residual, and a discrepancy between sentinels. It returns a benchmark-level audit branch:

- `spoofing`: reject and escalate; do not recalibrate the sensor.
- `sentinel_maintenance`: when the primary sentinel is unhealthy, freeze sensor recalibration and enter maintenance.
- `aging`: only when the primary is healthy and sensor-side drift is indicated, allow recalibration as a candidate action.
- `quarantine_review`: when sensor and sentinel signals are mixed, collect a disjoint holdout and retest.
- `healthy`: make no calibration change.

The point is to avoid inferring from a single signal whether the sensor or its reference has degraded. The scores and thresholds in this code are simulation contracts, not calibration standards for a real laboratory.

### Drift localization

[`localize_drift_mode`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/audit_protocol/drift_localization.py) first enters drift mode when the global e-value reaches `1 / alpha_drift`. It then applies closed-testing-style reasoning to local e-values for subgraphs:

- A subgraph whose no-drift hypothesis is rejected becomes a quarantine target.
- A subgraph not rejected becomes an exemption candidate.
- For small systems, the code enumerates intersection hypotheses for closed testing; for larger systems, it uses a dependence-robust Bonferroni fallback.

The goal is to avoid stopping unaffected components merely because a global alarm has fired. Detection power and false-isolation behavior still depend on how the local e-values and measurement model are constructed.

### Minimal certificate schema

[`certificate_schema.py`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/audit_protocol/certificate_schema.py) structurally validates a minimal incorporation certificate containing Genesis, candidate-set, interface, provenance, data-digest, coherence, safety, integrity, physical, progress, drift, and novelty-gate fields.

It is a schema-level validation corresponding to concepts in the appendix. It does not replace signature verification, hardware custody, or a complete challenge-nonce lifecycle.

## Important parts that are not implemented here

This repository is not an operational physical protocol. It does not fully implement:

- A device-attestation nonce and signature lifecycle in the field.
- Hardware-in-the-loop operation of primary and secondary sentinels.
- A complete root-memory-erosion transition controller using `m_ext` and `kappa_t`.
- The full cryptographic verification stack for appendix-level certificates.
- Byzantine multi-agent evidence aggregation experiments.

The distinction is essential when reading the results. A simulation result for a branch rule is not a safety demonstration for arbitrary physical equipment.
