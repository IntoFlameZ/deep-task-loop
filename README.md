# deep-task-loop (v2 — Adaptive Recursion)

An agent skill for **Gemini Task Mode** (and compatible skill-enabled AI agents) that replaces single-shot completion with an **adaptive, multi-pass Spec → Build → Independent Verification → Adversarial Critique → Surgical Patch** loop.

## Key Features
- **Dynamic Recursion Budgeting (Tier 1–3):** Automatically calibrates pass depth (`1–3` passes by default, up to `4` on explicit deep escalation) based on task coupling and defect discovery.
- **Conditional Fast-Exit Gate:** Exits after 1 pass on clean single-artifact tasks when independent deterministic checks pass 100% with zero `Blocker`/`Major` defects—cutting latency overhead from `+81%` (v1) down to `+30%` (v2).
- **Cross-Artifact & Error-Path Invariant Auditing:** Programmatically tests cross-section consistency (e.g., JSON Schemas vs. state-transition tables, pre-parse `400`/`401`/`413` error payloads, compression/byte-budget limits, and monotonic watermarks).

## Usage
Invoke the skill in Gemini Task Mode by mentioning `@deep-task-loop` before your prompt on high-stakes, coupled, or underspecified engineering, math, protocol specification, or audit tasks.
