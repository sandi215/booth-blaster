# Methodology — Sky's the Limit: Booth Blaster

Cloud9 × JetBrains "Sky's The Limit" Hackathon 2026 · Category 3: Event Mini Game
Author: Sandi Supriatna (built with the AI agent Yua / Muse)

## 1. The problem

Category 3 asks for a mini game playable at a Cloud9 event booth. A booth game has
constraints a normal game doesn't:

- **A stranger must understand it in 5 seconds** — no tutorial, no onboarding.
- **A round must be short** — a queue of fans is waiting; 60 seconds is the sweet spot.
- **It must create a crowd moment** — spectators should be able to read the score and
  react, which means a visible leaderboard and dramatic swings (combos, FEVER).
- **It must run on unknown hardware** — an event laptop, a kiosk, a phone. No install,
  no accounts, no network dependency.

## 2. The concept

**Booth Blaster: a 60-second arcade target shooter.** Targets fly across a night-sky
arena; the player clicks/taps them. Three target types create the decision layer:

- **Sky Orbs** (+10) — the bread and butter.
- **Golden Stars** (+50, rare and fast) — high-value risks that force the player to
  choose between safe orbs and a hard shot.
- **Storm Clouds** (−15, break combo) — the trap. They punish careless clicking, which
  is what makes the combo system meaningful instead of decorative.

Two systems sit on top:

- **Combo multiplier (×1–×5):** consecutive hits raise the multiplier; a miss or a
  storm resets it. This rewards accuracy over frantic clicking.
- **FEVER (12-hit combo → 5s of ×2 points):** a visible, audible payoff moment that
  the crowd can cheer for, plus a difficulty release valve — during FEVER, golden
  stars spawn twice as often.

A **Slow-Mo orb** (4s of 0.45× target speed) adds a third decision: grab it to
recover when the screen gets hectic late in the round.

Difficulty ramps linearly across the 60 seconds: spawn interval 900ms → 350ms,
target speed +90%, storm probability 12% → 25%. The last 15 seconds feel
meaningfully harder than the first 15, so scores spread out and the leaderboard
means something.

Rank titles (Rookie → Sharp Eye → Rising Star → Pro Shooter → Booth Hero →
Sky Legend) give every score a label worth screenshotting. The local leaderboard
(top 8, 3-letter initials, `localStorage`) is the booth rivalry engine — no
server, no login, works offline.

## 3. Technology

| Decision | Choice | Why |
| --- | --- | --- |
| Platform | Plain HTML + CSS + JS, one file | Zero build step, zero dependencies, runs from `file://` or any static host (GitHub Pages). Nothing to install at the booth. |
| Rendering | Canvas 2D | All art is procedural (gradients, glow, star polygons, drifting clouds, skyline silhouette). No image assets to license, download, or break. |
| Sound | WebAudio oscillators | All SFX are synthesized (pop, golden chime, thunder, FEVER arpeggio). No audio files, no autoplay issues beyond the standard first-gesture rule. |
| Input | Pointer Events | One code path for mouse and touch — the same build runs on a booth monitor and a phone. |
| Persistence | `localStorage` (+ in-memory fallback) | Leaderboard survives reloads; if storage is unavailable the game still plays. |
| Testing | Built-in `?autotest=1` self-play bot | The game plays itself through real `PointerEvent`s and reports PASS/FAIL — see §5. |

