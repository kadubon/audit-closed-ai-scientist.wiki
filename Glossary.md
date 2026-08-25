# Glossary

| Term | Meaning in this wiki |
| --- | --- |
| AI scientist | A system that automates some or all of hypothesis generation, experiment selection, evaluation, and reporting. The name does not presume truthfulness. |
| Audit-closed | A property of an update rule whose acceptance decision is a deterministic function of a public log prefix. |
| Transparency log | An append-only sequence of auditor-readable events. This implementation uses a hash chain and Merkle checkpoints. |
| Genesis | The initial commitment that fixes parameters such as alpha, decay, score bounds, and related configuration. |
| Candidate commitment | An event recording the candidate identifiers before evaluation, making candidate shopping detectable. |
| Transcript | The records supporting a decision, including candidates, evaluations, alpha, thresholds, and the result. |
| Replay | Recomputing a decision from a stored transcript. It is reproducibility of a decision path, not reproducibility of physical truth. |
| Fail closed | Rejecting or treating a decision as invalid when required checks fail or are missing. |
| Fail soft | Recording a non-critical failure as neutral evidence without allowing it to strengthen acceptance. |
| E-value | A nonnegative evidence quantity whose expectation is controlled under the null; one value of an e-process. |
| E-process | A sequential process of e-values that can remain valid under optional stopping when its assumptions hold. |
| Optional stopping | Choosing when to stop data collection or analysis after inspecting interim results. |
| Alpha spending | Allocating a total error budget across epochs. This implementation uses a geometric schedule. |
| Multiplicity | The increase in false-positive opportunities from trying many hypotheses, candidates, or designs. |
| Data-role leakage | Inappropriate reuse of data across fitting, selection, and evaluation roles. |
| Checkpoint | An integrity record summarizing a log state; this implementation includes a Merkle root. |
| Sentinel | A reference path or instrument used to monitor the health of physical measurement and calibration. |
| Drift localization | A procedure that localizes a global change signal to affected subgraphs. |
| Incorporation certificate | An audit record that bundles inputs, provenance, data roles, and gates for an update. |
| Benchmark abstraction | A simulator or contract that makes a paper concept measurable without constituting a full production physical system. |
