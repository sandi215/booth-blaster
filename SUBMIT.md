# Devpost Submission Package — Booth Blaster (Cloud9 x JetBrains)

Prepared 2 Dec 2026. Everything below is copy-paste ready for the Devpost
submit form at https://cloud9.devpost.com/ (deadline **13 Jan 2027 02:00 WIB**).
The final submit click + the YouTube upload need Aa's own accounts
(device browser) — the agent cannot do those two steps.

## Form fields

**Project name:** Booth Blaster

**Tagline:** A 60-second arcade target shooter for the Cloud9 booth — blast orbs, chain combos, dodge the storm.

**Category:** Category 3: Event Mini Game (+ Bonus Prize: Best AI-Powered Workflow Story)

**Working project (demo link):** https://sandi215.github.io/booth-blaster/

**Code repository:** https://github.com/sandi215/booth-blaster (public, MIT license)

**Demo video (YouTube, ≤3 min):** ⚠️ PENDING UPLOAD — file ready at
`video/booth-blaster-demo-90s.mp4` (92 s, 1280×720, English narration).
Upload it to YouTube as Public/Unlisted, then paste the URL here.

**Methodology write-up:** https://github.com/sandi215/booth-blaster/blob/main/METHODOLOGY.md

**Bonus prize (AI Workflow Story case study):** https://github.com/sandi215/booth-blaster/blob/main/AI-WORKFLOW-STORY.md

## Description (paste into the Devpost description field)

> **Booth Blaster** is a 60-second arcade target shooter built for the
> Cloud9 event booth. A fan walks up, understands the game in five seconds,
> plays one fast round, and chases the booth leaderboard before the crowd
> does.
>
> **The problem:** a booth game is not a normal game. A stranger must learn
> it with no tutorial, a round must be short because a queue is waiting, it
> must create a crowd moment, and it must run on unknown hardware — an event
> laptop, a kiosk, a phone — with no install and no network.
>
> **How it plays:** targets fly across a night-sky arena for 60 seconds.
> Blue orbs are +10, rare golden stars are +50, storm clouds are −15 and
> break your combo. Consecutive hits build a combo multiplier (up to ×5);
> 12 hits in a row trigger FEVER mode (double points for 5 seconds); a
> slow-mo orb buys breathing room when the sky gets hectic. Difficulty ramps
> across the round, and every run ends with a rank (Rookie → Sky Legend)
> and a local leaderboard (top 8, initials, stored in the browser — no
> login, no Wi-Fi needed, so it works as a live leaderboard on a venue
> screen).
>
> **Tech:** one self-contained HTML file — zero dependencies, zero external
> assets. All art is drawn procedurally on canvas, all sound is synthesized
> with WebAudio, input is Pointer Events (mouse + touch in one code path),
> and the game runs offline from `file://` or any static host.
>
> **Verification:** the game ships with a built-in self-play test bot
> (`?autotest=1`) that plays a full round through real pointer events and
> reports PASS/FAIL. Verified headless in Chromium on 2 Dec 2026:
> AUTOTEST PASS — score 4,425, 86/97 hits, best combo 40, leaderboard saved.
>
> **JetBrains tools used:** IntelliJ IDEA 2025.3 (Ultimate) — the project
> was opened as an IntelliJ module and put through the IDE's built-in code
> inspection (`idea.sh inspect`, Default profile, 3 runs on 2 Dec 2026).
> The inspection caught and fixed real issues in `index.html`: a redundant
> CSS unit (`width: 0%` → `width: 0`) and an unresolved legacy reference
> (`window.webkitAudioContext` → bracket access). Two remaining findings
> are documented false positives (`.low` / `.me` selectors applied at
> runtime from JS). Full log in `AI-WORKFLOW-STORY.md`. Registration also
> provided free All Products Pack + AI Ultimate trial codes (2 months each),
> not yet redeemed.
>
> **AI workflow:** the game was built in one ~90-minute session by an AI
> agent (Yua / Muse) from a short research brief — code, art, sound,
> self-play test bot, verification, and docs — with the human making the
> taste calls. The full story is the bonus entry:
> `AI-WORKFLOW-STORY.md` in the repo.

## Pre-submit checklist

- [x] Repo public, MIT LICENSE at root
- [x] Live demo link works (verified 2 Dec 2026)
- [x] Demo video file ready (92 s ≤ 3 min, English narration)
- [ ] Video uploaded to YouTube as Public (Aa's account)
- [x] Methodology write-up in repo
- [x] Tooling explanation (JetBrains IDEA inspection, real fixes)
- [x] Bonus story case study in repo
- [x] Category 3 selected
- [ ] Submit on Devpost before 13 Jan 2027 02:00 WIB
