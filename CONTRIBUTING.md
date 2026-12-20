# Contributing to ARA 2767 · Wildlife Chronicler · Owls

Thank you for helping this local-first, trilingual (EN/PT/ES) owl Wildlife Chronicler grow. Contributions of every size are welcome: a corrected fact, a sharper species description, a translation fix, or a new chronicle scenario.

## Ground rules
- **Local-first, always.** The agent must keep working from a single `index.html` with no account, no tracking and no network calls. Chronicle entries stay in the browser (`localStorage`, `ara2767:` prefix) unless the user exports them.
- **Trilingual parity.** Every user-facing string exists in English, Portuguese (pt-BR) and Spanish. If you change a fact, quiz question, species card or label in one language, update the other two in the same change. The READMEs and `docs/guide.md` follow the same rule.
- **Honest chronicling.** Entries separate observation from inference and record quiet nights. Never invent an encounter or back-date an entry without saying so.
- **Owl ethics.** Never publish exact nest or roost locations; generalise places in public writing and avoid playback near nests.

## Development workflow
1. Fork and clone the repository, or edit directly if you have access.
2. Open `index.html` in a browser and try your change in all three languages.
3. Run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

   The tests check required files, EN/PT/ES parity, and the six facts, quiz questions and species entries. CI runs the same command on every push and pull request.
4. Keep commits small and descriptive, one logical change per commit.

## What to work on
- New chronicle scenarios in `examples/scenarios.md` (English, with PT and ES summaries).
- Clearer writing guidance in `docs/guide.md`, keeping the three language sections equivalent.
- Accessibility: keyboard navigation, contrast, and screen-reader labels in all three languages.
- Bug fixes in `index.html` that preserve the local-first design.

## Pull requests
Describe what changed, which languages you touched, cite your source for any new fact, and confirm that `node tests/run.mjs` passes.

## Português (resumo)
Contribuições são bem-vindas mantendo: local-first (sem conta, sem rede, dados no navegador), paridade trilíngue EN/PT/ES, crônica honesta (observação separada de inferência, noites quietas registradas) e ética com as corujas. Antes de enviar, rode `node tests/run.mjs`.

## Español (resumen)
Las contribuciones son bienvenidas manteniendo: local-first (sin cuenta, sin red, datos en el navegador), paridad trilingüe EN/PT/ES, crónica honesta (observación separada de inferencia, noches tranquilas registradas) y ética con los búhos. Antes de enviar, ejecuta `node tests/run.mjs`.
