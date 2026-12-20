# RelayForge factory — improvement run

## Purpose

RelayForge is a reusable autonomous software factory. Its mandates describe ownership, complete handoffs, independent review, evidence, and repair without naming any challenge-specific API or data model. This improvement run starts with a fresh room and an empty business repository; earlier development rooms are not its submitted evidence.

## Seats

| Seat | Harness | Model | Ownership |
|---|---|---|---|
| Delivery Manager | OpenCode | `iceman-free` | Sequencing, roster, complete handoffs, assignment ledger, integration and final evidence |
| Systems Engineer | OpenCode | `deepseek-v4.1-flash-free` | Core implementation, persistence, concurrency, internal interfaces |
| Product Engineer | OpenCode | `mimo-v2.6-flash-free` | User experience, presentation, responsiveness, integration wiring |
| Quality Engineer | OpenCode | `big-pickle` | Independent requirement coverage, clean validation, acceptance or evidenced rejection |

Different models provide independent implementation and review perspectives. Each seat uses one persistent BAND identity and a new room-scoped OpenCode session. No saved or shared conversational memory is carried into the run.

### Actual runtime recovery

The table above records the initial model assignments. During the run, the hosted free tiers of `deepseek-v4.1-flash-free`, `mimo-v2.6-flash-free`, `flint-v1.1-free`, and `big-pickle` returned explicit usage-limit errors. The launcher recovered without adding any human task, design hint, approval, or stage rerun:

- Systems Engineer: `deepseek-v4.1-flash-free` → `flint-v1.1-free` → `subq-savant-1.4-free`.
- Product Engineer: `mimo-v2.6-flash-free` → `flint-v1.1-free` → `subq-savant-1.4-free`.
- Quality Engineer: `big-pickle` for Stage 1 → `nemotron-3.5-lightning-free` for Stages 2–4.
- Delivery Manager remained on `iceman-free`.

Each recovery stopped the old seat process, aborted the failed request, and reconnected the same BAND identity and room-scoped OpenCode session. There was never intentionally more than one process for a seat. All listed models reported zero hosted cost; `usage.json` is exported from the actual OpenCode database after the run.

## Runtime and workspace

- Python 3.12 with `band-sdk[opencode]==6.0.1` and OpenCode 1.19.6.
- One shared absolute-path Git repository for all seats.
- Real service dependencies installed before dispatch so agents can run actual processes, HTTP requests, browser interactions and restart checks without framework stubs.
- Credentials live outside the result repository and its Git history.
- One human task dispatch covers the whole run. There are no human approvals, debugging hints or stage reruns.

A seat launcher is:

```sh
DF_RESULT=/absolute/path/to/result \
DF_MODEL=<the-seat-model> \
OPENCODE_BASE_URL=http://127.0.0.1:4096 \
python factory/agent.py <seat-key>
```

Seat keys are `delivery-manager`, `systems-engineer`, `product-engineer`, and `quality-engineer`.

## Work protocol

1. The coordinator confirms the roster and sends complete requirements, paths, ownership and required evidence. Recipients confirm all split parts before starting.
2. Engineering seats coordinate disjoint ownership, implement coherent increments and post full committed revisions.
3. The quality seat independently reviews the integrated current revision and runs real behavior checks, including required behavior not covered by visible checks.
4. Evidenced defects return through the room for correction and independent re-verification. Sound work is accepted without manufactured conflict.
5. Accepted outputs are recorded and frozen. Opening a later requirement forbids any later change to earlier outputs, including corrective recommits.
6. The coordinator maintains a ledger of scope, revision, checks, verdict and frozen state. Each message is processed once; stale messages never override later verified evidence.

## Failure handling

- **Missing participant:** add the seat before retrying the complete handoff.
- **Incomplete handoff:** resend every required part and absolute paths.
- **Failed validation:** return concrete evidence to an owner and independently re-run it.
- **Blocked validation:** preserve the blocker and partial evidence instead of claiming success.
- **Runtime failure:** reconnect the same persistent identity; never run two processes with one identity.
- **Late or stale message:** inspect the current revision and existing verdict before acting.
- **Premature delivery risk:** finish only after all authorized assignments are accepted on current revisions or a current reproducible blocker is documented.

## Verification and evidence

The room record, Git history and usage data are the primary evidence. The GitHub Actions workflow runs the official offline gates and clean isolated checks from the actual public revision. Final results are reported without hiding failures or implying hidden-test guarantees.
