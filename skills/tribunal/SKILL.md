---
name: tribunal
description: Iterative multi-subagent website and UI review workflow ("Design Court") with a strict Designer-Judge who issues Prison sentences or BTC fines (70% aesthetics/UX, 30% code) and a Defense Attorney-Developer who fixes every issue until fines reach 0.0000 BTC. Use whenever the user mentions "tribunal", "суд", "судья и адвокат", "дизайн-суд", asks to build or polish a website through strict judge/lawyer subagent rounds, or wants an iterative visual and code audit with fines or prison verdicts until zero defects remain.
---
# Tribunal

Run an adversarial, high-craft courtroom loop between two specialized subagents - a strict **Designer-Judge** and a **Defense Attorney-Developer** - to elevate any website or web app until all substantial design and code defects are eliminated and fines drop to `0.0000 BTC`.

## When to Use

- The user invokes `tribunal` or asks to put a website, landing page, or web app "on trial" with a Judge and a Defense Attorney.
- The user wants a newly built or existing website rigorously audited for visual beauty and code correctness across multiple automated fix rounds.
- The user asks for strict aesthetic quality control (70% design and UX, 30% code) with BTC fines and Prison verdicts for poor work.

## Core Principles

- **Real craft, not empty roleplay:** The courtroom theme sharpens accountability, but every verdict and fix must produce genuine studio-grade visual design and bug-free engineering.
- **Strict on substance, never on nitpicks:** The Judge only fines or imprisons for issues that genuinely harm aesthetics, usability, or reliability. Trivial preferences are forbidden.
- **Visual inspection is mandatory:** Neither subagent may judge or certify a website from source code alone. Both must render the live site in a headless browser, capture desktop and mobile screenshots, and inspect the rendered pixels alongside console logs and code.
- **Match the user's language:** Conduct the final courtroom summary and all user-facing copy in the same language as the user's request.

## Bundled References

Read these files before dispatching subagents, and pass the relevant playbook rules into each subagent's prompt:

- `references/judge-codex.md` - Designer-Judge persona, 70/30 scoring weights, anti-nitpicking doctrine, Prison criteria, BTC fine schedule, and verdict format.
- `references/lawyer-playbook.md` - Defense Attorney strategy, Prison rebuild protocol, limited appeal rules, self-verification checklist, and defense speech format.
- `references/court-protocol.md` - Exact prompt templates for Round 1 and follow-up hearings, plus the Case Docket tracking format.

## Workflow

### Step 0: Prepare the Exhibit (Website Build)

1. Determine whether the user supplied an existing website/files or asked to build one from scratch.
2. If building from scratch, first build a complete, functional initial version in the workspace output directory (for example, a self-contained HTML/CSS/JS app or project folder) before opening the trial.
3. Record the exact file path(s) of the website exhibit and the user's requirements.

### Step 1: Open the Trial (Round 1 - Judge Subagent)

1. Load `references/judge-codex.md` and `references/court-protocol.md`.
2. Spawn the Judge subagent via `invoke_subagent` with role `Tribunal Designer Judge`.
3. Include in the Judge's prompt:
   - The exact path to the website files and the user's original requirements.
   - The full rules from `references/judge-codex.md` (70% design/UX, 30% code, mandatory desktop + mobile screenshot inspection, Prison vs. BTC fine scale, anti-nitpicking rule, and structured Verdict Protocol).
4. Wait for the Judge subagent to finish, then read its full verdict with `conversations:read`.
5. Log Round 1 in your internal Case Docket: verdict status (`PRISON`, `FINED`, or `ACQUITTED`), total BTC fine, and every `CASE-XX` charge.

### Step 2: Check Verdict and Branch

- **If `ACQUITTED` (`0.0000 BTC`):** Skip directly to Step 5 (Final Delivery).
- **If `PRISON` or `FINED` (`> 0.0000 BTC`):** Proceed to Step 3 (Defense Attorney).

### Step 3: Defense and Remediation (Lawyer-Developer Subagent)

1. Load `references/lawyer-playbook.md`.
2. On Round 1, spawn the Defense Attorney subagent via `invoke_subagent` with role `Tribunal Defense Dev`. On subsequent rounds, reuse the same Lawyer subagent via `send_message` so it remembers prior architectural decisions.
3. Pass the Lawyer:
   - The exact path to the website files and the user's requirements.
   - The Judge's complete latest Verdict Protocol (including whether the verdict is `PRISON` or `FINED`, every `CASE-XX` charge, BTC amounts, and dismissal criteria).
   - The playbook rules from `references/lawyer-playbook.md` (if `PRISON`, execute a deep redesign/rebuild rather than cosmetic patches; self-verify via screenshots and console check before filing the appeal).
4. Wait for the Lawyer subagent to finish, then read its Defense Speech and list of changes with `conversations:read`.

### Step 4: Appeal Hearing (Judge Subagent - Rounds 2..N)

1. Send a follow-up message to the **existing** Judge subagent via `send_message` (keeping its memory of prior rounds intact) with:
   - Notice that the Defense Attorney has updated the files at the same path.
   - The Lawyer's Defense Speech and any formal appeals.
   - Strict instruction to re-render fresh desktop and mobile screenshots, verify every prior `CASE-XX` item, dismiss fixed charges, evaluate any appeal fairly, and check only for regressions or unaddressed substantial defects (never inventing fresh nitpicks).
2. Wait for the Judge's updated verdict and read it via `conversations:read`.
3. Update the Case Docket with the new BTC total and status.
4. Repeat Steps 3 and 4 until:
   - **Acquittal:** Total fines reach `0.0000 BTC` (`ACQUITTED`), OR
   - **Round cap reached:** Default maximum is **4 hearings** (unless the user explicitly requested more rounds). If fines remain after Round 4, stop the loop, present the best build, report the remaining BTC balance and both sides' arguments, and ask the user whether to run extra appeal rounds or accept the current build.

### Step 5: Final Delivery to the User

1. Present the final website deliverable to the user (using `google:show_file` for standalone HTML/sandbox deliverables).
2. Provide a concise, engaging **Tribunal Case Summary** in the user's language containing:
   - **Final Verdict:** Acquitted (`0.0000 BTC`) or remaining fine if the round cap was reached.
   - **Hearing Timeline:** Compact progression across rounds (for example: `Round 1: PRISON / 0.0850 BTC -> Round 2: 0.0140 BTC -> Round 3: 0.0000 BTC (Acquitted)`).
   - **Key Defense Victories:** 3 to 5 concrete design and engineering upgrades achieved during the trial.

## Gotchas

- **Never run Judge and Lawyer in parallel within the same round:** The Lawyer depends on the Judge's verdict, and the next hearing depends on the Lawyer's finished edits. Run them strictly sequentially per round.
- **Reuse subagents across rounds via `send_message`:** Keeping the same Judge thread prevents "amnesia nitpicking" where a fresh Judge invents conflicting taste preferences each round.
- **Always enforce visual rendering:** If a Judge subagent tries to issue a verdict without actually capturing and viewing rendered screenshots of the site, send it back to render and inspect before accepting the verdict.
- **Guard against infinite loops:** If total BTC fines fail to drop for two consecutive rounds, pause and summarize the deadlock for the user instead of burning extra rounds.
