---
name: autopilot-transformation
description: Explicit-invocation-only methodology to transform manual admin workflows in any application into bounded, supervised Autopilots with health signals, verdicts, safe actions, guardrails, action history, and human exceptions. Explain ownership through generic backend, worker, queue, and admin-interface roles. Produce a transformation plan first; audit, plan implementation, or implement when requested. Use only when the user explicitly requests autopilot-transformation.
---

# Autopilot Transformation

Transform repeated manual admin decisions into an owned **observe → decide → act → verify → re-evaluate** loop. The operator should supervise outcomes and handle judgment or exceptions, with less routine inspection and button-clicking. Keep implementation proportional while preserving the capabilities that make an Autopilot useful and trustworthy.

## Invocation and scope

Apply this methodology only when the current user request explicitly names `autopilot-transformation` or invokes `$autopilot-transformation`. A topic match, repository mention, or prior invocation alone is insufficient. A request to review or edit the skill itself authorizes only that skill work, not a transformation of the surrounding system.

For a transformation request, default to a **transformation plan** before code: understand the manual loop and define the target operating model. Produce a detailed implementation plan or implement when requested. Honor explicit audit-only requests and combined requests such as “review and simplify”; continue an already authorized implementation without restarting planning or inventing approval gates. Inherit existing authorization and repository constraints.

## Transformation method

```text
Manual admin work → decision inventory → automation unit → forbidden actions
→ risk classification → health signals → verdict model → safe actions
→ guardrails → action ledger → cockpit UX → validation and trust criteria
→ implementation plan when requested
```

An Autopilot needs all the following capabilities; they can share existing functions, records, and screens:

| Capability | Minimum useful form |
|---|---|
| Operational unit | An identifiable object or scope whose condition and outcomes are supervised |
| Health signals | Authoritative observations with freshness and explicit unknowns |
| Verdict | An actionable condition, reasons, and supporting evidence |
| Recommended action | What should happen next, including no action or human review |
| Safe action set | Explicitly allowed operations, separate from forbidden operations |
| Guardrails | Scope, authorization, workload bounds, repeat safety, and pause behavior |
| Action ledger | Durable, reviewable decisions/actions, reasons, guardrail outcomes, and verified results |
| Human exception path | A responsible person, evidence, and a concrete next step |
| Runtime trust criteria | Conditions to enable, keep, reduce, or stop autonomy per action |

A chart-only dashboard, a cron job without a verdict, a run button without guards, or a broad LLM tool agent without an action ledger does not meet this definition. Nor does a design that leaves all routine inspection to admins. Human decisions explicitly reserved by policy remain human decisions.

## 1. Understand the manual loop and success condition

Read repository instructions and relevant product/service docs. Trace only the affected path through its current input, decision, effect, and observable result. Inspect existing mechanisms before proposing replacements.

Minimum useful input is the **target admin system**, its **service/decision owner**, and the **current operational headache**. Discover these from the request and repository where possible; ask only for missing information that materially changes the design. State the desired outcome and constraints. Use available frequency, workload, incidents, or operator effort to judge value; label assumptions when measurements are unavailable.

Inventory the decisions admins make, not just their buttons: trigger → evidence inspected → decision → action → outcome checked. For each decision, identify what can be deterministic, what needs advice, and what must stay human. Name the operational unit and list forbidden actions before selecting automation. Measure success by both system outcomes and reduced routine operator effort.

Choose the smallest useful supervised unit, such as an import configuration, report schedule, integration, or storage pool. Distinguish its condition from an execution attempt. Reuse existing entity/job identities where their semantics fit; do not create a unit table or worker just to name the concept.

Trace a concrete example through the decision owner, execution owner, result authority, and consumer. At each material handoff, establish what the input identifies, what acknowledgement guarantees, how completion/failure becomes visible, and who handles incomplete work. One component may own several roles. Distinguish inspected behavior from assumptions.

Identify the dominant problem:

- **Correctness:** normal work is lost, duplicated, stuck, or wrong. Repair that path first.
- **Evidence:** state or outcome cannot be determined. Add the missing observation first.
- **Repetition:** a known rule is repeatedly applied. Prefer deterministic automation.
- **Recovery:** interruptions leave partial or uncertain effects. Define how to inspect and recover.
- **Judgment:** contextual decisions need assistance. Keep judgment explicit; use a model only if it earns its complexity.

Fix only correctness/evidence gaps that block the requested outcome. Do not turn this into repository-wide hardening or let a recovery loop conceal a broken normal path.

