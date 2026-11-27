---
name: whisper
description: Build visually distinctive, high-craft websites by dispatching parallel scout subagents to inspect live popular or award-winning websites and extract exact visual, lighting, background, motion, and micro-interaction techniques into a unified design system and QA-verified build. Use whenever the user mentions "whisper", asks to build a site by scouting live references, wants to reverse-engineer real animations, shaders, lighting, backgrounds, or UI effects from specific URLs, or requests a custom high-craft website inspired by live sites.
---
# Whisper

Whisper builds expressive, production-grade websites by dispatching parallel scout subagents to inspect live reference sites, extracting exact visual and motion mechanics as verified technical specs, locking a unified Design Contract before coding, and validating the final build visually in a headless browser.

## When to Use

- The user invokes "whisper" or asks to use the Whisper workflow.
- The user wants a visually distinctive website built from real techniques harvested from popular or award-winning live sites rather than generic templates.
- The user provides 1-3 donor URLs ("take the hero lighting from here, cards from there") or asks to scout strong live references in a specific niche first.

## Environment Boundary

Keep online research and offline build/QA strictly separated:

- **Online Phase (Steps 1-2):** Use web search, web browse, and (only when necessary) targeted browser actuation to inspect live donor sites. Never run `curl`, `wget`, or network fetches inside the offline VM sandbox.
- **Offline Phase (Steps 3-5):** Author code, serve the site locally, run headless browser QA, and inspect PNG screenshots inside the VM sandbox. Use image generation tools outside the VM when photographic or editorial visuals are required.

## Steps

### 1. Define Brief and Select Donor Sites

Clarify or confirm the site's goal, audience, aesthetic direction, and 2-3 live donor websites (maximum 4).

- **Donor mode:** If the user provides URLs, use them directly and note which visual qualities to look for on each site.
- **Auto-scout mode:** If no URLs are given, run targeted web searches across design showcases (Awwwards, Godly, Lapa.ninja, Curated.design) and standout product sites in the target niche to select 2-3 live, reachable URLs with distinct craft.
- **Pre-flight reachability:** Confirm each selected donor URL is valid and accessible before dispatching scouts.

### 2. Dispatch Parallel Scout Subagents

Use a strict **1 scout = 1 donor URL** model (2-3 subagents in parallel) so scouts never collide or duplicate work. Each scout inspects all 4 visual layers on its assigned donor URL:

1. **Atmosphere & Hero:** First-screen composition, background layers (mesh gradients, SVG noise, grids, radial glows, shaders), lighting, contrast, and display type hierarchy.
2. **Motion & Scroll:** Scroll-driven behavior (sticky storytelling, parallax, staggered reveals, marquees), transition durations, easing curves, and choreography.
3. **Surface & Micro-UI:** Cards, buttons, navigation, 1px gradient borders, glassmorphism, cursor-tracking spotlights, magnetic buttons, and hover/focus states.
4. **Layout & Rhythm:** Section pacing, grid structure (Bento, editorial asymmetry), spacing scale, visual anchors, and footer architecture.

#### Tiered Inspection Strategy

Prevent confirmation fatigue by escalating tools in order:

- **Tier 1 (Default, zero confirmation prompts):** Scouts use web search and web browse to inspect live HTML, CSS rules, linked stylesheets, and public teardowns or case studies of the site.
- **Tier 2 (Targeted fallback, max 1 browser session):** Use interactive browser actuation ONLY if Tier 1 cannot capture a critical dynamic effect on one key donor. Never launch 3-4 parallel browser agents at once.

#### Subagent Orchestration Rules

- Subagents cannot see parent conversation history and cannot spawn nested subagents. Every scout prompt must be 100% self-contained.
- Dispatch all scouts in a single parallel turn.
- Whenever any scout update arrives, proactively check ALL dispatched scouts via `conversations:list` (`only_return_subagents: true`) and wait until every scout completes before reading all outputs and moving to Step 3.

#### Fallback Protocol for Blocked or Opaque Sites

When a donor returns HTTP 403/Cloudflare, an empty SPA shell (`<div id="root"></div>`), or obfuscated WebGL/minified canvas code, execute this sequence:

