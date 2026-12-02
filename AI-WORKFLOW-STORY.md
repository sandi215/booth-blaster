# Best AI-Powered Workflow Story — How Booth Blaster Was Built

**Entry:** Sky's the Limit: Booth Blaster (Category 3: Event Mini Game)
**Author:** Sandi Supriatna · **Built by:** Yua, an AI agent running on Muse
**Bonus category:** Best AI-Powered Workflow Story ($1,000)

> The build story below is complete and factual. The JetBrains section
> describes only JetBrains usage that actually happened (IntelliJ IDEA
> code inspection, 2 Dec 2026).

## The short version

A single-file web game — concept, code, art, sound, testing, and docs — was
built in **one focused session of about 90 minutes**, almost entirely by an AI
agent working from a short research brief. The human's role was the part AI
can't do: the taste calls ("is this fun?", "can this win?") and the final
go-ahead. The agent's role was everything else: writing ~700 lines of working
game code, drawing all art procedurally, synthesizing all sound, building a
self-playing test bot, verifying the game in a real browser, and writing the
submission docs.

## The workflow, step by step

### 1. Research first, code second (10 min)

Before a line of code, the agent read the hackathon's Devpost page and wrote a
research brief (`RESEARCH.md`): prize structure ($6,000 per category winner +
$1,000 workflow-story bonus), rules, deadlines, judging criteria, and the
eligibility check for Indonesia. The brief also made the category call:
Category 3 (Event Mini Game) was the most agent-buildable — a web game needs
no esports data pipeline and no coaching domain knowledge.

**AI acceleration:** the research pass — reading rules, extracting the exact
prize/judging facts, and committing to one category — took minutes instead of
an evening of tab-hopping.

### 2. Concept selection with a "can this win?" filter (5 min)

Two candidates were on the table ("Booth Blaster" target shooter vs. a generic
reaction game). The agent picked the shooter because it scored better on the
three things a booth game lives or dies by: fun inside the first 30 seconds,
a score that spectators can read, and a demo video that explains itself
without narration. The choice was recorded with its reasoning, not just made.

### 3. One-file build (45 min)

The agent wrote the entire game as a single `index.html` (~700 lines, zero
dependencies, zero external assets):

- **Gameplay:** 60-second rounds, three target types (orbs, golden stars,
  storm clouds), combo multiplier, FEVER mode, slow-mo power-up, escalating
  difficulty, rank titles, local leaderboard.
- **Art:** 100% procedural canvas drawing — gradient sky, glowing orbs, star
  polygons, drifting clouds, skyline silhouette. No image files exist in the
  repo, so nothing can fail to load at the booth.
- **Sound:** 100% synthesized WebAudio (oscillator-based pops, chimes, thunder,
  arpeggios). No audio files.
- **Input:** one Pointer Events code path for mouse and touch.

**AI acceleration:** this is the step where the workflow pays for itself. A
human writing this by hand would spend a day on boilerplate, wiring, and
debugging; the agent produced a complete, coherent implementation in one pass,
including the HUD, menus, pause/mute, and persistence.

### 4. The agent tested its own game — with a bot that plays it (15 min)

This is the part of the workflow we're proudest of. Instead of "it looks
right to me," the agent built a **self-play test into the game itself**:
opening `index.html?autotest=1` launches a bot that plays a full 60-second
round through real pointer events — aiming at live targets, missing sometimes,
chaining combos — then reports `AUTOTEST PASS/FAIL` with score, hit rate, and
leaderboard state.

First run of the full verification, headless in Chromium:

```
AUTOTEST PASS score=4040 hits=81/101 bestCombo=25 leaderboard=1 top=4040
```

A live-browser check (Chrome DevTools Protocol, real time) confirmed the game
loop independently: after 12 real seconds, `state=playing, timeLeft=48,
13 live targets, 0 page errors`. Screenshots of the menu and live gameplay
were reviewed visually.

**The loop caught a real bug.** The first autotest never finished: the test
driver depended on `requestAnimationFrame`, which headless screenshot mode
barely pumps. The agent diagnosed it, refactored the loop into a `step(dt)`
function driven by rAF in normal play and by a timer in test mode — same code
path, both drivers — and re-ran to a PASS. That diagnose → fix → re-verify
cycle took minutes, not a debugging session.

