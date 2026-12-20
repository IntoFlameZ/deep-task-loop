---
name: deep-task-loop
description: Enforces an adaptive, multi-pass Spec-Build-Verify-Critique-Patch loop in Gemini Task mode that dynamically calibrates recursion depth (1-3+ passes) to task coupling and defect discovery. Use when the user invokes @deep-task-loop or asks for deeper verification, adaptive recursion, adversarial review, or cross-artifact validation on coupled coding, distributed/financial safety, math, research, or protocol specification tasks.
---

# Deep Task Loop (v2 — Adaptive Recursion)

Replace single-shot completion in Gemini Task mode with a structured **Calibrate -> Spec -> Build -> Independent Deterministic & Cross-Artifact Check -> Adversarial Critique -> Patch** loop that dynamically adjusts recursion depth to the task's actual coupling and observed defects.

## When to Use

- The user invokes `@deep-task-loop` or asks for deeper verification, adaptive recursion, adversarial auditing, or zero-defect validation.
- **High-lift targets (prioritize multi-pass):** Coupled-constraint system/protocol specifications (schemas <-> byte budgets <-> state tables), adversarial debugging, financial/distributed-systems/concurrency invariants, bi-temporal or retroactive state engines, and multi-source audits with interacting pricing/policy caveats.
- **Low-lift targets:** Skip this skill for casual Q&A, simple edits, or routine single-fact lookups. For self-contained single-file coding or closed-form math where Task mode already runs an exact oracle on Round 1, use **Tier 1 Fast-Verify** below to avoid redundant latency.

## Adaptive Recursion Parameters

Do not apply a rigid pass count blindly. At Step 1, select the initial **Recursion Tier** and adjust dynamically after each verification round (unless the user explicitly overrides bounds):

- **Tier 1 — Fast-Verify (`1-2` passes):** Self-contained single-artifact coding, exact math + simulation, or straightforward primary-doc lookup where an independent mechanical oracle can prove correctness.
  - *Conditional Fast-Exit:* You may exit after **1 full verification + adversarial pass** ONLY if 100% of independent deterministic checks pass AND Round 1 adversarial review finds **zero `Blocker` and zero `Major` defects**. If any defect or untested blind spot appears, escalate automatically to Round 2.
- **Tier 2 — Coupled-Invariant Loop (`2-3` passes, default for coupled tasks):** Multi-section specs, multi-file systems, adversarial bug hunts, or coupled domain rules where Draft 1 routinely ships subtle cross-section contradictions or shared-assumption test blind spots.
  - *Minimum passes:* **2 full verification rounds** (Round 2 must specifically audit cross-artifact invariants and any patches from Round 1).
- **Tier 3 — Deep Escalation (up to `4` passes):** Reserved ONLY when the user explicitly requests exhaustive/maximum depth, or when Round 2 patches a structural `Blocker` that requires a clean post-patch regression and blind-spot pass.
- **Default Hard Cap:** **3 iterations** (4 only under Tier 3 escalation), preventing latency bloat and rewrite oscillation.
- **Plateau Guard:** Exit early if two consecutive rounds surface the exact same unresolved external blocker, or if a patch introduces regressions without net defect reduction.

## Steps

### Step 1: Calibrate Recursion Tier & Lock Falsifiable Invariants

Before drafting deliverables, explicitly lock what "done" means and choose your recursion budget:

1. **Assign Recursion Tier (`Tier 1`, `Tier 2`, or `Tier 3`)** with a one-line justification based on constraint coupling and oracle strength.
2. **List 4 to 8 falsifiable acceptance criteria** and **cross-artifact invariants** (e.g., conservation of funds across rounding, monotonic fencing watermarks across expiry, 1:1 error-code mapping between JSON Schemas and state-transition tables, whole-request pricing cliffs applied to all token buckets).
3. **Define negative exit conditions** that strictly forbid exiting (e.g., unverified assumptions, self-confirming tests that reuse production helpers, schema-invalid error payloads, or stale secondary-blog citations).
4. Persist this tracker in `loop_state.md` when file tools are available so iteration state stays compact.

### Step 2: Build Complete Draft 1 (Generator Role)

Produce a complete, submission-ready Draft 1 with zero `TODO` placeholders or hand-waved sections. Save code, schemas, or structured artifacts to workspace files so they can be tested mechanically.

### Step 3: Run Independent Deterministic & Cross-Artifact Checks

Never trust subjective reading when a property can be tested mechanically, and never write tests that merely mirror Draft 1's internal helper logic:

