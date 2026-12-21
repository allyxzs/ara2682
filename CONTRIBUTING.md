# Contributing to ARA 2682 — Earth Cartographer · Soils

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent.

## Principles
- **Local-first:** offline from `index.html`, no build, server, account, trackers or remote fonts.
- **i18n parity:** EN, PT and ES with matching keys; one locale alone is incomplete.
- **Specific, real content:** map units must name landform, drainage, colour, texture and parent material.
- **Honest uncertainty:** mark uncertain boundaries; never present a sketch as a legal survey.

## Workflow
1. Edit `index.html`, READMEs, `docs/guide.md` or `examples/scenarios.md`.
2. Keep EN/PT/ES parity in structure and facts.
3. Run tests:

   ```bash
   node tests/run.mjs
   ```

4. All checks pass before committing; small descriptive commits.

## Cartographer notes
Ground-truth polygons with pits or auger holes and say how many checks support each boundary.

## Pull requests
Explain changes, locales touched, and paste the test result.
