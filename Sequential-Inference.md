# Sequential Inference and E-values

## Why ordinary p-values are not enough here

A p-value has a clear interpretation in a fixed design with a fixed analysis time. An autonomous agent can instead inspect results after every additional observation and stop when `p < alpha`. This optional stopping increases false positives when a fixed-horizon p-value is repeatedly inspected without adjustment.

The repository's optional-stopping simulation compares peeking p-values, fixed-horizon p-values, and sequential e-values. Its values are benchmark results for specified random seeds, models, and sample sizes, not measurements that apply automatically to every scientific domain.

## Intuition for e-values

An e-value is a nonnegative evidence quantity constructed so that its expectation is controlled under the null. When a sequential e-process `E_t` is valid, a boundary of the following form applies, including at data-dependent stopping times:

```text
P_null(sup_t E_t >= 1 / alpha) <= alpha
```

The implementation uses a grid-mixture e-process based on bounded improvement increments. Conceptually, it forms product processes at several betting strengths `lambda_j` and mixes them with fixed nonnegative weights `pi_j`:

```text
E_n^(lambda_j) = product_i (1 + lambda_j X_i)
E_n = sum_j pi_j E_n^(lambda_j)
```

Here, `X_i` is an increment normalized using a declared bound and null margin. The implementation records the clipping bound in Genesis.

## Multiple candidates and alpha spending

For `m` candidates in the same epoch, the per-candidate acceptance threshold is:

```text
e_j >= m / alpha_epoch
```

This makes the number of candidates part of the decision rule, rather than allowing a system to increase its search volume and report only its best result. Across epochs, `AlphaSpendingSchedule` allocates the error budget geometrically:

```text
alpha_t = alpha_total * (1 - decay) * decay^t
```

The allocations sum to no more than `alpha_total`. The default `total_alpha=0.05` and `alpha_decay=0.5` are implementation defaults, not universal choices. If they change, they must be fixed in Genesis and remain auditable with the decision.

## Conditions required for validity

E-values are not a general safety mechanism. At minimum, validity depends on:

- A defensible construction of the increment's boundedness and conditional expectation under the null.
- Complete records of candidate sets, data roles, stopping, and evaluation transcripts.
- Scientific and measurement validity of the score and simulator for the intended domain.
- For physical data, independent measurement, calibration, and uncertainty work in addition to digital provenance.

Crossing an e-value threshold is therefore protocol-level evidence under declared statistical assumptions. It is not an automatic proof of truth or causality.

## Related simulations

- `simulations/optional_stopping.py`: compares calibration under peeking.
- `simulations/p_hacking_simulation.py`: compares min-p selection across many hypotheses.
- `simulations/candidate_shopping.py`: compares selection across experiment designs.
- `simulations/power_curve.py`: compares behavior across effect sizes.

See [Benchmarks and Results](Benchmarks-and-Results) for how to interpret the reported values.
