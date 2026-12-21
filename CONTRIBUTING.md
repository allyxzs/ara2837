# Contributing to ARA 2837 — Archivist of Castles

Thank you for improving this local-first, trilingual (EN/PT/ES) archivist of castles. Contributions in any of the three languages are welcome; check archival terms (fonds, provenance, cartulary, compotus, extent) against the repository usage you cite.

## Ground rules
- **Local-first:** core features must work from `index.html` with no account, tracking or network calls. Research notes stay in the browser; never commit personal data from restricted records.
- **i18n parity:** every user-visible string lands in EN, PT and ES together. Keep the three READMEs and the `docs/guide.md` sections in step.
- **Citation discipline:** claims about a castle need repository, collection, reference code and folio where applicable. Distinguish originals, contemporary copies and later transcripts.
- **Absence is not evidence:** incomplete online catalogues must be flagged as such in guidance.
- **Small, focused commits** in the imperative.

## Before you push
1. Run `node tests/run.mjs` (Node 20, matching CI); it must pass cleanly.
2. Open `index.html` and switch through EN/PT/ES checking labels and overflow.
3. If workflows changed, confirm CI and Pages still parse and Pages deploys via GitHub Actions.
4. Update `CHANGELOG.md` under Unreleased.

## Reporting problems
Include the castle, record type, language, browser, expected versus actual behaviour, and the catalogue entry or reference that contradicts the agent. Do not include personal data.

## Português
Rode `node tests/run.mjs`, mantenha paridade EN/PT/ES, preserve o local-first e cite repositório, coleção, código e fólio. Distinga originais, cópias contemporâneas e transcrições posteriores.

## Español
Ejecute `node tests/run.mjs`, mantenga la paridad EN/PT/ES, preserve el local-first y cite repositorio, colección, código y folio. Distinga originales, copias contemporáneas y transcripciones posteriores.
