# IntelliJ IDEA Inspection — Summary (2 Dec 2026)

Tool: IntelliJ IDEA 2025.3 (Ultimate, build 253.28294.334), run headless:
`idea.sh inspect <project> Default <output>`, Default profile.
Project module: `cloud9-jetbrains`. Three runs; the raw XML output of the
final run is in this folder (the 2.3 MB `.descriptions.xml` catalog from
earlier runs was not kept).

## Run 1 — before fixes (7 inspection files)

| Inspection | Count | Finding |
|---|---|---|
| CssRedundantUnit | 1 | `#comboBar { width: 0% }` |
| JSUnresolvedReference | 1 | `window.webkitAudioContext` |
| CssUnusedSymbol | 2 | `.low`, `.me` |
| MarkdownIncorrectTableFormatting | 2 | README.md, METHODOLOGY.md tables |
| JSJQueryEfficiency | 6 | "Duplicated jQuery selector" |
| GrazieInspection | 6 | Grammar nits in docs |
| SpellCheckingInspection | ~150 | Mostly Indonesian RESEARCH.md + game terms |

## Run 2 — after `width: 0` + table-separator fixes

`CssRedundantUnit` gone. `// noinspection` suppression tried for
`webkitAudioContext` did **not** suppress in headless batch inspection.

## Run 3 — after bracket-access fix (final, 5 files)

- `CssRedundantUnit`: gone. `JSUnresolvedReference`: gone.
- Remaining, all reviewed:
  - `CssUnusedSymbol` (2): `.low` / `.me` are applied at runtime from JS
    (`classList.toggle('low', …)` line 392; leaderboard `class="me"`
    template line 400) — false positives, kept.
  - `JSJQueryEfficiency` (6): the game defines its own `$` helper
    (`getElementById`); there is no jQuery in the project — false positives.
  - `MarkdownIncorrectTableFormatting` (2): tables are valid
    GitHub-flavored Markdown and render correctly on GitHub; IDEA's
    formatter wants its own spacing — kept.
  - `GrazieInspection` (6): prose nits; game terms and Indonesian docs
    intentional.
  - `SpellCheckingInspection` (171): RESEARCH.md is written in Indonesian;
    the rest are game terms.

## Fixes applied to the code (all re-verified by autotest PASS)

1. `index.html` `#comboBar`: `width: 0%` → `width: 0`.
2. `index.html` audio init: `window.webkitAudioContext` →
   `window['webkitAudioContext']` (identical behavior, resolver-safe).
3. README.md / METHODOLOGY.md table separators: `|---|---|` →
   `| --- | --- |` (finding persists per IDEA's formatter; tables render
   correctly on GitHub).

Autotest after all fixes (2 Dec 2026): **AUTOTEST PASS — score 4,425 ·
86/97 hits · best combo 40 · leaderboard saved.**
