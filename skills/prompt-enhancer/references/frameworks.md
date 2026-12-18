# Intent-Based Frameworks & Specialized Templates

Adapted from `ckelsoe/prompt-architect` (MIT) and `nidhinjs/prompt-master` (MIT). Load when selecting a structured framework for complex tasks or applying a specialized prompt template.

> **Important Emission Rule:** Use frameworks internally to ensure zero missing dimensions, then **strip scaffolding labels** (`BEFORE:`, `NARROWING:`, `BRIDGE:`) from the final prompt unless clean headings genuinely improve clarity. Never print framework names inside the emitted prompt.

---

## Part 1: Intent-Based Framework Selector

Pick the **simplest** framework that covers the task's actual gaps. Combine at most **two** frameworks only when a task genuinely has two separable phases (e.g., *Create + Critique*).

### A. CREATE — New Content, Specs, or Artifacts
| Task Signal | Framework | Core Slots |
|-------------|-----------|------------|
| Ultra-simple one-off | **APE** | Action, Purpose, Expectation |
| Simple expertise task | **RTF** | Role, Task, Format |
| Simple situational task | **CTF** | Context, Task, Format |
| Role + context + outcome | **RACE** | Role, Action, Context, Expectation |
| Audience, tone & style are critical | **CO-STAR** | Context, Objective, Style, Tone, Audience, Response |
| Multi-step procedure/methodology | **RISEN** | Role, Instructions, Steps, End Goal, Narrowing |
| Creative / multiple variants needed | **CRISPE** | Capacity+Role, Insight, Statement, Personality, Experiment |
| Business deliverable with KPIs | **BROKE** | Background, Role, Objective, Key Results, Evolve |
| Strict rules + Do/Don't compliance | **TIDD-EC** / **CARE** | Task, Instructions, Do, Don't, Examples, Context |
| Structured data transformation | **RISE-IE** | Role, Input data, Steps, Expected output format |
| Style-matched content from samples | **RISE-IX** | Role, Instructions, Steps, Reference Examples |

### B. TRANSFORM — Rewrite, Refactor, Summarize, Compress
| Task Signal | Framework | Core Idea |
|-------------|-----------|-----------|
| Rewrite / refactor / convert | **BAB** | Current state (Before) → Desired state (After) → Transformation rules (Bridge) |
| Fixed-length high-density summary | **Chain of Density** | Iteratively pack missing key entities into a fixed word budget |
| Shorten toward target length | **Iterative Compression** | Progressive tightening while preserving core meaning |
| Outline first, then expand | **Skeleton of Thought** | Draft concise skeleton first, then expand each section cleanly |
| Iterative polish | **Self-Refine** | Draft → Critique against explicit rubric → Revise |

### C. REASON — Analysis, Debugging, Math, Decisions
| Task Signal | Framework | Core Idea |
|-------------|-----------|-----------|
| Logic, math, or engineering trade-offs | **Auditable Reasoning** | Require Conclusion, Assumptions, Decision Criteria, Evidence, Verification Checks, and Remaining Uncertainty (never hidden CoT) |
| Needs first-principles framing first | **Step-Back** | Abstract the governing principles/concepts first, then apply them to the specific problem |
| Ordered multi-hop dependencies | **Least-to-Most** | Decompose into ordered subproblems and solve sequentially |
| Calculation / structured variables | **Plan-and-Solve** | Extract variables/constraints explicitly → plan formula/steps → compute & verify |
| Verify no implicit conditions missed | **RCoT** | Reconstruct every constraint/unit/edge case from the problem and check the answer against each |

### D. CRITIQUE — Review, Stress-Test, Verify
| Task Signal | Framework | Core Idea |
|-------------|-----------|-----------|
| Audit against explicit standard/spec | **CAI Critique-Revise** | Check draft against explicit principles/requirements, list violations, revise |
| Find strongest counterarguments | **Devil's Advocate** | Steelman the strongest objections to a plan, thesis, or decision |
| Anticipate project failure modes | **Pre-Mortem** | Assume the project failed 6–12 months from now; identify root causes, early warning signs, and mitigations |
| Fact-check hallucination-prone claims | **Chain-of-Verification** | List factual claims → generate verification questions → verify independently → revise draft |

