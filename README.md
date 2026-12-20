# Agent Skills by Saleh Alobaylan

Open-source **Agent Skills** (`SKILL.md` standard) for AI coding agents — compatible with **Claude Code**, **Codex**, **Cursor**, **GitHub Copilot**, and **Gemini CLI**.

## Install

Install a specific skill:

```bash
npx skills add SalehAlobaylan/skills --skill autopilot-transformation
```

Or browse and install interactively:

```bash
npx skills add SalehAlobaylan/skills
```

## Available Skills

| Skill | Summary | Default Mode |
|---|---|---|
| [`autopilot-transformation`](./skills/autopilot-transformation/SKILL.md) | Transforms repeated manual admin workflows in any application into bounded, supervised Autopilots with health signals, verdicts, safe actions, guardrails, an action ledger, and human exception paths. | Transformation Plan |

---

## `autopilot-transformation`

**Explicit-invocation-only.** It only activates when named (`autopilot-transformation` or `$autopilot-transformation`) and defaults to producing a **Transformation Plan** before modifying code.

### Operating Loop

```mermaid
flowchart LR
    O["Observe: authoritative signals and freshness"] --> D["Decide: domain verdict and eligibility"]
    D -->|"Eligible and guarded"| A["Act: bounded native execution"]
    D -->|"Blocked, uncertain, or policy-reserved"| H["Human Exception: owner, evidence, next step"]
    A --> V["Verify: postcondition proof and action ledger"]
    V --> R["Re-evaluate: next cadence or event"]
    H --> R
    R --> O
```

### 5-Tier Risk Admission Ladder

Actions are classified independently at the decision and execution boundaries:

| Class | Admission Rule |
|---|---|
| `read_only` | Authorized, scoped observation without operational mutation. |
| `routine_deterministic` | Bounded known rule with safe repetition and a reliable success check. |
| `safe_auto_candidate` | Reversible or safely compensable bounded action requiring action-specific qualification before automatic execution. |
| `approval_required` | Existing policy or an unresolved material human choice requires approval of a concrete action. |
| `manual_only` | Policy forbids automation, or the effect is destructive, irreversible, security-sensitive, unbounded, or unverifiable by default. |

> `forbidden_to_automation` (`manual_only`) actions stay unreachable regardless of trust, retries, aliases, or model confidence.

### Modes

| Mode | Purpose |
|---|---|
| **Transformation Plan** *(default)* | Inventories manual decisions, defines the operational unit, signals, verdicts, safe/forbidden actions, guardrails, ledger, cockpit UX, and trust criteria before writing code. |
| **Audit** | Read-only review of an existing workflow or automation, reporting material findings ordered by consequence with inspected evidence. |
| **Implementation Plan** | Dependency-ordered, verifiable build steps with acceptance checks and migration/recovery notes where needed. |
| **Implementation Report** | Concise summary of completed changes, linked files, verification actually run, and remaining blockers. |

### Core Principles

- **Deterministic First:** Level 0 deterministic rules are the default; LLM levels (`1` summarizer, `2` advisor, `3+` reviewed autonomy) are added only when a rule cannot adequately solve the task.
- **Smallest Sufficient Mechanism:** Reuses existing backend functions, schedulers, workers, records, and admin screens before introducing new queues or services.
- **Authoritative Proof:** Missing, stale, denied, or conflicting evidence is always `unknown` (never healthy or zero), and enqueue acceptance never counts as verified completion.

### Example Prompts

**Transformation plan (default):**

```text
Use $autopilot-transformation on our supplier catalog-import admin page. Operators manually check supplier feeds, trigger refreshes, and review staged changes. Automation may fetch, validate, and stage changes, but must never publish products, change live prices, or delete live records.
```

**Audit mode:**

```text
Run $autopilot-transformation in audit mode on our billing-reconciliation worker and admin dashboard. Report material findings only; do not modify code.
```

**Implementation plan:**

```text
Use $autopilot-transformation to produce a step-by-step implementation plan for turning our webhook retry console into a Level 0 Autopilot.
```

**Implementation:**

```text
Use $autopilot-transformation to implement the smallest complete Autopilot slice for our nightly report-generation admin workflow.
```

## Repository Structure

```text
skills/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── autopilot-transformation/
        └── SKILL.md
```

## License

[MIT](./LICENSE) © Saleh Alobaylan
