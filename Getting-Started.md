# Getting Started

## In one sentence

`audit-closed-ai-scientist` is a Python benchmark for testing whether an AI-scientist pipeline remains statistically reliable and externally replayable when it adaptively searches over hypotheses and experiments.

It is not primarily a system for building a stronger hypothesis generator. Its focus is whether the decision process stays inspectable when an agent can try many candidates, stop when a result looks significant, or report only favorable outcomes.

## Install from PyPI

The simplest path is the published Python package. It works on Windows, macOS, and Linux with Python
3.10 or later. No Git checkout, conda environment, or API key is required for the synthetic benchmark.

```bash
python -m pip install --upgrade audit-closed-ai-scientist
```

Start with a small integrated run:

```bash
audit-closed-ai-scientist benchmark --runs 20 --output results/benchmark.json
```

This confirms that the installation works, but 20 trials are too few for a meaningful comparison of
systems. For a declared integrated run, use the documented default size and seed:

```bash
audit-closed-ai-scientist benchmark --runs 320 --seed 2030 --output results/benchmark.json
```

To run every bundled simulation, use a profile:

```bash
audit-closed-ai-scientist run --profile quick --output results/experiment_results.json
audit-closed-ai-scientist run --profile standard --output results/experiment_results.json
```

`quick` is a practical local reproduction profile. `standard` is the larger reference configuration.
Both commands write JSON output, and `run` also writes figures to `figures/`. Keep the artifact together
with the command, package version, seed, profile, and external-agent revision used to create it.

## Run from source

Use a source checkout only when you need to change the implementation or inspect an exact repository
revision:

```bash
git clone https://github.com/kadubon/audit-closed-ai-scientist
cd audit-closed-ai-scientist
python -m pip install .
audit-closed-ai-scientist run --profile quick
```

`python -m unittest discover -s tests -p "test_*.py"` runs the test suite. See
[Scope and Reproducibility](Scope-and-Reproducibility) for the output contract and scope limits.

## Three questions to ask of every result

1. **Was the candidate set fixed before outcomes were evaluated?**
   If not, an agent can retain only favorable candidates. Audit closure records `candidate_commitment` first.
2. **Is the stopping rule valid for sequential monitoring?**
   Repeatedly inspecting an ordinary fixed-horizon p-value increases false positives. This benchmark uses always-valid e-processes.
3. **Can the decision be recomputed from the log?**
   The log-integrity checks and `replay_epoch` test whether `accepted` depends on hidden memory, private trials, or unlogged randomness.

## A necessary distinction

| Term | Meaning here |
| --- | --- |
| Candidate | A hypothesis, model, or experimental design not yet accepted |
| Evidence | Recorded statistics and e-values used to evaluate a candidate |
| Acceptance | A protocol-level decision that passes a declared rule |
| Truth | Whether a hypothesis is correct in the world; it does not follow directly from acceptance |

This project makes the third row more rigorous. Therefore, `accepted=True` does not mean physical truth, guaranteed replication, or unrestricted permission to execute an experiment.

## Continue with

- The components of the model: [Core Model](Core-Model)
- The concrete event sequence: [Decision Lifecycle](Decision-Lifecycle)
- The statistical rationale: [Sequential Inference and E-values](Sequential-Inference)