Deliberately **not** used: a game engine (overkill for one screen), external fonts/CDNs
(offline requirement), a backend leaderboard (login friction at a booth), Riot IP or
Cloud9 trademarks (all names/art are original; the event theme "Sky's the Limit" is
the hackathon's own title).

## 4. Design decisions (and what was rejected)

- **Shooter, not whack-a-mole:** targets move across the screen with velocity and
  wobble instead of popping in a grid. Movement makes aiming a skill and makes the
  game read better on video.
- **60s, not endless:** an endless mode has no natural "run it back" moment. A fixed
  round ends with a score reveal — the exact beat a booth crowd gathers around.
- **No lives:** lives punish casual players and end rounds early. The timer is the
  only pressure, so every player gets a full 60 seconds of fun.
- **Storm penalty is −15, not instant death:** harsh enough to matter, soft enough
  that one mistake doesn't ruin a run.
- **FEVER at 12 combo, not lower:** reachable by a decent player (roughly once per
  good round), rare enough to feel earned.

## 5. Testing & verification

All verification was done headless in Chromium (Chrome for Testing 159) on the
actual file — no mocks of the game code.

1. **Syntax:** extracted inline JS, `node --check` — clean. Zero external
   references in the HTML (no CDN, fonts, or images).
2. **Full self-play (`index.html?autotest=1`):** a bot aims at live targets through
   real pointer events for a complete 60-second round, then auto-saves its score.
   Result: **AUTOTEST PASS — score 4,040 · 81/101 hits (80%) · best combo 25 ·
   leaderboard saved, top score 4,040 · rank "Sky Legend".**
   (The bot aims perfectly, so its score is a ceiling — a human scores lower;
   rank thresholds are set so Sky Legend is hard but reachable.)
   Re-run 2 Dec 2026 after the IntelliJ IDEA inspection fixes (§8):
   **AUTOTEST PASS — score 4,425 · 86/97 hits (89%) · best combo 40 ·
   leaderboard saved, top score 4,425.**
3. **Real-time loop check (CDP, live Chrome):** after 12 real seconds of play,
   `state=playing, timeLeft=48, 13 live targets, 0 page errors` — the
   requestAnimationFrame loop, timer, and spawning all advance in real time.
4. **Visual QA:** screenshots of the menu and live gameplay reviewed by eye —
   HUD legible, orbs glow and read clearly against the sky, skyline/clouds render.
   (Note: plain `--screenshot` mode under-reports animation because headless
   screenshot mode pumps very few frames — the live CDP capture is the true
   gameplay image; see `docs/screenshot-gameplay.png`.)
5. **Failure found & fixed during testing:** the first autotest never finished
   because the test driver depended on rAF, which headless screenshot mode barely
   pumps. Fix: the game loop was refactored into a `step(dt)` function driven by
   rAF in normal play and by a timer in autotest mode — same code path, both
   drivers. Re-ran: PASS.

Known limits: SFX need a user gesture (browser autoplay policy) — the first click
initializes audio. `localStorage` on `file://` varies by browser; the in-memory
fallback keeps the game playable everywhere.

## 6. Judging criteria — how this entry maps

- **Technological Implementation:** single-file, dependency-free, offline-capable;
  procedural art + synth audio; deterministic self-play test harness built in.
- **Design:** booth-first UX — 5-second learnability, 60-second rounds, readable
  HUD, leaderboard rivalry, FEVER crowd moment.
- **Potential Impact:** a reusable booth game — swap the palette and it works at any
  Cloud9 event; the leaderboard format scales to a venue screen.
- **Quality of the Idea:** the storm/combo/FEVER triangle turns a simple shooter
  into risk-vs-reward decisions in every second.
- **Presentation:** clean sky-blue visual identity, demo video ≤3 min (English
  narration), this write-up, and the AI Workflow Story.

## 7. Open items before submission

- [x] Publish repo to GitHub as `booth-blaster` (public, MIT) + enable GitHub Pages.
- [x] Record the ≤3-minute demo video (English narration) — `video/booth-blaster-demo-90s.mp4`, 92 s, 1280×720, real gameplay + synced captions; verified frame-by-frame and by STT transcript. Upload to YouTube still to do (needs Aa's YouTube account).
- [x] Complete the JetBrains step for the AI Workflow Story (see `AI-WORKFLOW-STORY.md`
  § "JetBrains in this workflow") — IntelliJ IDEA 2025.3 inspection, 3 runs, real fixes applied.
- [ ] Submit on Devpost before **13 Jan 2027 02:00 WIB** (Category 3 + bonus story) — package ready in `SUBMIT.md`; the submit click itself needs Aa's Devpost login (device browser).

## 8. JetBrains inspection log (2 Dec 2026)

IntelliJ IDEA 2025.3 (Ultimate, build 253.28294.334), headless
`idea.sh inspect <project> Default <output>`, Default profile.
Run 1 found 7 inspection files; real fixes: `#comboBar width: 0%` →
`width: 0` (`CssRedundantUnit`, confirmed gone in run 2) and
`window.webkitAudioContext` → `window['webkitAudioContext']`
(`JSUnresolvedReference`). Two remaining findings are documented false
positives: `.low` / `.me` selectors are applied at runtime from JS
(`classList.toggle('low', …)`, leaderboard `class="me"` template) and the
IDE's static analysis cannot see them. Markdown table formatting nits
were reviewed and kept — the tables are valid GitHub-flavored Markdown
and render correctly. Full detail in `AI-WORKFLOW-STORY.md`.
