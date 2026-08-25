# Decision Lifecycle

This page follows the steps of one epoch in `AuditClosedScientist.evaluate_epoch`. The implementation is in [`audit_protocol/audit_closed_update.py`](https://github.com/kadubon/audit-closed-ai-scientist/blob/main/audit_protocol/audit_closed_update.py).

## 1. Record Genesis

When `AuditClosedScientist` is initialized, it appends a `genesis` event with the total alpha, decay, e-process parameters, training fraction, and clipping bound. This event is the configuration reference for all later acceptance calculations.

## 2. Commit the candidate set before evaluation

The implementation records the epoch number, candidate names, candidate count, and data digest as a `candidate_commitment`. Candidate count is part of the later threshold calculation, so adding or removing candidates after seeing results breaks the transcript contract.

## 3. Evaluate candidates and retain transcripts

For every candidate, the implementation constructs a bounded increment stream and runs a grid-mixture e-test. The logged record includes:

- `final_e_value`: the final e-value
- `crossed_threshold` and `stopping_time`: whether and when the sequential threshold was crossed
- `mean_improvement` and `mean_increment`: score summaries
- `alpha_epoch` and `batch_threshold`: the auditable threshold information for that evaluation

An e-process can permit early stopping when its conditions hold. The required assumptions remain: bounded increments, the appropriate conditional-expectation condition under the null, and complete logging.

## 4. Recompute the decision from the public log

`acceptance_from_public_log` uses only the input log to:

1. Recompute every entry hash and verify the hash chain.
2. Read the Genesis parameters and reject mismatched caller-supplied values.
3. Confirm that exactly one commitment exists for the epoch.
4. Confirm that every committed candidate is evaluated exactly once.
5. Recompute the alpha schedule and `m / alpha_epoch`.
6. Compare the largest e-value with the multiplicity-adjusted threshold.

An incomplete transcript is not merely weak evidence. It is an invalid decision path and raises an error, preventing an audit-relevant omission from becoming favorable.

## 5. Append the decision

The recomputed result is logged as `epoch_decision`. It includes `accepted`, the winning candidate, its e-value, candidate and evaluation counts, `alpha_epoch`, and the threshold.

## 6. Replay

`replay_epoch` recomputes the decision from the log and compares it with the stored decision. Agreement means that the decision expressed by the log is reproducible. It does not establish that the experiment was physically correct or that the hypothesis is true.

## Auditor checklist

- [ ] The Genesis record and the profile/configuration hash are preserved.
- [ ] The candidate set was committed before evaluation.
- [ ] Each evaluation records a candidate ID, alpha, threshold, and e-value.
- [ ] The hash chain and checkpoints have been verified.
- [ ] The final decision can be replayed from the log.
- [ ] In production, checkpoints are anchored through an independent witness.

For the corresponding threat model, see [Failure Modes and Controls](Failure-Modes-and-Controls).