## 2. Choose the smallest sufficient mechanism

Define the required Autopilot behavior before choosing infrastructure. Then map each capability to an existing function, record, scheduler, worker, or admin surface; add only what is missing. A scheduler can drive the loop, an existing result record can support the ledger, and an existing admin panel can become the cockpit.

If the evidence shows a normal-path fix or simple scheduled job fully solves a narrower need, say so and explain the tradeoff. Do not label that partial solution a complete Autopilot or silently drop capabilities from an explicitly requested transformation.

Compare the simplest viable option with a more elaborate one only when there is a real tradeoff. Judge operator effort saved, failure reduction, maintenance burden, and runtime cost. Avoid speculative scale, generic frameworks, and abstractions built for hypothetical future actions.

Add machinery only for a specific unmet need:

| Observed need | Smallest candidate response |
|---|---|
| Repeat a bounded deterministic operation | Existing scheduler calling the native operation |
| Work must survive request/process lifetime | Existing durable job facility and its result record |
| Commit and enqueue can diverge and lose required work | Transactional outbox or equivalent existing repair path |
| Workers can overlap and stale owners can still change state | Atomic claim/version guard; lease and fencing if needed |
| External outcome can remain unknown after timeout | Stable effect identity, authoritative lookup or provider-guaranteed idempotent replay |
| Wrong actions have material consequences | Stronger preflight, narrower bounds, and approval where existing policy requires it |
| Decisions require contextual interpretation | Advisory model with validated output and deterministic execution |

Async execution or multiple services alone do not require every row. Account for guarantees already provided by the database, queue, or provider. Record each substantial addition as **required capability or failure mode → existing support/gap → smallest remedy**; omit additions without a concrete justification. A failure path established from the actual system is sufficient evidence; do not wait for an incident to add a necessary safeguard.

## 3. Define a compact action contract

### Signals and verdicts

For each material health signal, define its authoritative source, target/isolation scope, measurement, freshness, and decision rule. Keep evidence timestamps and resource versions where later verification or recovery needs them; a transactionally checked row may need no extra evidence object. Label uncalibrated thresholds as assumptions. Prefer domain measures over scores that do not change a decision.

Map signals into a small verdict set, such as `healthy`, `refresh_due`, `needs_review`, `blocked`, and `unknown`. Keep domain verdicts separate from job states such as `running` or `failed`. A verdict identifies its unit, observation time, reasons/evidence, recommended next step, and eligible or blocked actions. Explicitly allow “no action.” The decision owner derives eligibility; the UI displays it rather than recalculating it.

Browser labels, cached dashboards, and model explanations are not proof unless backed by the relevant authority. Verify the promised result and re-observe before declaring the domain healthy. If downstream consumers or the operator UI depend on the change, define how they observe or refresh it.

### Forbidden actions and admission

Enforce the forbidden set at the decision and execution boundaries. Trust, model confidence, aliases, bulk actions, and retries cannot promote a forbidden action. Keep `forbidden_to_automation` distinct from an action the Autopilot can execute after approval. Human-only work stays in its native authorized workflow; changing the forbidden set requires a separate explicit policy decision.

Classify actions independently using existing policy and authorization. These labels do not require new database fields:

| Class | Admission rule |
|---|---|
| `read_only` | Authorized, scoped observation without operational mutation |
| `routine_deterministic` | Bounded known rule with safe repetition and a reliable success check |
| `safe_auto_candidate` | Reversible or safely compensable bounded action requiring action-specific qualification before automatic execution |
| `approval_required` | Existing policy or an unresolved material human choice requires approval of a concrete action |
| `manual_only` | Policy forbids automation or the effect is destructive, irreversible, security-sensitive, unbounded, or unverifiable by default |

Consider affected data, reversibility, ambiguity, fanout, and failure cost. Uncertain targets, broad effects, and changes to identity or secrets also default to manual-only. Simplification does not authorize relaxing these defaults, and a candidate label grants no execution authority. These rules govern the designed automation, not the coding agent's existing task permissions.

### Execution contract

For each materially different allowed action, answer:

| Question | Required decision |
|---|---|
| When and what? | Trigger, exact target rule, and workload bound |
| Who and from what evidence? | Existing owner, source of truth, and applicable authorization/isolation |
| What changes? | Native operation, preconditions, and intended effect |
| What if it repeats or overlaps? | Safe repetition, deduplication, atomic guard, or explicit no-retry rule |
| How is success known? | Observable postcondition and the authority that proves it |
| What if it fails or must stop? | Bounded retry/defer/escalation, disable behavior, and recovery or rollback if needed |

