# Sky's the Limit: Booth Blaster

A 60-second arcade target shooter built for the **Cloud9 × JetBrains "Sky's The Limit" Hackathon 2026** — Category 3: Event Mini Game.

**Play it:** open [`index.html`](index.html) in any browser, or play the live demo at
`https://sandi215.github.io/booth-blaster/` — live on GitHub Pages.

![Menu](docs/screenshot-menu.png)
![Gameplay](docs/screenshot-gameplay.png)

## How to play

You have **60 seconds** on the booth screen. Click / tap the targets as they fly across the sky:

| Target | Effect |
| --- | --- |
| 🔵 Sky Orb | **+10** points |
| ⭐ Golden Star (rare, fast) | **+50** points |
| 🕐 Slow-Mo Orb | Slows all targets for 4s |
| ⛈ Storm Cloud | **−15** points and breaks your combo |
| 🔥 12-hit combo | **FEVER ×2** for 5 seconds — all points doubled |

- Consecutive hits build a **combo multiplier** (up to ×5). Missing, or hitting a storm, resets it.
- Difficulty ramps up over the 60 seconds: targets spawn faster and fly quicker.
- At the end, enter your 3-letter initials to save your score on the **booth leaderboard** (stored locally in your browser). Ranks go from Rookie → Sharp Eye → Rising Star → Pro Shooter → Booth Hero → **Sky Legend**.

Keys: `P` / `Esc` pause · `M` mute · `Enter` start.

## Run it

No build step, no install, no server required — the game is a single self-contained HTML file with zero external assets (all art is drawn in canvas, all sound effects are synthesized with WebAudio).

```bash
# Option 1: just open it
open index.html            # macOS
xdg-open index.html        # Linux

# Option 2: serve it (e.g. for a booth kiosk)
python3 -m http.server 8000
# then open http://localhost:8000
```

Works on desktop (mouse) and mobile (touch). Runs offline.

## Why this game

- **Booth-fit:** a 60-second round means high turnover — a queue of fans can all play, and the leaderboard creates instant rivalry on the big screen.
- **Fun in the first 30 seconds:** the first target appears in under a second; combos and the FEVER mode give a skill ceiling worth chasing.
- **Original everything:** all names, art, and sound are original creations for this event. No Riot IP, no borrowed assets.
- **Zero-friction demo:** one file, no dependencies — it runs anywhere, including a locked-down event laptop.

## Files

- `index.html` — the whole game (HTML + CSS + JS)
- `METHODOLOGY.md` — how it was built: tech choices, design decisions, testing
- `AI-WORKFLOW-STORY.md` — case study for the Best AI-Powered Workflow Story bonus ($1,000)
- `RESEARCH.md` — hackathon research: prizes, rules, category choice
- `docs/` — screenshots

## Testing

The game ships with a built-in self-play test. Open `index.html?autotest=1` in a browser:
an automated bot plays a full 60-second round (aiming at real targets through real pointer
events), then reports `AUTOTEST PASS/FAIL` with score, hit rate, and leaderboard state.
Verified headless in Chromium: **PASS — score 4,040, 81/101 hits, best combo 25, leaderboard saved**.
Re-verified 2 Dec 2026 after the IntelliJ IDEA inspection fixes: **PASS — score 4,425, 86/97 hits, best combo 40, leaderboard saved**.
See `METHODOLOGY.md` for the full verification log.

## Demo video

`video/booth-blaster-demo-90s.mp4` — 92 seconds, 1280×720, English narration
with synced on-screen captions, real recorded gameplay (not a mock-up).
YouTube link: *pending upload* (upload needs the author's YouTube account).

## License

MIT — see [LICENSE](LICENSE).
