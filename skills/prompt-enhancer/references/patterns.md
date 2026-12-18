# Prompt Failure Patterns & Symptom-to-Fix Checklist

Adapted from `nidhinjs/prompt-master` (MIT) and `getsentry/skills/prompt-optimizer` (Apache-2.0). Use this reference to diagnose weak drafts or repeatedly failing prompts.

---

## Quick Symptom → Fix Mapping (When an Existing Prompt Fails)

| Observed Symptom | Most Likely Root Fix |
|------------------|----------------------|
| Output format drifts | Add an explicit output contract or 2–3 structurally consistent examples |
| Model guesses instead of verifying | Add grounding rules, tool-use criteria, or `"verify facts before acting"` |
| Agent stays too passive | State default action bias explicitly (when to act vs when to ask) |
| Agent is too aggressive / breaks things | Add explicit scope locks, forbidden paths, and ask-first escalation gates |
| Output is bloated or generic | Strip persona fluff, tighten output sections, set concrete length/density bounds |
| Model uses mock/placeholder shortcuts | Add Realness Invariants requiring real computation, real state, and end-to-end verification |
| Long prompt behaves inconsistently | Remove duplicate/conflicting rules, assign one owner per rule, separate context from directives |
| Long input causes drift/hallucination | Place long source material at the top, query at the bottom, require quote extraction first |
| Works on one model family, fails on another | Keep a clean portable base and isolate only the failing behavior in a short family adapter |

---

## 37 Diagnostic Failure Patterns (6 Categories)

### 1. Task Patterns
| # | Pattern | Weak Example | Fix |
|---|---------|--------------|-----|
| 1 | **Vague task verb** | "help me with my code" | "Refactor `getUserData()` to use `async/await` and return typed errors on `null`" |
| 2 | **Unrelated tasks bundled** | "fix login and write a sales email" | Split unrelated deliverables; combine only tasks sharing one completion contract |
| 3 | **No success criteria** | "make it better" | "Done when unit tests pass and null inputs return a typed error without throwing" |
| 4 | **Over-permissive agent** | "do whatever it takes" | Explicit Allowed Actions + Forbidden Actions + human-approval gates |
| 5 | **Emotional symptom vs fault** | "it's totally broken, fix everything" | "Throws uncaught `TypeError` at `auth.ts:43` when `user` is `null`" |
| 6 | **Build-the-whole-thing in one shot** | "build my entire SaaS app" | Split sequentially: Prompt 1 (architecture), Prompt 2 (core module), Prompt 3 (tests/polish) |
| 7 | **Implicit reference** | "now add the other thing we discussed" | Restate the exact requirement explicitly—never assume implicit recall |

### 2. Context Patterns
| # | Pattern | Weak Example | Fix |
|---|---------|--------------|-----|
| 8 | **Assumed prior knowledge** | "continue where we left off" | Prepend a compact Carry-Forward Context block with locked decisions |
| 9 | **Missing background** | "write a cover letter" | State role, domain, experience, concrete achievements, and audience context |
| 10 | **Forgotten stack** | New prompt contradicts prior tech choice | Lock language, framework, versions, and architecture explicitly |
| 11 | **Hallucination invite** | "what do studies say about X?" | Require verified sources only; explicitly mark uncertain claims instead of guessing |
| 12 | **Undefined audience** | "write something for users" | Define reader technical level, skepticism, and desired action |
| 13 | **Omitted failed attempts** | *(blank)* | State: "Already tried X; failed because Y. Do not suggest X." |

### 3. Format & Signal Patterns
| # | Pattern | Weak Example | Fix |
|---|---------|--------------|-----|
| 14 | **Missing output contract** | "explain this concept" | Specify exact structure (e.g., 1-sentence TL;DR + 3 bullets + comparison table) |
| 15 | **Implicit length** | "write a summary" | Define concrete length bounds (e.g., "150–200 words" or "3 sentences") |
| 16 | **Theatrical persona instead of rules** | "You are a 10x ninja genius" | Replace flattery with concrete domain criteria, voice rules, and deliverable specs |
| 17 | **Vague aesthetic adjectives** | "make it modern and clean" | Anchor to concrete visual/structural rules (hierarchy, palette, spacing, anti-clutter) |
| 18 | **No exclusions (Image/Media AI)** | "portrait of a woman" | Add explicit negative constraints and concrete lighting/composition bindings |
| 19 | **Wrong visual grammar** | Code-like instructions or "8k masterpiece" filler | Use declarative visual grammar: subject, attributes, spatial layout, lighting, camera |

### 4. Scope Patterns
| # | Pattern | Weak Example | Fix |
|---|---------|--------------|-----|
| 20 | **No scope boundary** | "fix my app" | "Modify only login validation in `src/auth.ts`. Do not touch other modules." |
| 21 | **No stack/dependency bounds** | "build a React table" | Lock framework, TypeScript strictness, styling system, and no unapproved packages |
| 22 | **No stop condition for agents** | "implement the feature" | Define stop conditions, checkpoints, and escalation triggers |
| 23 | **No file/symbol anchor for IDE AI** | "update the login function" | Name exact repo-relative path and function/component symbol |
| 24 | **Wrong prompt shape for tool** | Chat prose pasted into Cursor/ComfyUI | Route to target tool's native structure (`references/tool-routing.md`) |
| 25 | **Dumping unrelated codebase** | Pasting entire repo | Reference exact relevant paths and interfaces only |

### 5. Reasoning & Verification Patterns
| # | Pattern | Weak Example | Fix |
|---|---------|--------------|-----|
| 26 | **No audit contract for decisions** | "which option is better?" | Request recommendation, assumptions, decision criteria, evidence, and biggest risk it could be wrong |
| 27 | **Requesting hidden CoT** | "show your private chain of thought" | Remove it; request concise rationale, assumptions, evidence, and verification results |
| 28 | **Expecting cross-session memory** | "remember our DB schema" | Bake schema inline (Case A) or instruct AI to ask for it (Case B) |
| 29 | **Contradictory / duplicated rules** | Conflicting rules across sections | Resolve priority order; give each rule one canonical owner |
| 30 | **No grounding rule on long docs** | "summarize contract risks" | Place document on top; require exact supporting `<quotes>` before analysis |

### 6. Agentic & Realness Patterns
| # | Pattern | Weak Example | Fix |
|---|---------|--------------|-----|
| 31 | **No starting state** | "build a REST API" | State existing repo layout, installed deps, and entry points |
| 32 | **No target state** | "add auth" | Specify exact endpoints, files, middleware, and observable behavior when done |
| 33 | **Silent autonomous run** | No progress/evidence requirement | Require milestone updates, changed-file summary, and actual command/test output |
| 34 | **Unlocked filesystem** | No forbidden paths | Explicitly list writable paths and forbidden files (`.env`, migrations, lockfiles, CI) |
| 35 | **No human-approval gate** | Agent runs irreversible actions alone | Add: "Stop and ask before deleting files, altering DB schemas, installing deps, or pushing" |
| 36 | **Allows fake/mock shortcuts** | "make a working dashboard" | Require real computation, real state updates, and runtime verification with zero console errors |
| 37 | **Context rot in long sessions** | Repeating corrections over stale chat | Start a fresh session for unrelated tasks or compact into a Carry-Forward Context block |
