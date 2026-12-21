# Contributing to ARA 2998 · Everyday Guide

Thank you for improving this Home Safety everyday guide. Contributions should make daily routines safer, clearer and easier to follow in English, Portuguese (Brasil) and Spanish.

## Principles
- **Local-first:** no accounts, trackers, analytics or external requests for personal household data. Routines, addresses and family details stay on the device unless the user exports them.
- **i18n parity:** every user-facing string and guide section must exist in EN, PT-BR and ES with equivalent meaning. Update all three READMEs and `docs/guide.md` together.
- **Safety first:** never suggest delaying evacuation, fighting a growing fire, or touching electrical equipment in water. Emergency advice must say to leave and call local emergency services.
- **Accessibility:** plain language, sufficient contrast, keyboard focus, large touch targets and no information conveyed by colour alone.
- **Fictional examples:** use invented names and homes; never commit real addresses, alarm codes, key locations or travel dates.

## Making a change
1. Fork and create a focused branch.
2. Edit `index.html`, docs or examples, keeping the three languages in parity.
3. Run the checks:

   ```sh
   node tests/run.mjs
   ```

4. Open the page locally and test language switching, keyboard navigation and a narrow mobile viewport.
5. Open a pull request describing the routine or hazard improved, the languages touched and the test output.

## Content guidance
Prefer small daily habits over long inspections: morning and evening routines, kitchen and bathroom checks, weekly alarm tests and monthly extinguisher, leak and first-aid reviews. Mention children, older adults and pets where relevant, without stereotyping. Keep scenarios realistic and brief.

## Review checklist
- [ ] EN/PT/ES parity maintained
- [ ] `node tests/run.mjs` passes
- [ ] No external trackers or personal data
- [ ] Emergency guidance is safe and localised
- [ ] Accessibility checked with keyboard only
