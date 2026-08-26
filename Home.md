# Audit-Closed AI Scientist

**A benchmark and protocol for making the scientific-update decisions of autonomous research systems inspectable after the fact.**

The central idea is to restrict an acceptance decision to a deterministic function of a public log, rather than to an AI system's hidden internal state.

```text
Accept_t = f(Log_0:t)
```

Here, `Log_0:t` is the transparency-log prefix through time `t`, and `f` is a rule that any verifier can replay. This constraint is intended to keep post-hoc candidate selection, undisclosed stopping rules, and unlogged data transformations out of the acceptance path.

## What this project is - and is not

| This project addresses | This project does not establish |
| --- | --- |
| A benchmark for statistical validity, replayability, and tamper detection under adaptive search | That an AI system automatically discovers true scientific laws |
| Sequential e-values, pre-evaluation candidate commitments, and fail-closed decisions | A production self-driving-lab platform with a complete physical trust chain |
| **Benchmark abstractions** of sentinel hierarchies, drift localization, and certificate validation | A complete implementation of every physical and multi-agent layer proposed in the paper |

The paper proposes a broader governance protocol for autonomous science. This repository implements the parts that can be benchmarked for sequential inference, audit closure, tamper resistance, and reproducibility. Always consult [Scope and Reproducibility](Scope-and-Reproducibility) before extending the results beyond that implementation scope.

## Suggested reading order

1. [Getting Started](Getting-Started) - Install from PyPI, run the benchmark, and read its outputs.
2. [Core Model](Core-Model) - Separate logs, commitments, evidence, and acceptance decisions.
3. [Decision Lifecycle](Decision-Lifecycle) - Follow the logged events in one evaluation epoch.
4. [Sequential Inference and E-values](Sequential-Inference) - See how optional stopping and many candidates are controlled.
5. [Failure Modes and Controls](Failure-Modes-and-Controls) - See what the benchmark stress-tests.

## One epoch at a glance

```text
Genesis: fix the configuration
        |
Commit the candidate set
        |
Separate data roles and evaluate candidates
        |
Append e-values, thresholds, and evaluation records to the log
        |
Fail closed on incomplete or inconsistent transcripts
        |
Recompute Accept_t = f(Log_0:t)
        |
Accepted or not accepted, with a replayable audit trail
```

This flow does not decide that a hypothesis is true. It makes explicit which update is permitted under declared assumptions, data roles, candidate sets, and statistical thresholds.

## Entry points by audience

- Installing and running the released package: [Getting Started](Getting-Started)
- Building autonomous research agents: [Implementation and Integration](Implementation-and-Integration)
- Reviewing the statistical rationale: [Sequential Inference and E-values](Sequential-Inference)
- Reviewing self-driving-lab safety boundaries: [Physical Measurement and Drift Safeguards](Physical-and-Drift-Safeguards)
- Reading benchmark numbers: [Benchmarks and Results](Benchmarks-and-Results)
- Looking up a term: [Glossary](Glossary)

## Evidence base

This wiki is based on the primary protocol paper and on the public implementation, tests, and reproducibility artifacts. Each page distinguishes the theory proposed in the paper from the functionality implemented in this repository. See [References and Traceability](References) for the source map.
