# Failure Modes and Controls

Autonomous research systems combine hypothesis generation, experiment selection, and statistical decisions adaptively. They therefore have more ways to fail than a one-time analysis. This benchmark asks not only whether a system is accurate, but also under which conditions it can make false acceptances.

| Failure mode | What goes wrong | Main benchmark control | Relevant implementation |
| --- | --- | --- | --- |
| Optional stopping / peeking | The agent monitors results until significance appears | Always-valid e-process | `simulations/optional_stopping.py` |
| Many hypotheses / p-hacking | The smallest p-value among many hypotheses is reported | Fixed candidate set and e-value-based control | `simulations/p_hacking_simulation.py` |
| Candidate shopping | Only successful experiment designs are retained | Pre-evaluation commitment and candidate-count threshold | `simulations/candidate_shopping.py` |
| Data-role leakage | The same data are reused for fitting, selection, and evaluation | Data-role partitions and digests | `audit_protocol/audit_closed_update.py` |
| Non-replayable decisions | Hidden trials or randomness affect acceptance | Public log and deterministic replay | `audit_protocol/transparency_log.py` |
| Tampering or unlogged candidates | Payloads, candidates, or alpha values are rewritten later | Hash chain, Merkle checkpoints, and fail-closed checks | `tests/test_security_audit_protocol.py` |
| Adversarial submissions or candidate spam | Fabricated data or many candidates manipulate selection | Integrity gate, commitment, and replay checks | `simulations/adversarial_agents.py` |
| Sentinel ambiguity | Sensor aging is confused with sentinel aging | Primary/secondary sentinel branches | `simulations/sentinel_hierarchy.py` |
| Global-quarantine paralysis | A local drift signal freezes every subgraph | Closed-testing-style localization | `simulations/drift_localization_simulation.py` |

## Why failing closed matters

If a missing audit record is treated as merely weak evidence, an attacker or fault can remove exactly the most unfavorable records. The core implementation therefore does not turn duplicate or missing candidates, uncommitted evaluations, Genesis-mismatched alpha values, or hash-chain failures into acceptable evidence. It treats them as invalid transcripts.

This is an availability trade-off. An overly strict conjunction of gates can block useful work. The protocol paper addresses the trade-off through two-tier acceptance, neutral treatment of non-critical witness failures, and local drift exemptions, but the repository evaluates these ideas only as limited benchmark abstractions.

## What remains outside the threat model of this code

The code alone does not resolve:

- Whether experimental records were correctly obtained from the physical world.
- An attacker able to rewrite both every log entry and every checkpoint artifact.
- Unmodeled confounding, measurement bias, or scientific validity outside the simulation distribution.
- Byzantine aggregation of evidence from many malicious agents.

These are not incidental omissions; they are additional assumptions needed for stronger claims. For physical boundaries and drift management, see [Physical Measurement and Drift Safeguards](Physical-and-Drift-Safeguards).
