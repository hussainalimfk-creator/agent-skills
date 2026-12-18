# Agent Skills

Personal collection of reusable **Agent Skills** following the open [`SKILL.md`](https://agentskills.io) standard — compatible with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, **Gemini CLI**, and any Agent Skills-compatible tool.

---

## Available Skills

| Skill | Version | Description |
| :--- | :--- | :--- |
| [`prompt-enhancer`](./skills/prompt-enhancer/SKILL.md) | `2.0.0` | Upgrades rough ideas, vague drafts, and system/agent prompts into high-signal, copy-ready prompts calibrated for 2026 and future frontier AI models. Diagnoses real failure risks & blind spots in Arabic while generating the enhanced prompt in the input language. |

---

## Quick Install

### Option 1 — Universal Agent Skills CLI (Recommended)
Install directly into Antigravity, Claude Code, Cursor, Codex, Gemini CLI, and more:

```bash
npx skills add hussainalimfk-creator/agent-skills --skill prompt-enhancer
```

### Option 2 — GitHub CLI (v2.90+)
```bash
gh skills install hussainalimfk-creator/agent-skills prompt-enhancer
```

### Option 3 — Manual Git Clone
Clone once and copy (or symlink) the desired skill folder into your tool's skills directory:

```bash
git clone https://github.com/hussainalimfk-creator/agent-skills.git
```

| Tool | Global Skills Path | Project-Specific Path |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/prompt-enhancer` | `.agents/skills/prompt-enhancer` |
| **Claude Code** | `~/.claude/skills/prompt-enhancer` | `.claude/skills/prompt-enhancer` |
| **Cursor / Codex / Gemini CLI** | `~/.agents/skills/prompt-enhancer` | `.agents/skills/prompt-enhancer` |

### Option 4 — Web Chat UIs (ChatGPT / Claude.ai / Gemini)
Paste the contents of [`skills/prompt-enhancer/SKILL.md`](./skills/prompt-enhancer/SKILL.md) into **Custom Instructions**, **Project Instructions**, or a **Gem**.

---

## Using `prompt-enhancer`

Trigger it naturally in Arabic or English:
- `حسن هذا البرومبت: ...`
- `شوف شنو ناقص بهذا البرومبت: ...`
- `Improve this prompt: ...`

### Optional Mode Shortcuts
- **`SHORT:`** — Compact, fast rewrite with 1–2 lines explaining the key fix.
- **`DEEP:`** — Full failure-risk audit, realness invariants, domain anti-patterns, verification loop, and multi-prompt split if needed.
- **`INTERVIEW:`** — Surfaces top blind spots and asks 3–5 targeted questions before drafting the final prompt.
- **`SYSTEM:`** — Production `system` / `developer` / agent prompt architecture (layering, tool policy, external file inventory, and a mini eval checklist).
- **`DECOMPILE:`** — Breaks down, tightens, splits, or adapts an existing prompt across AI tools/providers.

---

## Structure

```text
agent-skills/
├── LICENSE
├── NOTICE.md
├── README.md
└── skills/
    └── prompt-enhancer/
        ├── SKILL.md
        └── references/
            ├── frameworks.md
            ├── patterns.md
            ├── system-and-evals.md
            └── tool-routing.md
```

---

## License & Attribution

Licensed under the [MIT License](./LICENSE). See [NOTICE.md](./NOTICE.md) for open-source acknowledgments.
