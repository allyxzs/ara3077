# Contributing to ARA 3077 — Imaginary Cartographer

Thank you for helping the Cartographer chart the Enchanted Forests.

## Principles
- **Local-first**: no accounts, no tracking, no network calls for core features; maps stay in the browser.
- **Trilingual parity (i18n)**: every user-facing string and place-name pattern must work in English, Portuguese (pt-BR) and Spanish (es). Update all three READMEs together.
- **Leave room to wander**: keep one blank area in every map; do not over-specify imaginary places.

## Development
1. Open `index.html` directly — no build step.
2. Run tests before and after:

   ```sh
   node tests/run.mjs
   ```

3. Small changes, one theme per commit, clear messages.
4. New regions, symbols or route types need EN/PT/ES plus `docs/guide.md` and `examples/scenarios.md` updates.
5. Verify GitHub Pages serves `index.html` from the root.

## Pull requests
Describe the change, languages touched, and paste `node tests/run.mjs` output.

## Contribuindo (PT)
Local-first, paridade trilíngue (EN/PT/ES) e `node tests/run.mjs` antes de enviar.

## Contribuir (ES)
Local-first, paridad trilingüe (EN/PT/ES) y `node tests/run.mjs` antes de enviar.
