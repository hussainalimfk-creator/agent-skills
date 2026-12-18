# System Prompts, Realness Invariants & Eval-Driven Optimization (2026+)

Distilled from `getsentry/skills/prompt-optimizer` (Apache-2.0) and `ddndles/benchlike-prompt` (MIT). Load in `SYSTEM:` mode, `DEEP:` engineering mode, or when hardening agent/production prompts.

---

## 1. Layering Production & Agent Prompts (`SYSTEM:` Mode)

Never mix durable policy, retrieved context, and one-off user payloads into one flat blob. Keep layers cleanly separated with **one authoritative owner per behavior rule**:

| Layer | Owns | Must NOT Own |
|-------|------|--------------|
| **System / Developer (Stable Policy)** | Objective, non-goals, default action bias, tool policy, safety/escalation boundaries, output contract | One-off task payloads or duplicated tool schemas |
| **External Context / State (Descriptive)** | Retrieved docs, current repo/session state, dynamic variables (`<context>`, `<state>`) | Hidden behavioral directives buried in prose |
| **Examples (Demonstrations)** | 2–5 high-signal input→output pairs or failure replays matching exact output contract | Redundant examples that add tokens without improving reliability |
| **User Payload** | Current concrete request and task-specific inputs | Durable policy rules that should apply across every run |

### Key Structural Rules
- **Separate descriptive blocks from rules blocks:** Put facts in `<context>` / `<state>` and directives in `<behavior>` / `<constraints>` / `<tool_policy>` / `<workflow>`. For state-conditional behavior, write the directive in a rules section and reference the state by name.
- **Collapse duplicate rules:** Repeated reminders about verbosity, grounding, or format across layers cause drift and contradictions. Pick one canonical place.
- **Tool policy vs. tool schemas:** When calling APIs with native `tools`, keep parameter schemas in provider-native tool definitions—put only **tool policy** (*when, why, whether to call tools, required evidence, and stop conditions*) in the prompt text.
- **External file inventories (repo/agent prompts):** Enumerate exact repo-relative paths and status instead of vague pointers like *"read the docs"*:
  ```text
  <external_files>
  - `AGENTS.md` — repo agent rules; loaded
  - `docs/api.md` — API contract; reference before endpoint changes
  - `SECURITY.md` — auth/security policy; reference before auth changes
  </external_files>
  ```

---

## 2. Realness Invariants ("No-Fake" Guards) & Right-Sized Rigidity

Modern frontier models are RL-trained on verifiable benchmarks and real execution loops. Weak prompts invite "plausible-looking fakes" (mocked handlers, shallow placeholders, unverified stats). Preempt them explicitly:

### Right-Sized Rigidity
- **Strict-Contract Domains** *(Next.js/App Router, REST/gRPC APIs, SQL/Data, Tool-Use Policy, Debugging, DevOps/SRE, Performance, Legal/Compliance)*:
  - Lock exact file paths, schemas, interfaces, error contracts, tolerances, and exit criteria.
  - Explicitly forbid unrequested features, refactors, or dependency additions.
- **Bounded-Expansion Domains** *(Interactive Web Apps, UI/Visual Design, 3D/Games, Creative Writing, Brainstorming)*:
  - Lock the **quality floor** (real interactivity, responsive layout, cohesive visual direction, non-empty realistic initial state, zero console/runtime errors).
  - Leave creative room inside those bounds—do not over-specify brittle implementation trivia.

### High-Value Domain Anti-Patterns (Preempt Silent Failures)
Include only the 2–5 guards relevant to the user's actual domain:
- **Frontend / UI:** Real interactive state (no dead buttons or static dummy screenshots), responsive layout without overflow/clipping, consistent design tokens, zero console errors, avoid generic boilerplate layouts unless requested.
- **Backend / API / DB:** Explicit input validation at trust boundaries, typed error responses, no hardcoded secrets/ports, parameterized queries, preserve backward-compatible contracts unless migration is explicitly scoped.
- **Debugging / Patching:** Reproduce the root cause first, fix the minimal causal surface, add a regression test proving the failure is resolved, do not silence errors with bare try/catch or unsafe type casts.
- **Data / Research / Analysis:** Ground claims in verifiable sources or provided data, distinguish observed facts from assumptions, never collapse distinct segments or invent numbers, state confidence and biggest counter-risk.

---

## 3. Eval-Driven Prompt Iteration (Production / `SYSTEM:` Mode)

When refining an existing production/system prompt (not just a one-off chat prompt):
1. **Check the true bottleneck first:** If failures come from wrong model choice, weak retrieval, or broken tool schemas, flag that before rewriting prose.
2. **Define a tiny eval slice first (5–15 concrete cases):** Include normal cases, hard edge cases, and refusal/escalation cases, with binary/deterministic checks (valid JSON, required fields, forbidden patterns absent, tool called appropriately) + holdout cases to avoid overfitting.
3. **Prefer minimal-diff repairs first:** Identify root-cause failure clusters before doing a full rewrite; test 2–3 targeted candidates (minimal-diff fix, cleaner structure, examples-first) against the same cases.
4. **Keep every edit causal:** Remove legacy instructions, persona fluff, or examples that no longer move the eval score. Stop when improvements plateau or hit a non-prompt bottleneck.

### `SYSTEM:` Mode Extra Package (Include When Helpful)
In `SYSTEM:` mode, right after the Enhanced System Prompt, optionally add:
- **ملاحظات التكييف بين الموديلات (Adapter Notes):** 1–3 brief lines if porting across OpenAI / Claude / Gemini.
- **اختبارات تحقق سريعة (Mini Eval Checklist):** 3–5 concrete test cases (happy path + edge cases + failure/refusal trap) the user can run to verify the prompt actually holds up.
