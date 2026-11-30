# Best AI-Powered Workflow Story — How Booth Blaster Was Built

**Entry:** Sky's the Limit: Booth Blaster (Category 3: Event Mini Game)
**Author:** Sandi Supriatna · **Built by:** Yua, an AI agent running on Muse
**Bonus category:** Best AI-Powered Workflow Story ($1,000)

> DRAFT — the build story below is complete and factual. One section
> ("JetBrains in this workflow") is marked TODO: it is completed once the
> JetBrains trial is claimed and a real JetBrains-tool pass is done on the
> repo. Nothing in this file invents tool usage that didn't happen.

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
- Owns the remaining steps that need a human: creating the GitHub repo,
  publishing to Pages, recording the demo video, and submitting.

Everything else — research, code, art, sound, testing, verification, docs —
was the agent's, with the human's taste as the steering input.

## JetBrains in this workflow

> TODO — complete before submission. The Devpost registration and JetBrains
> trial claim are handled as a separate step (trial codes arrive by email
> within 5 working days of registration). Once the trial is active, the
> planned pass is:
>
> 1. Open the repo in the JetBrains IDE and run its code inspection on
>    `index.html` — record what it flags and what was fixed.
> 2. Use Junie (JetBrains' AI coding agent) for one review pass on the game
>    balance (spawn rates, score thresholds) and record its suggestions vs.
>    what was adopted.
> 3. Update this section with the real evidence (tool names, what changed,
>    screenshots if useful) and remove this TODO box.
>
> The workflow story as submitted will describe only JetBrains usage that
> actually happened.

## Why this workflow matters

The point isn't that AI wrote a game quickly — it's that the **verification
loop** (self-play bot + live-browser check + visual QA + written log) made a
one-session build trustworthy enough to submit. Speed without verification is
just a faster way to ship a broken game. The AI did the building; the testing
is what made it a submission.