Use prose or an existing function/job contract; do not create a registry, table, API, state machine, or UI just to hold these answers. One component may decide, execute, and check its result. Add independent verification only when it catches a failure the ordinary success check cannot.

Validate operations, arguments, targets, permissions, and isolation at the native execution boundary. Resolve client IDs or filters into authorized, bounded targets server-side. Routine policy-driven batches may use a bounded live predicate; exact-set approval must freeze its targets or become invalid when they change. Recheck material preconditions at the effect boundary, using a transaction or version guard where a prior read cannot prevent a race.

### Approval, controls, and ledger

Where approval is required, use the existing mechanism. Show the concrete effect, targets, evidence age/uncertainty, workload or cost bound, and recovery limits. Bind approval to the actor, scope, action version, targets/arguments, and material evidence/preconditions; invalidate it when they change. Set expiry for delayed approval and persist its binding when execution must survive a session/process. Do not ask again while existing authorization still covers the action.

Reuse existing disable switches and limits. Add separate action, tenant, scheduling, or model controls only when they must be operated independently. Disabling one capability must not enable another, rewrite unrelated policy, or erase evidence. Bound target count, time, retries, concurrency, cost, and downstream load where each matters; existing limits may suffice.

The action ledger is required: retain the unit/run, verdict, policy/evidence reference, proposed or executed action, actor, guardrail/skip reason, timestamps, and outcome proof as applicable. Reuse durable, queryable job/audit records or retained structured events; add minimal persistence if needed. Transient logs alone do not suffice. Preserve earlier attempts and distinguish observation/proposal, acceptance, execution, and verified completion. Repeated unchanged observations may be summarized without losing the explanation of an action or important blocked decision.

For consequential autonomous or approval-bound work, retain the admitted command, attempts, authorization/preflight evidence, receipts, and verification outcome durably. Protect history where loss or alteration would prevent recovery or accountability; avoid a parallel ledger for data already reliably available.

Preserve these invariants where relevant:

- Missing, stale, denied, or conflicting evidence is **unknown**, not healthy, absent, or zero. Block only actions that need that evidence to be safe; unrelated work may continue.
- An enqueue acknowledgement proves acceptance. Success requires the promised postcondition; a committed transaction or documented synchronous response may already prove it.
- After a possible external effect, use authoritative lookup or an established idempotency guarantee before replay. If neither can resolve or safely contain uncertainty, stop automatic retries and surface it.
- Authorization, target scope, and material preconditions must still hold when the effect occurs. Reuse native enforcement.
- Stopping new work must preserve necessary status recording and verification. Recovery that changes state still obeys its own authorization and controls.

Routine deterministic work may qualify through ordinary implementation checks; consequential actions require the relevant evidence before promotion. Stopping new execution should preserve status ingestion, verification, and safe cancellation. Read-only reconciliation may continue; recovery, rollback, or compensation that changes state still obeys its own authority and controls.

### Reliability where the failure model requires it

Apply only the relevant rules; first account for guarantees already provided by transactions, workers, and provider APIs:

- **Lost or repeated work:** assume delivery can repeat unless the whole path proves otherwise. Use a stable operation identity across retries and distinguish attempts when needed. Deduplicate effects or make them safe to repeat; queue deduplication alone may not cover a crash after the effect. Close a commit/enqueue gap with one adequate mechanism: an existing repair path, database-backed job, outbox, or equivalent.
- **Overlapping workers:** prefer native transactions, uniqueness, or compare-and-set. Use a lease when work must be reclaimed after worker loss; add fencing or equivalent stale-owner rejection where an expired worker could still issue conflicting effects. Enforce exclusion where effects occur. A lease alone cannot stop a paused worker from resuming.
- **Uncertain external effects:** persist a stable effect identity before a non-atomic external mutation and retain recovery receipts. A timeout or crash means unknown, not failed-safe. Query the authoritative effect source, or replay using the same provider-guaranteed idempotency key and payload within its scope and retention window. Without that guarantee, retry only after proving the earlier attempt cannot still act and absence is established; eventually consistent “not found” is insufficient. Never issue a new key to escape uncertainty. Revalidate authority/preconditions and bound retry cost; defer or escalate unresolved/partial/conflicting outcomes.
- **State and recovery:** reuse existing job states; add a state only when behavior differs, such as `uncertain` versus known no-effect failure. Recovery must be safe to repeat, use authoritative observations/receipts, and work without an LLM. A log event can describe a phase without adding a persistent state.
- **Cancellation:** stop future effects where possible, but observe in-flight effects before declaring cancellation complete. Define authorized compensation only where possible; otherwise state forward recovery or the manual procedure. Exhausted retries and orphaned work need a visible owner and re-entry/next-step contract. A bounded manual recovery procedure can serve rare failures; a recurring reconciler needs a frequency or recovery-time justification.

