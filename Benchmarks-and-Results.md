# Benchmarks and Results

## What is compared

The integrated benchmark compares a naive pipeline that adaptively searches and reports candidates that appear significant with an audit-closed pipeline using candidate commitments, e-values, alpha accounting, and replay checks.

Its principal metrics are:

- False discovery rate (FDR) in a null world.
- Replication success among accepted positive-signal claims.
- Deviation from nominal alpha under optional stopping.
- False acceptance and detection under adversarial submissions and tampering.
- The false-recalibration/freeze trade-off in a sentinel hierarchy.
- Uptime of unaffected subgraphs under drift localization.
- Tamper detection for the minimal certificate schema.

Where applicable, Monte Carlo rates include Wilson confidence intervals. The source of truth is `results/experiment_results.json`.

## Representative values from the standard profile

The table below reports the values in the repository's `result_summary.md` for the standard run. They are results for the stated simulator, seed, profile, and scoring rules, not general performance guarantees.

| Scenario | Naive / baseline | Audit-closed / comparator | Interpretation limit |
| --- | ---: | ---: | --- |
| Many hypotheses, 1000-hypothesis null FDR | naive min-p: 1.000 | Bonferroni: 0.050 | Demonstrates the vulnerability of min-p selection to search volume |
| Candidate shopping, 50-design null FPR | naive: 0.717 | e-process: 0.000 | Comparison within a simulation containing commitments and the stated threshold design |
| Optional stopping, 400-look null FPR | peeking p: 0.339 | sequential e: 0.0367 | Repeated peeking at a fixed-horizon p-value is not calibrated |
| Integrated null-world FDR | baseline: 0.653 (95% CI 0.599-0.703) | audit-closed: 0.000 (95% CI upper bound 0.0119) | Budget-matched comparison in the bundled harness |
| Replication success in signal world | baseline: 0.722 | audit-closed: 0.809 | Conditional on accepted positive-signal discoveries |
| Adversarial pressure, 100 malicious candidates | false acceptance: 1.000 | false acceptance: 0.002 | Result for the defined adversarial model |
| Hierarchical sentinel false sensor-recalibration rate | single: 0.145 | hierarchical: 0.000 | The hierarchical freeze rate is 0.288, illustrating an availability trade-off |
| Drift-localization uptime for unaffected subgraphs | global freeze: 0.000 | localized exemption: 1.000 | Affected-subgraph detection rate is 0.863 |

## How to read the results correctly

### A value of 0.000 does not mean impossibility

It means no such event was observed in a finite Monte Carlo run. Check the confidence interval, number of trials, generating distribution, and seed. The integrated null-world result, for example, reports a 95% upper confidence bound alongside its point estimate.

### Improvement over a baseline does not justify a real-world update

The comparison is conditional on the bundled generation process, candidate class, score, attack model, and computational budget. A real lab or observational study also needs measurement integrity, confounding analysis, and external-validity work.

### Availability and safety are different axes

In the sentinel example, the hierarchy reduces erroneous sensor recalibration but makes more freeze or maintenance decisions. A safer protocol does not necessarily accept the most updates.

## Regenerate figures

```bash
python regenerate_figures.py \
  --input results/experiment_results.json \
  --output-dir figures
```

For the output contract and the external harness, see [`docs/benchmark_spec.md`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/docs/benchmark_spec.md).
