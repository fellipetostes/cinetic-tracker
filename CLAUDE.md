# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

- Serve the folder over HTTP: `python -m http.server 5173`, then open `http://localhost:5173`. This is the `site` entry in `.claude/launch.json` (that folder is gitignored), so `preview_start` with `name: "site"` works too.
- Never import the repo into Vercel again: that creates a duplicate project with a new address.
- GitHub repo: `lipe13052006-rgb/cinetic-tracker`.
- `gym.js` and `diet.js` each declare their own top-level `const state`, `toUnit`, `fromUnit` and `fmtW`, so they cannot be loaded on the same page.
- Do not add a weight input to the gym page.
- The profile dialog blocks the page until saved. Any element with `data-edit-profile` reopens it through one delegated click handler. `profileOrDefault()` supplies a fallback so the page can render behind the dialog.
- `demoDiet()` is seeded but anchored to today's date, so it always ends on the current day. The gym page has no demo data: every session and routine is the user's own, and old demo sessions (`demo-` ids) and untouched preset routines are dropped on load.
- Gym exercises come only from the pick-list (`MAIN_LIFTS` + `EXTRA_LIFTS`); there is no free-text exercise.
- Convert with `toUnit`/`fromUnit`, and never store converted values.
- If you change the shape of any stored data, bump the `k2-` prefix. There is no migration, and old browsers would otherwise load incompatible data.
- Routines (`K.routines`) store only lift, sets and reps, never weights.
- Diet entries are one per date (`{ date, intake, burn }`). Re-submitting a date overwrites it, and `fillForm()` loads the stored values when the date changes.
- The predicted weight line is the first weigh-in plus the running calorie balance at 7,700 kcal per kg (`KCAL_PER_KG`).