## 4. Design the cockpit and human exception path

Use the existing admin surface where possible. Lead with verdict, reasons, recommended next action, what the Autopilot did, and what needs human attention. Make evidence freshness, action history, permitted controls, and pause state accessible. Charts and raw tools support these tasks; they are not the operating model.

For each blocked, uncertain, failed, or human-judgment case, identify its owner, evidence, allowed next step, and how resolution returns to the loop. Group routine cases where helpful while preserving item-specific judgment and authorization. Missing signals and exhausted budgets must not leave an unexplained permanent backlog. Do not force admins to re-inspect every routine success. Required human approval, such as publishing proposed catalog changes, remains explicit.

### LLM role and tool boundary

Choose the level explicitly. These constraints govern the runtime model being designed, not the coding agent's implementation tools.

| Level | Role and authority |
|---|---|
| 0 | Deterministic rules only; default. Eligible guarded actions can run automatically |
| 1 | Summarizer of authorized evidence and existing verdicts; cannot change policy or initiate effects |
| 2 | Advisor proposing actions for human approval; approved effects use the deterministic native executor |
| 3+ | Model-selected autonomous actions require explicit risk review of capabilities, failure cost, evaluation evidence, controls, and recovery; reject broad admin execution by default |

LLM level and deterministic autonomy are separate decisions. Higher levels are not a maturity target. Name the interpretation task a rule cannot adequately solve and how its usefulness will be evaluated; account for latency, cost, and model unavailability. Scheduling, authorization, deduplication, and result verification normally remain deterministic.

Supply only bounded, authorized evidence with source, freshness, and uncertainty. Treat retrieved documents, logs, and tool output as data rather than instructions; keep credentials out of context. Use a closed schema for machine-consumed proposals and validate action names, arguments, scope, and target existence. Model text cannot create permissions, tools, facts, or executable capabilities. Distinguish evidence from inference; prose cannot prove success.

Deterministic application code enforces the selected level, required approval, authority, controls, forbidden actions, preconditions, and bounds before calling the native executor. Existing typed endpoints/tool schemas may provide this boundary; add a shared registry only for callers that need one. Keep arbitrary generated shell, SQL, or network requests out of the runtime execution interface.

Invalid or unavailable reasoning falls back to evidence-only output, deferred judgment, or a declared deterministic path. Model confidence cannot change forbidden actions or manufacture trust. Model disablement must preserve status recording, verification, and authorized recovery without broadening authority.

### Feedback and responsibilities

Separate normal operation from exceptional recovery in the design; they may share code and infrastructure. Avoid a recovery supervisor that continually compensates for a broken normal path. Keep tuning in code defaults or existing runtime configuration according to repository conventions.

For recurring supervision, define the next observation event/cadence, no-action and blocked outcomes, and how verified results affect the next decision. Avoid decisions over unchanged or in-flight work using existing identity, progress/version checks, or a cooldown as needed. Use hysteresis if noisy thresholds could repeatedly reverse an action. The loop can live in the existing owner and scheduler.

Define interface responsibilities, decision/execution ownership, and what must persist. Defer unrelated cleanup and speculative extensions. Existing services can provide the whole design; a general automation platform is not a prerequisite.

## 5. Define trust, validate, and deliver

### Qualification and ongoing trust

Define runtime trust per action: enablement evidence, current freshness/health requirements, operational limits, and conditions that pause or reduce autonomy. Routine deterministic actions may qualify through focused checks and existing controls. Safe-auto candidates, high-impact actions, statistically evaluated decisions, and previously approval-bound actions require action-specific qualification before autonomous execution. Use observe-only comparison and human-assisted execution as needed; observation must not cause operational effects. Existing tests and records can provide qualification without a new promotion subsystem.

Before evaluating rates, define acceptable incorrect-action rates, workload bounds, observation windows/sample needs, and stop conditions. Compare with the manual or deterministic baseline, count unique operational units rather than retries, and report uncertainty/unresolved outcomes. A small incident-free sample does not prove safety. Demonstrate applicable isolation, authority freshness, safe repetition, verification, cancellation/recovery, and bounds before promotion. Undefined required behavior blocks promotion; unrelated missing features do not.

