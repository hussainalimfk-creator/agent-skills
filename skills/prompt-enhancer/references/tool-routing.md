# Multi-Tool & Cross-Family Prompt Routing Guide (Future-Proof)

Adapted from `getsentry/skills/prompt-optimizer` (Apache-2.0), `nidhinjs/prompt-master` (MIT), and `github/awesome-copilot` (MIT). Keeps guidance durable at the **model-family and workflow level** rather than brittle version slugs. Load only when targeting a specific family or AI tool.

---

## 1. Cross-Family Adapter Rules (Future-Proof Base)

- **Write a provider-agnostic base first**; specialize only the layer where a model family genuinely behaves differently.
- **Never transport reasoning-model quirks blindly** onto non-reasoning models (or vice versa).
- **Never hardcode obsolete sampling/thinking knobs inside copyable chat prompts**—put API or runtime surface notes *outside* the prompt block when relevant.
- **Re-verify when switching model families or major snapshots** if the prompt runs in production.

---

## 2. Frontier LLM Families

### General Frontier LLM Chat (Default when no tool is named)
- State concrete deliverables, constraints, and scope literally ("apply to every section, not just the first").
- Explain the *why* behind non-obvious constraints; prefer positive framing while preserving explicit prohibitions.
- Place long source documents at the top, instructions at the bottom; ask for quote-grounding on long-document analysis.
- Use XML tags (`<context>`, `<constraints>`, `<examples>`, `<output_format>`) or clean headings only when sections multiply.

### Native Reasoning / Thinking Models (OpenAI o-series / GPT reasoning modes, DeepSeek-R1, Gemini thinking, Claude adaptive thinking, Qwen thinking)
- **Keep instructions lean, direct, and outcome-focused.**
- **NEVER** add `"think step by step"`, hidden chain-of-thought requests, or elaborate manual reasoning scaffolds—they add noise and often degrade reasoning-native models.
- State exact Goal, Context, Constraints, Acceptance Criteria, and Output Contract.
- Prefer zero-shot first; add few-shot examples only when strict format or edge-case behavior requires them.
- For models that emit visible `<think>` blocks (e.g., DeepSeek-R1, Qwen thinking, MiniMax), add *"Output only the final answer without reasoning tags"* if the user wants clean final output only.

### Anthropic Claude Family
- Clear, direct, literal instructions outperform vague hints; explain *why* a rule exists so Claude generalizes accurately.
- XML tags (`<context>`, `<constraints>`, `<examples>`, `<output_format>`) are high-leverage when mixing instructions, evidence, and examples.
- Place long documents above the query; request supporting `<quotes>` first for grounded long-doc analysis.
- 3–5 diverse examples lock strict format or tone effectively.
- For API tool use: keep tool schemas in native `tools` definitions and keep the prompt focused on **tool policy** (when/why/whether to invoke, progress updates, escalation).

### OpenAI GPT Family (ChatGPT, Codex, Responses API)
- Front-load **Goal, Context, Constraints, Actions/Approvals, Done criteria, and Output contract**.
- Keep prompts concise; omit unused sections.
- For non-reasoning / fast deterministic tiers, spell out logic, schema, and format examples more explicitly than for reasoning tiers.
- Keep surface/API settings (reasoning effort, verbosity) outside the copyable prompt text.

### Google Gemini Family
- Excels at long-context and multimodal inputs—place full source material upfront.
- Include explicit format locks with a short, structurally consistent example when strict output shape matters; prefer positive demonstrations over anti-pattern-only examples.
- For factual/citation tasks, require explicit grounding (*"Cite only verified facts or provided sources; mark anything uncertain as `[uncertain]`"*).
- Let dynamic/tunable thinking handle reasoning depth natively; break overly sprawling workflows into cleanly scoped steps if one giant prompt drifts.

### Grok / xAI
- Structure around Goal, Context/Input, Constraints, Search/Tool requirements, and Done criteria.
- For current events or live info, explicitly require Web Search / X Search and inline citations.
- Keep stable instructions at the front for prompt-cache reuse.

### Local / Open-Weight Models (Ollama, Llama, Mistral, Qwen Instruct)
- Shorter, flatter prompts outperform deeply nested hierarchies.
- Be extra explicit on format and constraints; place core behavioral framing cleanly in the system prompt.
- For **Ollama**, add an optional 1-line external note on Modelfile system prompt / temperature (`~0.1` deterministic coding, `~0.7` creative) only when helpful.

---

## 3. Coding & Autonomous Agentic Tools

> Always include the **Agentic Safety Notice** when generating prompts for tools with real filesystem, terminal, or browser access.