1. Search for technical teardowns, engineering posts, Codrops/CodePen recreations, or public GitHub demos of that exact site or effect (e.g., `"<site> CSS animation breakdown"`, `"<site> hero shader teardown"`).
2. If still opaque and essential, run 1 targeted browser inspection on that single donor to observe live scroll and hover behavior.
3. If still inaccessible, swap the donor for a reachable reference with comparable visual craft.
4. **Zero-hallucination rule:** Never invent unseen CSS properties, bezier curves, or shader uniforms. Mark any reconstructed approximation as `INFERRED` with its reasoning, or drop the pattern.

#### Scout Prompt Template

Populate and pass this self-contained template to each scout subagent:

```text
Role: Visual Craft Scout for <DONOR_URL>
Target Project Context: <TARGET_DOMAIN_AND_GOAL>
Assigned TECH-ID Prefix: <PREFIX, e.g., TECH-1A, TECH-1B, TECH-1C>
Priority Focus Notes: <USER_OR_BRIEF_HINTS>

Instructions:
1. Inspect <DONOR_URL> using Tier 1 tools (web browse + targeted web search for stylesheets or teardowns). Do NOT launch a browser agent unless explicitly instructed.
2. If <DONOR_URL> returns 403, Cloudflare block, empty SPA root, or obfuscated WebGL, follow the fallback protocol: search for technical teardowns, engineering case studies, or public demos of that exact effect. Never fabricate unseen parameters.
3. Inspect all 4 layers (Atmosphere & Hero, Motion & Scroll, Surface & Micro-UI, Layout & Rhythm) and extract 2-4 high-impact, reusable techniques.
4. Return ONLY structured Technique Specs using the exact schema below.

Technique Spec Schema:
- TECH-ID: <PREFIX>-01
- Source URL: <exact inspected page or teardown URL>
- Verification Status: OBSERVED | INFERRED (use INFERRED only if parameters were reconstructed; explain why)
- Layer: Atmosphere | Motion | Surface | Layout
- States:
  - at-rest: <exact visual state>
  - on-scroll: <trigger threshold, sticky/parallax/reveal behavior>
  - on-hover / pointer: <cursor tracking, border glow, transform>
- Technical Recipe: <exact numeric CSS/JS/SVG/Shader values: hex/rgba, blur px, gradient stops, CSS vars --x/--y, cubic-bezier, ms durations, feTurbulence params, or canvas math>
- Inspection Evidence: <concrete CSS selector, computed rule, DOM snippet, or quoted teardown proof>
- Target Placement: <suggested section/component on target site>
```

### 3. Lock the Design Contract Before Coding

Before writing a single line of HTML, CSS, or JS, synthesize all scout Technique Specs into a unified **Design Contract**. Donor patterns are mechanics to re-skin into one cohesive visual identity, never fragments pasted together raw.

Lock these 4 contract blocks first:

1. **Token & Layer Stack:** Exact CSS custom properties for background, surface, border, text, and accent colors (hex/rgba), border-radius scale, elevation/glow rules, and z-index layers (background canvas/noise, ambient glows, main content, sticky header, overlays).
2. **Typography Scale:** 1-2 font families with explicit `clamp()` sizes for display, headings, and body, line-heights, letter-spacing, and offline system fallbacks.
3. **Motion Budget:** Shared easing curves, duration tokens, scroll reveal thresholds, and the **one-focal-effect rule** (allow at most 1-2 standout visual or motion effects per viewport).
4. **Traceability Matrix:** Map every adopted `TECH-ID` before coding and explicitly list discarded specs so nothing is silently dropped:

| TECH-ID | Source URL | Status | Target Section | Implementation Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| TECH-1A | https://... | OBSERVED | Hero | Radial glow + SVG feTurbulence overlay |

#### Anti-AI-Slop Rules

Reject default generic aesthetics and enforce craft discipline:

- No cliché default purple-blue hero gradients, generic neon cyan-on-black themes, or unmotivated glassmorphism plastered on every card.
- No uniform 3-column icon-box grids with identical card heights when editorial asymmetry or varied Bento rhythm serves the content better.
- No lorem ipsum, fake testimonials, or stubbed effects (`// TODO: add shader`).
- **No silent downgrades:** Every `TECH-ID` in the Traceability Matrix must be faithfully built with its specified mechanics, never quietly swapped for a basic `opacity: 0 -> 1` fade.

