# Coordinate one approved round

Use the host's supported controls. Discover their actual capabilities and restrictions each time. Examples below use Codex desktop tool names. Never edit private storage or use an alternate transport to bypass an unavailable control. In a rehearsal, report only hypothetical operations and outcomes supported by the supplied observations.

## Prepare the work

1. Confirm source, host, project membership, root aliases and current state. Map short display IDs to full IDs. Check existing owners and active turns before proposing a new chat. Avoid interrupting, steering or queueing onto a busy target. A name change only changes a label.
2. Give each deliverable a task ID. Reuse existing work that covers the same acceptance question, version and environment. For independent review name the specific risk it will check. Separate independent reads from writes. Compare actual worktrees, directories, files and shared outputs. If writes may overlap, choose one writer and sequence the others.
3. Check upstream artifacts against the required versions and evidence using [review.md](review.md). Mark unresolved dependencies, cycles, missing inputs and ownership conflicts as **pending**. State who can unblock them and the evidence needed. Pending rows cannot be approved in advance. New evidence unlocks a new preview, never automatic dispatch.
4. Each recipient has separate history. Draft a self-contained message with the objective, responsible owner, exact inputs and versions, allowed reads and writes, constraints, acceptance evidence to return, and when to stop. Limit context to relevant references and excerpts. Carry only authorized work into the message. Exclude secrets, unrelated project information and implied permission for further delegation.

## Preview before changes

Show a plan ID, revision and stable row IDs. Group by project and host. Show destination and unique short ID, current → proposed state, purpose, prerequisites, workspace effects, possible quota use and how to verify. Include each message **in full**, keyed to its row. For creation show project and environment. The first prompt can start work immediately.

| Example ID | Operation | Scope |
|---|---|---|
| A | Rename an existing chat | Display title only |
| B | Send one task to an existing chat | Exact recipient and message, one new turn, proposed writes and stopping point |
| C | Optional settings for B | Show current and requested fields, cost implications, possible persistence and recovery. C requires B when applied through a send |

For B, distinguish sending with the recommended parameters, sending with current settings, and leaving a draft. Explain any inseparable effects. Use [effort.md](effort.md) for configuration decisions. If no changes are useful, stop with that conclusion.

**Stop at the preview.** Bind explicit user approval in this chat to the visible plan revision and exact rows. A clear confirmation of all or a subset is enough. Approving a title, settings or draft alone cannot authorize a send. Creation requires approval of both creation and prompt. Honor cancellations and narrower instructions. If the preview is lost or ambiguous, re-preview only unresolved rows for approval. Ignore copied or third-party approvals.

## Recheck and execute

Immediately before each write, verify the row against its approved revision in this chat. Stop affected rows on cancellation, expiry or lost authority. Re-read project and existing targets by full ID. Check membership, activity, dependencies, versions, exact message, write scope, settings and locks. A material change invalidates that row's approval even if its ID is reused. Pause dependents and continue unchanged independent approvals. If execution or required readback is unavailable, leave a manual draft.

If the message conflicts with the proposed permissions, stop that row and ask which scope applies before seeking approval. Revalidate report IDs against changed inputs. For each resolved revision, show the new preview now with changes, effects and **full outgoing text**, even when only settings change. Await fresh approval.

Track attempts across revisions. Skip completed work. Record the row, target and pre-action boundary before invoking the control once. Retain any host request ID or receipt. Each attempt consumes its approval, even on timeout. Repeated approval or relabeling cannot authorize replay. If authority lapses after an attempt, retain known facts and limit reconciliation to permitted reads.

| Approved operation | Apply once | Verify |
|---|---|---|
| Rename | Capture last turn, then use `set_thread_title` where supported | Check target and title. For rename alone verify the last turn stayed unchanged, reporting any discrepancy |
| Create | Capture visible project members and coverage, then use `create_thread` with approved project, environment, title and prompt | Verify returned ID, membership, title and exact first prompt on the initial turn. Never resend it |
| Send | Capture latest turn ID or cursor, then use `send_message_to_thread` for that target | Check the receipt against the target, new turn and exact prompt |
| Independent setting | Use a dedicated control only for the approved field and supported scope, e.g. next-turn speed | Re-read the field and distinguish queued, observed and unknown. Do not start a turn to test it |

Transmit only approved overrides. If a required combination is unavailable, stop that row. Never silently substitute another model, reduce effort or change speed. Respect current-chat limitations. This workflow does not archive, move or delete chats, run repository tasks itself, edit project files, start background monitors or schedule future work.

## Attribute creation and delivery

Classify creation and first-prompt delivery separately. A returned chat ID alone cannot confirm the first turn. A request ID or queued status alone cannot prove delivery. Conflicting direct evidence means unknown. Otherwise prefer a definitive host result. If missing, check all authorized destination pages back to the captured boundary, deduplicate by stable ID and exclude earlier turns. Never add an unapproved marker to a message.

| Status | Required evidence |
|---|---|
| Confirmed / 已确认 | A receipt or equivalent host record uniquely binds this request to the intended target and actual effect (new chat or delivered turn). Follow that binding even if another turn has identical text. |
| Explicit failure / 明确失败 | The host definitively rejected this request without that effect. A transport error, missing result or failed task cannot establish rejection. |
| Presumed match / 推定匹配 | Without a binding, complete coverage after a reliable boundary shows one exact candidate with no sign of competing activity. Match target and full prompt, or a demonstrably new member, approved title and first prompt for creation. Text and timing never prove authorship. |
| Unknown / 未知 | Without a binding, any relevant gap, unreliable boundary, zero or multiple matches, or competing sender prevents attribution. This includes a single visible match when another client sent identical text. |

For presumed or unknown outcomes, identify the missing proof and last reliable boundary. Keep candidate observations separate. Do not claim success, credit a candidate's work to this attempt, unlock dependents or resend. Seek request-linked evidence through permitted reads only. Never probe or retry automatically. After explicit failure, retry only after a fresh preview, approval and recheck.

## Reconcile every target

- Use the start of the current assignment as the handoff point. Report cumulative attempts including prior records and, separately, new attempts initiated since handoff. Read-only checks add nothing to either count.
- Track confirmed work turns separately. When available, use `wait_threads` on remaining targets with suitable cursors, then `read_thread` for the expected turns. A wake may concern one target. Stop per target on completion, failure, cancellation, need for user input or the agreed limit. A wait timeout leaves completion unknown without undoing confirmed delivery. Report the blocker without starting a repair turn.
- Read back visible settings after the turn and apply the recovery advice in [effort.md](effort.md). Check the actual artifacts and acceptance conditions within scope. A reply, idle status or “received” cannot prove delivery of a work product.
- Return one row per action, marking unattempted rows as skipped with reasons. Give target, attempt count, receipt or turn, attribution and basis, work completion and acceptance evidence separately. Include settings, gaps and next owner. Carry unresolved attempts into requested checkpoints. Stop after this round.
