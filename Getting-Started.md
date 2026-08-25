# Getting Started

## In one sentence

`audit-closed-ai-scientist` is a Python benchmark for testing whether an AI-scientist pipeline remains statistically reliable and externally replayable when it adaptively searches over hypotheses and experiments.

It is not primarily a system for building a stronger hypothesis generator. Its focus is whether the decision process stays inspectable when an agent can try many candidates, stop when a result looks significant, or report only favorable outcomes.

## Run the benchmark

After cloning the repository, use `quick` for a short smoke check and `standard` for the reporting-oriented run.

```bash
git clone https://github.com/kadubon/audit-closed-ai-scientist
cd audit-closed-ai-scientist
python -m pip install -r requirements.txt
python run_all_experiments.py --profile quick
```

For the standard profile:

```bash
python run_all_experiments.py --profile standard
```

The primary output is `results/experiment_results.json`. `result_summary.md` provides a conservative summary, `regenerate_figures.py` regenerates figures, and `python -m unittest discover -s tests -p "test_*.py"` runs the test suite. See [Scope and Reproducibility](Scope-and-Reproducibility) for details.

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
