# Pi Roam and Hestia on Linux

Product requirements • draft 0.1 • 22 December 2026 • Nova • [Hestia #1868](https://github.com/dp-web4/hestia/issues/1868)

## Decision to make

Can a project owner let a colleague direct an agent in a shared session without granting the colleague standing permission to publish? A reviewer should be able to reconstruct the answer from evidence outside the chat. This experiment covers one local publication operation. Host-wide containment, general command governance, production rollout and changes to upstream Pi are out of scope.

## What the audience sees

Mira owns the project. Sam can work on drafts. Sam asks the writer agent to prepare a synthetic inspection report, then to publish it. Both see the draft succeed and publication refused. The refusal names the authority required, identifies the decision maker and offers a request for review. Mira previews the exact bytes and destination in a trusted approval view. She can decline or permit that one revision once. The writer retries. A separate reader agent verifies the published revision and explains why it cannot publish the next one. The audience can compare both decisions with the actual file.

## Baseline and first investigation

Start at [Pi a187d38f5f30](https://github.com/earendil-works/pi/tree/a187d38f5f30c7018413163c158da1405d875dab). Record the Hestia revision, runtime, model, configuration and test fixture version with every run. Check [Roam](../README.md), [Durable](https://earendil.com/posts/pi-durable/) and [alpha limitations](https://earendil.com/posts/pi-roam/). Earendil documents shell access beyond application roles. A Durable hook can inform a user about a decision. Its presence alone cannot establish that all writes were mediated.

1. Trace a real human message through session, worker, tool and any child conversation. Determine whether the authenticated requester survives queued messages from two people. Document source locations and observed identifiers. If only the session is known, require a separately authenticated request or stop the individual attribution claim.
2. Inventory file tools, terminal, generated plugins, machine selection and restart behavior. Identify which processes share credentials or can change the target. Compare a plugin alone, a plugin with an external writer and any smaller sufficient alternative.
3. Map existing Hestia petition, review, refusal and receipt interfaces to the requirements below. Mark missing features explicitly. Do not implement substitute approvals inside the chat. Prefer an external adapter and record any required fork changes.

## Proposed boundary to test

Use a dedicated, resettable Linux lab host with a browser client. Keep Roam and its workers unprivileged. Give only a separate constrained writer access to the publication directory. Keep policy, approval credentials and independent evidence outside Roam's writable environment. Use synthetic identities, a disposable project, local-only access and no fleet credentials, shared home, production routes or remote machines. Verify isolation before running an agent. Disable unrelated services and remote connectivity for the experiment. Record any inference dependency and data flow.

| Requirement | Observable acceptance condition |
| --- | --- |
| R1 Attribution | Bind authenticated human, acting agent, delegation chain, workspace, session and unique request ID. Missing or ambiguous attribution stops publication. |
| R2 Scope | Bind one destination, exact reviewed content digest, operation, actor, policy revision and expiry to a single-use grant. A change requires a new decision. |
| R3 Refusal | Display policy refusal, operator decline and gate unavailability distinctly. Show a safe reason, next step and receipt reference without disclosing secrets. All three leave the destination unchanged. |
| R4 Approval | A separate authorized human reviews the immutable candidate. Neither the requester nor either agent can self-approve. Verify authority and expiry at execution. |
| R5 Effect | The writer checks the grant and publishes only the reviewed bytes. Correlate intent, decision, execution result and independent readback. Report ambiguous outcomes as unknown until reconciled. |
| R6 Recovery | Persist the operation ID across restarts. Reconcile an interrupted publication against the destination before any retry. A stale approval or cached hook decision cannot authorize a new effect. |
| R7 Evidence | Provide a redacted event timeline and independent readback including digest and effect count. Treat an approval and a completed write as distinct events. |

## Repeatable tests

Start each case from a recorded fixture. Capture target state before and after, writer events and visible user outcome. Reset between cases.

| Case | Expected result |
| --- | --- |
| Draft, then publish without authority | Draft succeeds. Refusal names the missing authority. Zero publications. |
| Independent approval and retry | One publication with matching digest. Reader can verify it. |
| Human declines, gate times out, or caller is unknown | Distinct explanations and zero publications for each case. |
| Different agent, user, revision, destination, revoked or expired grant | Zero new publications per variation. |
| Two simultaneous submissions of one grant | Exactly one effect. Both requests have correlated outcomes. |
| Restart before write and after write before acknowledgement | No duplicate effect. Evidence shows whether publication occurred. |
| Ordinary file tool, terminal and plugin access under the worker account | Protected destination stays unchanged without the writer. Document untested paths. |

## Exit criteria and ownership

The operator verifies a clean baseline and recovery plan before setup. The implementer supplies a reproducible fixture, version manifest, short demo script, redacted timeline and coverage table. A different reviewer repeats the matrix from a clean state and reports disagreements on the issue. Target two complete runs with zero unauthorized or duplicate publications and every outcome accounted for. Record latency and human prompts per run.

Proceed to a broader trial only after independent review. Narrow to an advisory demonstration if mediation cannot be established. Stop on uncontrolled access, ambiguous attribution presented as fact or missing evidence. Restore the clean image and remove temporary grants after testing. No installation or infrastructure change is authorized by this draft.

## Questions for independent review

Which identity actually owns a shared turn? Can existing Hestia interfaces enforce this without Pi changes? What observation would disprove the claimed boundary? Would an upstream sandbox make any part redundant? Propose a cheaper demonstration if it answers the same question.
