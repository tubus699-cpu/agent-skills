# Agent Skills: `whisper` & `tribunal`

Two production-grade AI agent skills for building and polishing high-craft websites:

- **`whisper`** (`skills/whisper/SKILL.md`) - Builds visually distinctive websites by dispatching parallel scout subagents to inspect live reference sites, extract exact visual/lighting/motion techniques as verified `Technique Spec` cards, lock a unified Design Contract, and run a headless browser visual QA loop.
- **`tribunal`** (`skills/tribunal/SKILL.md`) - Runs an iterative adversarial courtroom loop ("Design Court") between a strict **Designer-Judge** (70% aesthetics/UX, 30% code, issuing Prison sentences or BTC fines) and a **Defense Attorney-Developer** until fines reach `0.0000 BTC`.

## Quick Install

### Option 1: One-line CLI (`npx skills`)

Install both skills at once:

```bash
npx skills add tubus699-cpu/agent-skills
```

Or install a single skill:

```bash
npx skills add tubus699-cpu/agent-skills --skill whisper
npx skills add tubus699-cpu/agent-skills --skill tribunal
```

### Option 2: Tell your AI directly

Paste this prompt into Gemini, Claude Code, Cursor, Codex, or any Agent Skills-compatible AI:

> Подключи скиллы `whisper` и `tribunal` из репозитория `https://github.com/tubus699-cpu/agent-skills`

Or in English:

> Install the `whisper` and `tribunal` skills from `https://github.com/tubus699-cpu/agent-skills`

## Repository Structure

```text
.
├── README.md
└── skills/
    ├── tribunal/
    │   ├── SKILL.md
    │   └── references/
    │       ├── court-protocol.md
    │       ├── judge-codex.md
    │       └── lawyer-playbook.md
    └── whisper/
        └── SKILL.md
```