### Antigravity (Agent-First IDE & Remote Agents)
- **Outcome-driven specs:** define target behavior, invariants, acceptance criteria, and verification checks instead of micromanaging clicks.
- Ask for an artifact/plan review before big multi-file changes.
- Specify real verification (unit/integration tests, build/typecheck, or browser verification at mobile `375px` and desktop `1440px` viewports).
- Include explicit autonomy boundaries (*"Ask before destructive commands, deleting files, or pushing to remote"*).
- Scope to one cohesive deliverable per session.

### Claude Code / Codex CLI / Cline / Devin / SWE-Agent
- Front-load: **Objective, Starting State, Target State, File/Directory Scope Lock, Allowed & Forbidden Actions, Realness Invariants, Verification Commands, and Stop Conditions**.
- Lock writable vs forbidden paths (`.env`, migrations, lockfiles, CI configs).
- Include explicit human-approval stop gates (*"Stop and ask before deleting files, adding dependencies, changing DB schemas, or after 2 failed fix attempts"*).
- Forbid unrequested refactors or feature creep; require verifiable completion evidence (commands run, test results, changed-file list).

### Cursor / Windsurf
- Anchor every edit: **exact file path + function/component symbol + current behavior + desired change + do-not-touch list + stack versions**.
- Include an explicit **`Done when:`** exit condition. Split cross-cutting refactors into sequential prompts.

### GitHub Copilot (Inline Completion)
- Provide the exact function signature, typed docstring, or compact pre-code comment defining inputs, return type, edge cases, and explicit prohibitions.

### Full-Stack / UI Generators (Bolt, v0, Lovable, Figma Make, Google Stitch)
- Lock stack, component boundaries, real interactive state, and *"Do NOT add authentication, dark mode, or unrequested features"* to prevent boilerplate bloat.
- **Bolt:** separate frontend, backend, and database boundaries explicitly.
- **v0:** state explicitly if non-Next.js output is required.
- **Lovable / Google Stitch:** emphasize user flow, visual hierarchy, and design system (e.g., Material Design 3 for Stitch).
- **Figma Make:** reference exact Figma frame/component names.

---

## 4. Research & Browser Automation Agents

### Research / Multi-Agent Orchestrators (Perplexity, Manus)
- **Perplexity:** specify mode (search / compare / deep analysis), source quality, recency bounds, and mandatory citations.
- **Manus / Orchestrators:** specify final artifact format (report, spreadsheet, code), competing-hypothesis rigor, and *"Flag any data point you cannot verify."*

### Browser / Computer-Use Agents
- Describe the **outcome and hard constraints**, not click-by-click choreography.
- Include mandatory permission boundaries (*"Research only — do not purchase"*) and irreversible-action stop gates (*"Stop and ask before submitting forms, sending messages, or paying"*).

---

## 5. Visual, Video, 3D, Voice & Workflow AI

### Image AI (Midjourney, DALL-E / GPT Image, Stable Diffusion, Flux, SeeDream)
First detect: **Generate from scratch** vs **Edit an existing reference image**.
- Avoid meaningless buzzwords (`"8k masterpiece trending on artstation"`); bind explicit **subject + attributes + count + spatial layout + lighting + camera/lens + style**.
- **Midjourney:** Comma-separated descriptors + flags at end (`--ar 16:9 --style raw --no [exclusions]`).
- **DALL-E / GPT Image / Flux:** Natural declarative prose; describe foreground/midground/background; specify *"no text in image"* unless quoting exact text.
- **Stable Diffusion:** Weighted syntax `(keyword:1.2)` + mandatory Negative Prompt.
- **Reference Image Editing:** Tell user to attach the image first; describe **ONLY the delta** (what stays identical vs what changes + lighting/style consistency).
- **ComfyUI:** Always output separate `POSITIVE PROMPT` and `NEGATIVE PROMPT` blocks; adapt density to checkpoint (SD 1.5 concise vs SDXL/Flux natural language).

### Video AI (Sora, Runway, Kling, LTX Video, Luma Dream Machine)
- Direct like a cinematographer: **shot type + subject + coherent physical motion + environment + camera movement (static / slow dolly / crane / tracking) + lighting + lens/color grade + duration/pacing**.

### 3D & In-Engine AI (Meshy, Tripo, Rodin, Unity AI, Blender)
- **Text-to-3D:** `style + subject + silhouette/features + materials/textures + rigging pose (A-pose/T-pose) + export format (GLB/FBX/STL) + negative ("no base, no background, no floating parts")`.
- **Blender / Unity:** specify exact scene/object scope (*"apply to selected object only"*), coordinate scale, and script constraints.

### Voice AI (ElevenLabs / TTS)
- Specify concrete delivery controls (pacing, register, pause/emphasis markers); avoid punctuation that TTS misreads (stray ellipses or markdown).

### Workflow Automation (n8n, Make, Zapier)
- Step-by-step: **Trigger App & Event → Numbered Steps (Action + Exact Field Mapping) → Error/Retry Handling → Auth Assumptions** (*"assumes [App] credentials are configured"*).