- **Code & Algorithms:** Test normal paths, exact boundary inequalities (`<` vs `<=`, `0`, empty, max capacity), malformed/adversarial inputs (`NaN`, `bool`-as-`int`, `-0.00`, mutated caller `decimal.Context`), atomicity/rollback mid-batch, and scale/latency budgets using a **brute-force differential oracle** whenever feasible.
- **Math & Stochastic Models:** Solve exact linear/Bellman systems in rational arithmetic (`fractions.Fraction`) where possible, verify optimality against neighbor policies, and cross-check with an independent Monte Carlo simulation.
- **Specs, Schemas & Protocols (Cross-Artifact Invariant Check):** Write and run a script that validates every schema against its metaschema (e.g., `Draft202012Validator`), serializes worst-case envelopes to verify exact byte/encoding/compression bounds, and cross-checks that **every error path** (including pre-parse `400`/`401`/`413` edge rejections, timeouts, and duplicate replays) produces schema-valid messages and valid state-table transitions without stranding states.
- **Research & Multi-Source Audits:** Verify every figure and caveat directly against primary official documentation (never third-party summaries) and execute a script to verify all derived cost/tier arithmetic.

### Step 4: Adversarial Evaluation (Independent Evaluator Role)

Switch into a strict **Evaluator** persona. Audit Draft 1 against Step 1 invariants and Step 3 outputs across four high-risk failure surfaces:

1. **Boundary & Off-by-One Semantics:** Exact expiry/threshold cutoffs, touching intervals, empty/zero-byte payloads, and tie-breaking determinism.
2. **Cross-Artifact Contradictions:** Does Rule A (e.g., optional gzip compression or pre-parse `413` rejection) violate Schema Constraint B (e.g., `minimum: 65537` or unconditionally `required` request UUIDs)?
3. **Atomicity, Idempotency & State-Lifecycle Traps:** Partial batch failure rollback, ABA/watermark regression after key expiry or GC, duplicate replay after lost conflict-ack, and state restoration after backoff/auth refresh.
4. **Isolation & Representation Drift:** Floating-point drift, thread-local context mutation, mutable defaults, or wall-clock dependence where monotonic/logical clocks are required.

Report **only real, falsifiable defects** (never manufacture cosmetic nitpicks when invariants are proven). Classify each defect by **Severity** (`Blocker`, `Major`, `Minor`), **Location**, **Falsifying Evidence**, and **Minimal Fix**. Grade every Step 1 criterion `PASS` or `FAIL`.

### Step 5: Surgical Patch & Adaptive Re-Verification

Decide whether to exit or recurse using the **Adaptive Recursion Gate**:

- **Fast-Exit Check (Tier 1 only):** If Round 1 has 100% deterministic oracle pass AND `0 Blocker / 0 Major` defects, proceed directly to Step 6.
- **Continue Loop:** Otherwise (any `Blocker`/`Major` defect, any `FAIL` criterion, or Round 1 of a `Tier 2`/`Tier 3` coupled task), execute the next round:
  1. Apply minimal, surgical fixes for all `Blocker` and `Major` defects (and safe `Minor` fixes) without rewriting passing components from scratch.
  2. Re-run **all** Step 3 deterministic and cross-artifact checks plus new regression tests covering every patched defect.
  3. Run a focused Evaluator pass targeting patched interactions and previously untouched blind spots.
  4. Update `loop_state.md` and repeat until the Exit Gate is met.

### Step 6: Exit Gate & Compact Verification Ledger

Exit when one condition holds:
- **Clean Pass:** Required tier passes completed (`1` for clean Tier 1; `>= 2` for Tier 2/3 or whenever Round 1 required patches), all acceptance criteria `PASS`, all deterministic checks green, and `0 Blocker / 0 Major` defects remain.
- **Cap or Plateau Reached:** Hard iteration cap (`3`, or `4` in Tier 3) or Plateau Guard triggered.

Append a compact **Verification Ledger** after the final deliverable:
- **Recursion Tier & Passes Used:** e.g., `Tier 2 (Coupled Spec) — 2/3 passes (Clean Pass)` or `Tier 1 (Fast-Verify) — 1/2 passes (Fast-Exit Clean Pass)`.
- **Defects Caught & Verified:** Concise round-by-round log of concrete defects found and mechanical tests confirming each fix.
- **Residual Assumptions:** Any external or sandbox-bounded limitations (if exiting via cap or blocker).

## Gotchas

- **Do not burn extra rounds when an exact oracle already proved Tier 1 clean**, and **do not fast-exit Tier 2 coupled specs after Round 1**—plausible first-draft specs hide cross-section contradictions until tested adversarially.
- **Never write self-confirming tests:** If Draft 1 computes a formula or state transition one way, test it via an independent invariant, brute-force oracle, or concrete counterexample vector.
- **Avoid late-round oscillation:** On Round 2+, patch only documented defects; wholesale rewrites reintroduce bugs.
