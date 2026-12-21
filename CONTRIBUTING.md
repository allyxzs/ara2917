# Contributing to ARA 2917 — Home Chronicler

Thank you for helping the Home Chronicler keep a household's memory. Local-first, trilingual (EN/PT/ES) Organization agent: one `index.html`, no build, account or network.

## Ground rules
- **Local-first:** chronicle entries, names, costs and dates stay on the device. No trackers, analytics, remote fonts, CDNs or uploads — a home log is private by design.
- **i18n parity:** every string in English, Português (PT-BR) and Español with the same meaning; keep the three READMEs in step.
- **Chronicler focus:** dated entries, tags (repair, purchase, guest, season, milestone), warranties, measurements and review prompts. Prompts should ask for the concrete detail future readers need.
- **Accessibility:** labels, focus, contrast and touch targets for every household member.

## Making a change
1. Edit `index.html` or docs directly; nothing to install.
2. Walk the flow in EN, PT and ES.
3. Run:

   ```sh
   node tests/run.mjs
   ```

4. Update `docs/guide.md` and `examples/scenarios.md` in all three languages when behaviour changes.
5. Add a `CHANGELOG.md` line under Unreleased.

## Pull requests
- One topic per PR, clear title (for example `Add warranty-expiry prompt in PT/ES`).
- Say what a household can now remember that it could not before; note the `node tests/run.mjs` result.
- CI (`.github/workflows/ci.yml`) runs the same command; Pages deploys `main` via `.github/workflows/pages.yml`.

## Português
Mantenha local-first (crônica no aparelho, sem rastreadores nem rede), paridade i18n EN/PT/ES e o foco do Cronista da Casa: registros datados, etiquetas, garantias, medidas e revisões. Abra nos três idiomas e rode `node tests/run.mjs` antes de enviar.

## Español
Mantén local-first (crónica en el dispositivo, sin rastreadores ni red), paridad i18n EN/PT/ES y el foco del Cronista del Hogar: entradas fechadas, etiquetas, garantías, medidas y revisiones. Abre en los tres idiomas y ejecuta `node tests/run.mjs` antes de enviar.