Enable autonomy only for eligible authorized actions. Reduce or stop new execution when verification fails, evidence becomes unreliable, or bounds are exceeded. Reassess qualification after material action/policy changes; deployment alone does not promote an action. Preserve evidence and authorized recovery during demotion. High-impact work may remain approval-required under policy.

### Verification

In implementation, check the observable outcome and the failure modes used to justify the design. Routine work usually needs focused success/failure checks; add duplicate, crash, stale-data, authorization, or cancellation cases only where applicable. Use existing task permissions for necessary local verification and follow repository runtime instructions. In design or plan mode, specify these checks without claiming to have run them.

| Applicable failure mode | Useful check |
|---|---|
| Duplicate delivery or concurrent claims | Repetition/overlap preserves the intended effect |
| Crash near an external mutation | Recovery finds the receipt or safely replays with valid idempotency; no duplicate effect |
| Stale evidence, wrong scope, or revoked authority | Execution rejects invalid targets and changed material preconditions |
| Cancellation/disable during work | New effects stop as specified; issued effects remain observable |
| Partial work, dependency loss, or exhausted budget | Bounded recovery reaches a known outcome or owned exception |
| Model assistance | Invalid output is rejected; unavailable reasoning leaves a safe deterministic path |

Do not require the whole matrix for every change. Use isolated fixtures for fault injection and destructive cases. Report checks actually run and material gaps; static review is not runtime verification.

Validate that forbidden actions remain unreachable through automation, verdicts reflect evidence, action history explains outcomes, pause controls work, and human cases have a usable next step. Confirm the design actually removes the intended manual work. Do not use a chart, successful enqueue, or model explanation as proof of the transformed outcome.

### Delivery and migration when needed

Repair blocking correctness/evidence gaps, then deliver one complete unit through signals, verdict, bounded action, ledgered verification, and operator exceptions. Reuse existing surfaces. Add further actions or models only within scope; a shared framework is not prerequisite work.

Use canonical explicit migrations; never patch production schema at startup. Separate expansion, backfill, cutover, and cleanup only where compatibility or volume requires it. Rehearse material data changes on disposable or otherwise authorized non-production data and verify affected invariants. Describe realistic rollback or forward recovery; do not promise reversibility for destructive changes. Keep old/new paths together only for a defined transition need, then remove obsolete paths. Follow existing permissions for application/deployment. Existing release records should identify shipped source/configuration and validation; add separate certification artifacts only for an actual requirement.

Before delivering, ask:

- Does this meet the stated outcome, including its actual failure case?
- Are all Autopilot capabilities covered, with forbidden actions and human responsibilities preserved?
- Can an added component, state, config knob, or abstraction be removed without losing a required guarantee?
- Are unknown outcomes, ownership, and recovery clear enough for the operator?
- Did the work remain within the requested scope and mode?

Use the output contract below for the requested mode. Implement the smallest complete requested slice from trigger to verified outcome without dropping promised scope. Stop when the requested outcome and relevant checks are satisfied, or report the specific unresolved dependency.

## Output contract

Match the requested mode. Combine related areas in prose or tables; the coverage matters more than a fixed set of headings or separate documents. Distinguish findings, proposals, completed changes, and unverified claims.

### Transformation plan — default

Lead with the change to the operator's work and the intended system outcome. Cover:

| Area | Required content |
|---|---|
| Target and current work | Target brief, owner, manual loop, decision inventory, headache, desired outcome |
| Scope and risk | Automation unit, risk per action, forbidden actions, remaining human decisions |
| Decisions | Operational signals, freshness/unknown rules, verdict model, recommended actions |
| Actions and guards | Safe action set, scope, bounds, pause, repeat safety, verification, failure handling |
| Responsibilities and persistence | Decision/execution/interface owners, reused APIs/records, ledger, missing persistence |
| Operator experience | Verdict-led cockpit, history, permitted controls, human exception/resolution workflow |
| Model and trust | Explicit LLM level, validation cases, runtime eligibility, promotion/demotion and stop criteria |
| Delivery and decisions | Smallest complete slice, prerequisites, assumptions, open decisions; detailed implementation plan only when requested |