### E. CLARIFY / RECOVER / AGENTIC
- **CLARIFY (vague goal):** **Reverse Role Prompting (AI-Led Interview)** — Instruct the AI to ask targeted clarifying questions first (one at a time or in a short batch) before producing the deliverable.
- **RECOVER (have output, need prompt):** **RPEF (Reverse Prompt Engineering)** — Analyze an output's structure, tone, constraints, and implicit rules to reconstruct the prompt that reliably reproduces it.
- **AGENTIC (tools, files, browser):** **ReAct + Stop Conditions** — Starting state, target state, allowed/forbidden actions, milestone evidence, verification commands, and human-approval gates.

### High-Value Hybrid Combinations (Max 2 Phases)
- **CO-STAR + Self-Refine:** High-stakes writing/comms that must survive tough review.
- **RISEN + ReAct:** Multi-step technical procedure executed with tools.
- **BROKE + Devil's Advocate / Pre-Mortem:** Executive proposals or strategy memos facing skeptical stakeholders.

### Composable Layer: Few-Shot Examples
When strict formatting, classification, extraction, or exact tone matching matters, layer **2–5 real input→output examples** inside `<examples><example>...</example></examples>` right before the final task instruction. Only use real examples supplied by the user or directly grounded in their material (include at least one edge case when possible).

---

## Part 2: Specialized Templates

### Template 1 — Auditable Reasoning (Decisions, Debugging, Analysis)
```text
[Clear problem statement + context/data on top]

Walk through and return:
1. Recommendation / Conclusion (direct, no hedging)
2. Key Assumptions
3. Analysis & Evidence against the stated criteria
4. Verification Checks performed
5. Biggest Risk / Remaining Uncertainty (the main reason this conclusion could be wrong)

Keep the rationale concise and decision-relevant.
```

### Template 2 — Code File-Scope Edit (Cursor / Windsurf / Targeted Coding)
```text
Target: `[exact/path/to/file.ext]` -> `[function or component name]`

Current Behavior:
[Concrete description of what the code does today]

Desired Change:
[Exact new behavior and edge cases to handle]

Scope & Constraints:
- Modify ONLY `[target function/file]`. Do NOT touch `[forbidden files/modules]`.
- Stack: [language/framework versions]. Do not add new dependencies.
- Preserve existing public interfaces and type signatures.

Done When:
- [Observable test/behavior check 1]
- [Observable test/behavior check 2]
```

### Template 3 — Autonomous Coding Agent Task Brief (Antigravity / Claude Code / Codex / Cline)
```text
## Objective
[One concrete sentence stating what to build/fix and why.]

## Starting State & Context
[Current repo structure, relevant files, stack, prior decisions, and anything already tried that failed.]

## Target State
[Specific files/behavior that must exist when finished.]

## Scope Boundaries
- Work only in: [allowed paths]
- Do NOT touch: [forbidden paths, e.g., .env, migrations, unrelated modules]
- Deliver only what was requested—do not add unrequested features or refactors.

## Acceptance Criteria & Verification
- [ ] [Binary check 1 + exact test/build command]
- [ ] [Binary check 2]

## Action Boundaries & Stop Conditions
- Proceed with reversible in-scope reads, edits, and tests.
- Stop and ask before: deleting files, adding dependencies, changing DB schemas, pushing/deploying, or if the same error cannot be resolved in 2 attempts.
- Report changed files and actual verification output when done.
```

### Template 4 — Carry-Forward Context Block (Multi-Session Continuity)
Place in the **first 30%** of the prompt when continuing previous work:
```text
## Context (Carry Forward)
- Stack & tools locked: ...
- Architecture/design decisions already made: ...
- Hard constraints: ...
- Already tried and failed (do not repeat): ...
```

### Template 5 — Prompt Decompiler (`DECOMPILE:` Mode)
Use when the user pastes an existing prompt to **break down**, **simplify**, **split**, or **adapt** it for another tool:
- **Break Down:** Map Role, Objective, Context, Constraints, Format, and Weaknesses → deliver fixed rewrite.
- **Simplify:** Strip redundant/conflicting lines without losing signal → deliver tighter version + token/clarity diff.
- **Split:** When one prompt mixes independent goals or exceeds single-pass complexity → split into numbered sequential prompts where each output feeds the next.
- **Adapt:** Translate syntax & conventions from `[source tool]` to `[target tool]` while preserving intent + list key adaptations made.
