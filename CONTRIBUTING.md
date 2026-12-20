# Contributing to ARA 2625 — Mountaineer · Rain

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent. Contributions that sharpen how the Mountaineer reads rain on real routes — slabs, scree, streams, freezing levels, turnaround discipline — are especially welcome.

## Ground rules
- **Local-first:** the page must keep working by opening `index.html` in a browser. No account, no required server, no build step, and no tracking. User notes stay on the device unless the user shares them.
- **i18n parity:** every user-facing string exists in English, Português, and Español with the same meaning. Adding a key in one language means adding it in all three; the same applies to README, guide, and scenario changes where practical.
- **Safety honesty:** never present the agent as a forecast source or a substitute for official warnings, park guidance, or field judgement. Advice must encourage turnaround discipline and conservative stream crossings.
- **Small, specific changes:** one concern per commit or pull request, with a message that names the route, surface, or rain behaviour affected.

## Before you commit
1. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It checks the page structure, trilingual strings, and required files (READMEs, `docs/banner.svg`, `docs/guide.md`, `examples/scenarios.md`, workflows). A green run is required; CI runs the same command on every push and pull request.
2. Open `index.html` locally and switch through EN/PT/ES to confirm nothing is blank, clipped, or untranslated.
3. If you touched the guide or scenarios, keep the three languages in parity and keep numbers (mm of rain, wind, freezing level) consistent across versions.

## What to contribute
- Route-tested rain guidance: how specific surfaces behave when wet, how fast local streams rise, realistic turnaround heuristics.
- Translation fixes that preserve mountaineering terminology in PT and ES.
- Accessibility and readability improvements that keep the page dependency-free.
- Test coverage for new strings or files, added to `tests/run.mjs`.

## What not to add
- Remote APIs, analytics, or accounts that break the local-first promise.
- Single-language features.
- Advice that encourages forcing stream crossings, ignoring thunder, or pushing past an agreed turnaround time.

## Reporting problems
Describe the route context, the rain inputs you gave, the language selected, and what the agent answered versus what you expected. Screenshots of the exact wording help keep EN/PT/ES aligned.
