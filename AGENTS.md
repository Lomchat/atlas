# Atlas contributor instructions

Atlas is a "Powers of Ten" journey: one continuous zoom from quarks to the observable Universe, drawn as vivid, playful 3D illustrations (think Kurzgesagt). The visitor starts in a small park diorama and dives into a person, a tree or a pond, or zooms out to Earth, the Solar System and the galaxies. Every inward journey ends in an atom, its nucleus, a proton and a quark. It is built for curiosity: short, accurate texts, "Did you know?" facts, hotspots, a guided tour and a scale ruler that always shows where you are.

A second section, **Computing** ("Informatique"), reached with the switch at the top left, explains fundamental ideas of computing in the same style: step-by-step animated chapters (the bit, logic gates, inside a computer, public and private keys, neural networks, language models). Its rules: concrete worked examples with real numbers, not just metaphors, written so that a child of about 10 understands them (short sentences, everyday comparisons, small whole numbers, no jargon such as UTF-8, CMOS or TLS; precise references go in the data file's comment or a source).

## Read before touching…

- `src/levels/scenes/AGENTS.md`: writing or changing a 3D scene (level fields, units, children, style, budget, resources, checking a scene).
- `src/computing/AGENTS.md`: the Computing section (lesson data, scenes, labels, interaction, checks).

## Architecture

- `src/levels/` holds pure data (no Three.js). Node test scripts import this registry directly through type stripping, so keep explicit `.ts` import extensions there (same for `src/computing/` data).
- A scene module that fails to load or build falls back to `placeholder.ts` without breaking navigation.
- `src/engine/renderer.ts` creates the app's only WebGL renderer. `App` owns it; the Atlas engine and the computing `Stage` share it and the canvas, and only the section on screen renders and listens to input (`setActive`). Switching section keeps the place on both sides.

## Languages are a permanent product requirement

The app supports English (`en`) and French (`fr`). Every user-facing change must ship in both languages in the same commit: visible copy, accessibility labels, tooltips, notices, errors, document metadata and scientific texts.

- UI messages live in `src/locales/en.json` and `src/locales/fr.json` with identical keys and placeholders; the English text is the key. Use `t(key, params)` from `src/i18n.ts`. Never concatenate sentence fragments whose grammar depends on the language.
- Level content in `src/levels/data/*.ts` uses required `Bilingual { en, fr }` pairs, read with `tr()`. French is written naturally (not translated word for word) and addresses the visitor as « tu ». Proper names, formulae and units may stay literal.
- Locale order: valid `?lang=`, saved `atlas-language`, browser language, then English. Shared URLs include the language. Storage failures must stay harmless. Switching language keeps the current level, zoom and branch, and never remounts the renderer. No text is painted into 3D.
- CSS targets classes or `data-*` attributes, never translated `aria-label` values.

## Every test runs in English and French

Use one parameterised scenario with the same assertions in both languages.

- Browser suites are `scripts/verify-<feature>.mjs`; `scripts/test-matrix.mjs` discovers them and runs each in `en` and `fr`. `npm test` is the full bilingual gate; `npm run test:<feature>` runs one suite in both languages.
- Suites import `locale`, `browserLocale`, `text`, `artifact` and `assertLocale` from `scripts/locale-fixture.mjs`, set the Playwright locale to `browserLocale`, assert the document language and resolve accessible names with `text(...)` or `tr(...)`. Use stable level ids and `data-*` attributes for navigation. Store screenshots with `artifact(name)`.
- `scripts/check-catalogs.mjs` runs before every matrix: catalog parity, placeholders, untranslated JSX/labels, and the level registry (bilingual fields, unique ids, decreasing sizes along every path, anchors, sources, hotspots). Never silence a missing translation or skip the French run.
- Before publishing: `npm run build -- --outDir .next-dist`, `npm test`, `git diff --check`.
- The browser suites (and `scripts/shoot.mjs`) do not start a server: run `npm run dev` first (`http://127.0.0.1:3017`, override with `ATLAS_URL`).
- On a host that provides `navig`, prefix every command that opens a browser with it, for example `navig timeout 900 npm test`.

## Science

Sizes are real (SI, metres) and must stay consistent: each level is smaller than its parent. In the Computing section, every number in an example must be exact (check the arithmetic, the encodings and the units) and illustrative values must be presented as such. Shapes are simplified and colours chosen for legibility, and the About dialog says so; do not claim that an illustration is a measurement. Keep texts short, concrete and correct; prefer understatement to a dubious superlative, and cite a reliable source for each level. Critical distinctions: mature red blood cells have no nucleus and no DNA; plant cells have a wall, a vacuole and chloroplasts, and leaf chlorophyll holds magnesium where heme holds iron; electrons and quarks have no measured size (the quark level shows a view frame, not a diameter); electron clouds are probability clouds, not orbits; quarks are never isolated.

## Workspace and publication

The live static site is https://atlas.chalco.website: Caddy serves `dist/` directly, behind Cloudflare. **Whatever is in `dist/` is online at once**, and a plain `npm run build` writes there. A push publishes nothing. Build into `.next-dist` and keep the live `dist` untouched until verification finishes, then swap (no restart, no cache purge: `index.html` is `no-cache`, assets are hashed):

```bash
rm -rf releases/dist-prev && mv dist releases/dist-prev && mv .next-dist dist   # rollback: the reverse
```

 Do not edit source or rebuild while browser suites run.

The public repository is https://github.com/Lomchat/atlas. `deploy/` is local server configuration and must stay ignored and out of Git history. Do not commit credentials, private backups, generated releases or test artefacts. Keep third-party licences (`public/licenses/`) in step with what is actually bundled.