Explain how existing mechanisms satisfy these capabilities and justify substantial additions. Use diagrams or alternatives only to clarify a real decision. A Level 0 design still needs verdicts, actions, the ledger, and exceptions. If a simpler non-Autopilot fix is recommended, explain what it solves and which transformation capabilities remain outside scope.

### Other requested modes

- **Audit:** lead with material findings ordered by consequence, cite inspected evidence, explain impact, and recommend the smallest sufficient correction. Separate normal-path defects from automation opportunities; state unknowns and verification gaps. “No change needed” is valid. Audit-only requests do not authorize changes.
- **Implementation plan:** order work by dependency and make each step verifiable. Give the outcome, affected components/known paths, changes, and acceptance check. Include migration/recovery only where needed. Put blocking correctness/evidence fixes before the signals/verdict/action/ledger/operator loop; include human exceptions and trust checks. A small task can have one implementation step and one verification step. Do not claim implementation or checks occurred.
- **Implementation report:** lead with changes and reasons, link important files, report checks actually run/results and material limitations. State remaining blockers without implying completion. Avoid repeating the methodology or proposing unrequested expansion.

## Map the method to the target application

Identify which existing code owns each responsibility. These are logical roles, not a requirement for separate services. A monolith can own the whole loop; job queues and model services are optional. Name the actual components after inspecting the target application.

| Generic role | Responsibility and boundary |
|---|---|
| Domain backend / decision owner | Owns business policy, signals/verdicts, action eligibility, authorization, admin APIs, and the action ledger |
| Execution code / background workers | Performs admitted operations such as fetching data, validating imports, or processing files; returns results for verification rather than granting itself policy authority |
| Scheduler / job queue, when needed | Triggers due evaluations or stores/delivers admitted jobs; queue acceptance is not a business verdict or proof of completion |
| Analysis / model capabilities, when needed | Produces bounded analysis, classifications, extracted data, or advice; does not own business authorization or publish results by itself |
| Admin interface | Presents verdicts, reasons, history, pause controls, approvals, and human exceptions using the authoritative backend |
| Persistence layer | Stores authoritative domain state, decision/action history, and recovery evidence through the application's established data-access and migration mechanisms |
| Product / downstream consumers | Uses approved outputs and exposes relevant outcomes; does not become the owner of admin automation merely by displaying them |

For example, a scheduled backend function can read existing records, calculate a verdict, execute a permitted bounded update, persist its outcome, and expose it on an existing admin page. Introduce a queue or separate worker only when lifetime, workload, isolation, or recovery needs justify it. A queue carries work; a worker executes it. Neither replaces the decision owner's policy and authorization checks.

Use the target project's documentation, canonical migration mechanism, configuration conventions, and supported runtime commands. Do not assume a framework, database vendor, service count, repository layout, or tuning scheme. Adapt thresholds and bounds to the actual workload; example values or policies are not universal defaults.

## Worked example: supplier catalog imports

Example request: “Transform the catalog-import admin page. Operators manually check supplier feeds, launch refreshes, and review proposed product changes. The application backend owns policy and existing background workers execute imports. Automation may fetch, validate, and stage changes, but must never publish products, change live prices, or delete live records.”

| Element | Proposed behavior to verify against the target code |
|---|---|
| Manual loop | Operator checks feed freshness and import health, starts a refresh, then reviews staged changes |
| Unit | One supplier import configuration; each import run is an attempt and each staged change retains its own review identity |
| Signals | Last verified import, feed availability/freshness, validation failures, staged-change count, in-flight work, and available workload budget |
| Verdict | Current data needs no refresh; stale data may need import; unavailable evidence or repeated validation failures blocks unsafe work; staged changes may need human review |
| Safe actions | Bounded fetch, validation, and staging through existing backend functions or workers; never publish products, change live prices, or delete live records |
| Guards and proof | Authorized supplier scope, supported input format, row/time/retry bounds, no conflicting import, safe repetition; verify completion and persisted staging, including a valid unchanged or zero-change result |
| Ledger and cockpit | Reuse import-run/action history and the admin page for verdict, reasons, pending review, outcomes, and pause controls |
| Trust and exceptions | Qualify deterministic actions; stop new work on stale evidence or failed guards; route publication decisions and unresolved supplier/validation failures to an operator |

Level 0 is sufficient unless a concrete explanation or advice task justifies a model. High confidence and earned trust never override the live-catalog prohibitions. An authorized human uses the existing publication workflow, after which the next evaluation observes the result. This is an illustrative design, not a claim of existing implementation; derive the safe and forbidden action sets separately for other systems.