### 4. Build Self-Contained Code and Visual Anchors

Implement the complete, self-contained website (HTML/CSS/JS or React, matching the user's request or standard web-app workflow).

#### Visual Anchors Strategy

Never hotlink third-party copyrighted media, donor CDN assets, or proprietary fonts. Choose the right self-contained anchor for each visual slot:

- **Procedural SVG / Canvas 2D / WebGL Shaders:** Use for architectural grids, film grain (`feTurbulence`), animated mesh gradients, interactive particle or wave fields, and clean vector diagrams.
- **Generated Imagery:** Use the image generation tool for editorial photography, product hero renders, bespoke illustrations, or textured studio visuals where pure geometry would feel sterile. Save and reference locally so offline rendering works cleanly.
- **Offline-Safe Typography:** Pair expressive web fonts (when online viewing is expected) with carefully matched local/system fallback stacks (such as `'Space Grotesk', 'Helvetica Neue', system-ui, sans-serif` or `'Newsreader', Georgia, serif`) so local headless rendering preserves proportion and hierarchy even without internet access.

#### Engineering & Accessibility Standards

- Animate GPU-composited properties (`transform`, `opacity`, CSS custom properties) instead of layout-thrashing properties (`top`, `left`, `width`, `height`).
- Throttle pointer and scroll handlers with `requestAnimationFrame` and clean up observers/listeners properly.
- Honor `@media (prefers-reduced-motion: reduce)` and maintain WCAG AA text contrast (at least 4.5:1 for body text, 3:1 for large display text).
- Cross-check the finished code against the Design Contract Traceability Matrix to verify every `TECH-ID` is implemented.

### 5. Visual QA Loop in VM and Final Delivery

Never ship unverified code. Execute a concrete visual QA loop inside the VM sandbox before presenting the deliverable:

1. **Serve locally:** Start a local HTTP server in the output directory (e.g., `python3 -m http.server 8765`).
2. **Capture & Assert via Headless Browser:** Run a headless Chromium/Playwright script against `http://127.0.0.1:8765` to:
   - Capture desktop (`1440x900`) screenshots at top (`y=0`) and scrolled states (40% and 80% of page height) so scroll reveals and lower sections are visible.
   - Capture mobile (`390x844`) screenshots at top (`y=0`) and mid-scroll.
   - Assert zero `console.error` and zero uncaught `pageerror` events.
   - Assert zero horizontal overflow (`document.documentElement.scrollWidth <= window.innerWidth`) on both desktop and mobile viewports.
   - Verify all local `<img>` assets loaded (`naturalWidth > 0`) and interactive states (hover/focus/nav menu) run without errors.
3. **Visual Inspection:** Open every captured PNG using `view_file` and inspect layout alignment, typography hierarchy, contrast, clipped elements, stuck hidden reveals, and mobile spacing.
4. **Fix & Re-Verify:** If any error or visual defect appears, fix the code, re-run the headless capture and assertions, and re-inspect the updated PNGs until clean. Stop the local server and remove temporary QA screenshots afterward.

#### Final Delivery Format

- Present the finished website file via `google:show_file` (or the format requested by the user).
- Include a concise **Technique Attribution Table** in the final response listing each implemented `TECH-ID`, Source URL, Status (`OBSERVED` or `INFERRED`), and exact section/component where it was applied.

## Gotchas

- **Vague scout reports:** If a scout returns adjectives ("sleek dark hero with smooth animations") instead of numeric recipes and inspection evidence, reject the vague item or re-scope to concrete visible rules. Never guess missing parameters.
- **Effect overload:** Stacking multiple heavy `backdrop-filter` blurs, WebGL canvases, and continuous scroll listeners degrades frame rate. Enforce the one-focal-effect rule per viewport.
- **Confirmation fatigue:** Running 3-4 browser agents in parallel forces repeated user approvals. Keep scouts on Tier 1 (`search`/`browse`) by default and reserve browser actuation for at most 1 critical fallback.
- **Offline font and asset drift:** External CDNs fail in offline sandboxes. Always verify rendered screenshots in the VM and ensure system font fallbacks and local assets look intentional.
