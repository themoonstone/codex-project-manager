# Choose effort for the next task

Recommend only. Use [actions.md](actions.md) for any requested change or dispatch. A recommendation, even for Ultra, does not launch agents, create chats or authorize work.

## Establish the baseline

For each relevant chat, compare three separate values for **model, reasoning effort and speed**.

- **Daily baseline** comes from the user's stated preference or an agreed role profile. Keep it unknown if unavailable. Suggest a role baseline separately when useful.
- **Observed** comes from the most recent readback. Label its scope and any unavailable fields. A previous turn does not establish a persistent default.
- **Proposed** applies to the named task or phase. Respect user locks on each field and the user's time, quality and spending limits. Prefer keeping the current model and speed when only effort needs adjustment.

Check options on the destination host, including which efforts and speeds the selected model accepts. If they cannot be verified, suggest a capability level and give manual guidance. Avoid hard-coded model catalogs, fixed rates and universal savings claims.

## Decide before dispatch and when blocked

Check input readiness and duplication first. Then choose one main recommendation per task: keep, raise, lower, or gather evidence first. Explain the decision it can improve. Do not retune an entire project because of one hard task.

| Situation | Recommendation | Reassess when |
|---|---|---|
| Missing logs, target hardware, baseline, permissions or version identity | Identify the smallest missing input, owner and stop point. Defer the affected judgment | That input is available |
| Another worker or subagent covers the same question and revision | Reuse the result or await that owner. Narrow any new review to an uncovered risk | The evidence changes or conflicts |
| Routine extraction, inventory, report formatting | Consider a lighter available model or lower effort | Records disagree or the task needs interpretation |
| Coordination, well-defined implementation or routine analysis | General-purpose model, medium effort where supported | Important cross-module tradeoffs emerge |
| High-impact diagnosis with usable evidence, protocol review, experiment design | Prefer a capable reasoning model and high effort. Consider extra high for difficult multi-step checks | The decision is resolved, the next work becomes mechanical or evidence runs out |
| One tightly coupled, exceptionally hard reasoning chain | Consider Max if supported. Name the particular inference that needs deeper work | A decisive explanation or a missing observation emerges |
| Several independent, substantial investigations whose synthesis may change a decision | Consider Ultra only if the benefit justifies extra work. List non-overlapping inputs, questions, outputs and the integration owner | The agreed comparison and acceptance checks are delivered, or parallel work stops adding value |

Example: one deadlock trace with a single ordering dependency favors depth. Separate traces, an interface contract and an independently implemented simulator can justify parallel review when an owner will reconcile their differences. If existing chats already did those checks, start from their evidence. High risk alone is insufficient for Ultra.

When progress stalls, distinguish an input gap from a reasoning gap. Repeated attempts alone do not justify a higher setting. Name what new analysis could change the decision. If nothing useful remains within budget, stop and report the constraint.

## Communicate the tradeoff

Use a compact row per task: **target and phase | baseline | observed | proposal | reason and cost direction | stop condition and recovery**. Include a keep-current option when viable. If the user asks only for advice, finish here.

For budget-sensitive work, favor reused evidence, standard speed and the lowest sufficient effort. Default to balancing risk and cost. For quality-sensitive decisions, consider targeted independent review. Speed controls latency separately from reasoning. Only recommend acceleration for a stated time constraint with a supported option. Flag possible extra allowance or credit use.

Before approval disclose possible persistence, supported scope and recovery method. If scope is unclear, offer a manual path. If a required one-turn limit cannot be guaranteed, withhold the operation. Obtain explicit user approval for the message and attached overrides together. For current settings omit overrides. Omission may inherit the previous value.

## Close the phase

On completion, failure, cancellation or phase transition compare baseline, requested fields (including omissions) and observed values for that turn. Respect the latest user choices and locks. Suggest recovery only for a remaining temporary change. Each write needs approval. Never send a probe.

To check inheritance, use only a meaningful, separately approved next task that allows omitted effort. Keep model and speed fixed. Compare both turns. Distinguish an explicit reset, observed carryover, a return to baseline without an override, and unknown. Attribute automatic recovery only with evidence excluding intervening changes. Missing readback cannot confirm restoration or a persistent default.

## Control context and measure outcomes

- Start with scoped metadata, checkpoints and changed evidence. Hand off short findings and exact locators. Read raw logs only around the relevant failure. Avoid redundant polling, re-reading unchanged excerpts or parallelizing identical work.
- Report characters separately for instructions, input materials, tool returns and final answers. List call counts, retries and overlaps. Count rereads. Include coordinator, workers, subagents and tools. Deduplicate by invocation. Never add worker, cache or reasoning subtotals already in a total.
- Report summed turn durations separately from wall-clock wait. Compare equivalent tasks and criteria, including failures, missed blockers and rework. Divide total usage by accepted results only with full metering and a nonzero denominator.
- With partial coverage, label measured subsets and gaps. Compare only observable characters and counts. Never convert them or account balance changes into costs or savings. Keep tokens, allowances, credits and API charges separate. Verify applicable official rates before cost comparisons.