### 5. Docs as part of the build, not after it (15 min)

README, methodology write-up, and this story were written in the same session,
from the same facts as the code — so the docs can't drift from what was
actually built. The methodology file records the verification log verbatim,
including the bug found and fixed.

## What the human did

- Set the goal and the quality bar ("can this win?", "must be genuinely fun,
  not a placeholder").
- Approved the category and the concept direction.
- Owns the remaining steps that need a human: uploading the demo video to
  YouTube and submitting on Devpost (both need his own accounts).

Everything else — research, code, art, sound, testing, verification, docs,
the JetBrains inspection pass, and the demo video — was the agent's, with
the human's taste as the steering input.

## JetBrains in this workflow

The build itself was done by the AI agent (Muse) before any JetBrains tool
touched the repo — this section records only JetBrains usage that actually
happened, after the fact, as a verification pass on 2 Dec 2026.

**Tool:** IntelliJ IDEA 2025.3 (Ultimate, build 253.28294.334), downloaded
from JetBrains and run headless on Linux. The project was opened as an
IntelliJ module (`cloud9-jetbrains`) and inspected with the IDE's built-in
**Inspect Code** (`idea.sh inspect <project> Default <output>`), Default
profile, three runs in total. No JetBrains account, license activation, or
trial code was needed for the inspection itself — the IDE's code inspection
runs without signing in.

**Run 1 (2 Dec 2026, before fixes) — 7 inspection files, real findings in
`index.html`:**

| Inspection | Finding | Verdict |
|---|---|---|
| `CssRedundantUnit` | `#comboBar { width: 0% }` — unit redundant on zero | **Fixed:** `width: 0` |
| `JSUnresolvedReference` | `window.webkitAudioContext` not in the IDE's DOM library | **Fixed:** bracket access `window['webkitAudioContext']` (same behavior, resolver-safe) |
| `CssUnusedSymbol` | `.low` and `.me` selectors "never used" | **False positive:** both are applied at runtime from JS — `classList.toggle('low', …)` (line 392) and `class="me"` in the leaderboard row template (line 400). Kept as-is. |
| `MarkdownIncorrectTableFormatting` | Tables in README.md / METHODOLOGY.md | **Reviewed, kept:** valid GitHub-flavored Markdown, renders correctly on GitHub; IDEA's formatter wants its own spacing. No content change. |
| `JSJQueryEfficiency` (×6) | "Duplicated jQuery selector" | **False positive:** the game defines its own `$` helper (`getElementById`); there is no jQuery in the project. |
| `GrazieInspection` (×6) | Grammar nits in docs | Reviewed; game terms (`slo-mo`, `FEVER`) and Indonesian docs are intentional. |
| `SpellCheckingInspection` | Mostly RESEARCH.md (Indonesian) + game terms | Expected — the research notes are written in Indonesian. |

**Run 2 (after the `width: 0` + table-separator fixes):** `CssRedundantUnit`
was gone, confirming the fix. The `// noinspection` suppression comment
tried first for `webkitAudioContext` did **not** suppress the finding in
headless batch inspection, so it was replaced with the bracket-access fix.

**Run 3 (after the bracket-access fix):** `CssRedundantUnit` and
`JSUnresolvedReference` are both gone — the only remaining `index.html`
findings are the two documented false positives (`.low`, `.me`). The
inspection is clean for real code issues.

**Trial codes:** registration for the hackathon also delivered two free
JetBrains codes by email (Devpost Credits, 1 Dec 2026 04:13 WIB) — an
All Products Pack code and an AI Ultimate code, each for 2 months of
access including the Junie AI coding agent. They were **not** redeemed
for this pass (inspection needs no license) and are **not** claimed as
used tooling here; redeeming them is a separate step for the human if
Junie/AI Ultimate is wanted for a later review pass.

## Why this workflow matters

The point isn't that AI wrote a game quickly — it's that the **verification
loop** (self-play bot + live-browser check + visual QA + written log) made a
one-session build trustworthy enough to submit. Speed without verification is
just a faster way to ship a broken game. The AI did the building; the testing
is what made it a submission.
