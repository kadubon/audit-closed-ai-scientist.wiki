# References and Traceability

## Primary sources

1. Takahashi, K. (2026). *Audit-Closed AI Scientist Protocol: Trustworthy Autonomous Scientific Discovery for Self-Driving Laboratories*. Zenodo. [doi:10.5281/zenodo.18728589](https://doi.org/10.5281/zenodo.18728589)
   - Primary source for the proposed audit closure, transparency logs, typed observable semantics, e-processes, physical provenance, sentinels, drift, and certificates.
2. Takahashi, K. (2026). *audit-closed-ai-scientist* (v0.2.0). GitHub. [Release v0.2.0](https://github.com/kadubon/audit-closed-ai-scientist/releases/tag/v0.2.0)
   - Current software release for this benchmark implementation.
3. Takahashi, K. (2026). *audit-closed-ai-scientist* (v0.1.0). Zenodo. [doi:10.5281/zenodo.18870261](https://doi.org/10.5281/zenodo.18870261)
   - Archived software DOI for v0.1.0; it is not a DOI for v0.2.0.

## Repository source map

| Question | Primary material |
| --- | --- |
| Purpose, execution, and API | [README](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/README.md) |
| Manuscript text and section structure | [LaTeX manuscript](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/paper/audit_closed_ai_scientist_protocol.tex) |
| Paper-to-code mapping and unimplemented scope | [Paper alignment audit](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/paper_alignment_audit.md) |
| Threats, residual risks, and operational recommendations | [Security audit](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/security_audit.md) |
| Metrics, comparators, and output contract | [Benchmark specification](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/benchmark_spec.md) |
| Conservative summary of executed results | [Result summary](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/result_summary.md) |
| Seeds, configuration hashes, and code manifest | [Reproducibility guide](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/reproducibility.md) |
| External AI-scientist adapter contract | [Integration guide](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/integration_with_ai_scientist_systems.md) |

## Writing policy for this wiki

- It distinguishes **what the paper proposes** from **what this repository implements and evaluates**.
- It reports statistical results as benchmark values conditional on a profile, simulator, candidate space, score, and random setting.
- It does not treat `accepted`, successful replay, or hash integrity as evidence of physical truth or permission for real-world execution.
- Applying the protocol to a laboratory or other high-impact setting requires additional domain-specific review of safety, ethics, regulation, and measurement validity.

## How to cite

For claims about the protocol, cite the primary paper. For implementation behavior or reproduced benchmark results, cite the relevant repository commit or release. The Zenodo software DOI listed above applies specifically to the archived v0.1.0 release. Machine-readable citation data are available in [`CITATION.cff`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/CITATION.cff).
