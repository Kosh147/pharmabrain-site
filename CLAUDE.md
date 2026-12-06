# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Static, multilingual (RU default, EN, ZH, AR, TR, HI) landing page for ФарМозг / PharmaBrain (pharmabrain.ru): a catalog of AI agents, AI-first pharma systems, and GxP training courses. There is no build step, package manager, linter, or test suite: plain HTML + vanilla JS, served as static files by Nginx.

Preview locally with any static server, e.g. `python3 -m http.server 8000`, then open http://localhost:8000 (append `?lang=en`, `?lang=ar`, etc. to force a language).

## Home page: `index.html` (regulatory-dossier offer)

Since December 2026 the home page presents only what is in the commercial offer `КП_ФарМозг.docx` (kept outside this repo, in `~/PharmAI/media/`): the platform and its four agents (translation, dossier completeness, SmPC/PIL, dossier intake and eCTD assembly), the regulatory base, ROI with a calculator, prices (on-premise subscription and cloud tariff), the 3-month pilot, deployment, terms/support/development, the team and the contact form. Sections follow the offer's order; the HTML comments name the offer section (CORE-01, MOD-02, COMM-03…). The offer was written for one company: never name it.

- RU and EN only. Russian is the markup itself; English is `offer.i18n.js` (`window.OFFER_I18N.en`, keys = `data-o`, `data-o-alt`, `data-o-ph`; values may hold HTML). Shared strings (the Пуансон-менеджер banner, form labels, footer, brand) still come from `i18n.js` through `data-i18n`. A visitor whose saved language is ZH/AR/TR/HI sees English; the saved choice is not overwritten unless they switch.
- The Пуансон-менеджер banner is the same markup as on the old page; keep it.
- The software is credited to its developer, Лаборатория перспективных технологий (https://lpt.digital/): hero, platform section, team section, footer.
- Team photos of Гогричиани and Полякова are in `images/team/` (cropped from the trajectory document).
- Screenshots are in `images/offer/` (from the PharmAI user guide, demo data only) plus `images/platform/dashboard_work.jpg` and `assignments.jpg`.
- The contact form posts to the same endpoint; `interest` starts with «Платформа для регистрационного досье — <agent>» and «Формат: …» in Russian.
- Check after an edit: every `data-o*` key has an entry in `OFFER_I18N.en`, no console errors, no horizontal overflow at 390 px.

## Previous version: `v1.html`

The former home page (catalog of agents, AI-first systems and courses, platform system cards, press, appeal) is kept as `v1.html`, marked `noindex` and linked from nowhere on the new home page. The system pages (`qms.html`, `ectd.html`, `tasks.html`, `pv.html`, rendered by `tool-page.js`) belong to it and link back to `v1.html`. Everything below describes `v1.html` and the pages around it; the old index's rules now apply to `v1.html`.

## Architecture (v1.html)

The site is a handful of files that only work together:

- **`v1.html`** (formerly `index.html`): all markup, all CSS (inline `<style>`), and all app logic (inline `<script>` at the bottom). It loads `i18n.js`, then `i18n.zh.js`, `i18n.ar.js`, `i18n.tr.js` and `i18n.hi.js`. The script tags carry a `?v=N` cache-buster: bump it whenever the i18n files change, or visitors can get a new page with stale scripts.
- **`i18n.js`**: all content and data, as globals:
  - `window.I18N = { ru: {...}, en: {...} }`: UI strings keyed by id. Supports `{var}` placeholders, filled by `t(key, vars)`. A missing key falls back to `en` (to `ru` for Russian), and then to the key itself.
  - `window.PRODUCTS` (AI-first systems), `window.AGENTS` (ready agents), `window.COURSES` (training programs): catalog items. Localized fields are `{ ru, en }` objects, resolved by `loc(value, lang)`, with the same English fallback. Non-localized fields (such as the `forms` and `topics` arrays and some `name`s) are plain strings.

Static markup is translated through data attributes that `applyStatic()` processes: `data-i18n` (textContent), `data-i18n-html` (innerHTML), `data-i18n-placeholder`, `data-i18n-alt`, `data-i18n-aria`, `data-i18n-title`. When you add visible text, add the key to `ru` and `en` in `I18N` **and to all four `i18n.<lang>.js` files**, then tag the element; don't hardcode text.

The extra languages live in `i18n.<lang>.js`, each a single `addTranslations(lang, { ui, items })` call (defined in `i18n.js`). `ui` mirrors the `I18N.en` keys. `items` is keyed `"PRODUCTS:<id>"`, `"AGENTS:<id>"` or `"COURSES:<id>"` and holds that item's `name`/`full`/`pitch`/`about`/`featuresTitle` text plus an `ai` array of feature descriptions in the same order as the item's `ai`. Adding a catalog item or a feature line means adding its translation to all four files too. Keep `{placeholders}` and HTML tags identical to English.

Arabic is right-to-left: `applyStatic()` sets `dir="rtl"` for languages in `RTL_LANGS`, and the `[dir="rtl"]` rules in the CSS mirror anything positioned with left/right (step lines, quote borders, the appeal photos, the modal). New CSS that uses `left`/`right`, `padding-left` or `border-left` needs a matching `[dir="rtl"]` override. Chinese, Arabic and Hindi use system fonts (Plus Jakarta Sans has no glyphs for them) and get extra heading line-height via `html:lang(..)` rules.

The catalog grid, filter buttons, the detail modal, and the contact-form `<select>` are all rendered by JS from the three data arrays, based on the current `offer` (`agents` | `systems` | `courses`) and category:

- Category ids live in `CAT_IDS`, `AGENT_CAT_IDS`, and `COURSE_CAT_IDS` in the inline script. Each id needs a matching `I18N` key with the prefix `cat_`, `agent_cat_`, or `course_cat_`. A new category needs both.
- An item's `cat` must be one of those ids, or the item won't appear under any filter or in the form select.
- Item images are `images/agents/<img>` for agents and `images/products/<img>` for systems. Courses have no image; they render a CSS `course-shot--<cat>` tile.
- Catalog counts are hardcoded in `I18N` strings: the agent count in `hero_meta2` ("22 готовых агента") and `appeal_p1` ("22 рабочих агента"), and the course count in `offer_courses_hint` ("16 программ"). Update them in `ru`, `en` and all four `i18n.<lang>.js` files when you add or remove items. No string states the number of systems.

The page reads like a startup pitch: hero (with links to the four platform systems) → platform systems (`#platform`) → plans (`#plans`) → who we are (`#why`) → the founders' Wikipedia-style appeal (`#appeal`) → press (`#press`, quotes from «Фармацевтический вестник» №10, September 2026) → what we've built (`#catalog` and the sections after it). Section kickers are numbered by hand ("01 · …"), so renumber them when you add or move a section.

The language is picked from the `?lang=` URL param, then `localStorage["farmozg-lang"]`, then the browser language if it's one of `LANGS`, else Russian. The switcher is the `#langSelect` dropdown in the nav.

The contact form POSTs JSON (`name`, `email`, `phone`, `company`, `interest`) to `https://pharmabrain.ru/PharmAI/api/contact`, a separate FastAPI backend that isn't in this repo. It expects `{ success, message | error }` back.

## Product page: `tooling.html` (Пуансон-менеджер)

A standalone landing page for the press-tooling system, built from the sales deck `ФарМозг_TMS.pdf`. The catalog item `PRODUCTS:tooling` links to it through its `page` field (the detail panel shows a "product page" button for any item with `page`).

- It has its own inline CSS and script (a copy of the main page's tokens, nav, buttons and contact form), but loads `i18n.js` and the four language files for shared strings (form labels, footer, `brand`). Its own strings live in `tooling.i18n.js` as `window.TMS_I18N = { ru, en, zh, ar, tr, hi }`, all keys prefixed `tms_`. Lookup is `TMS_I18N`, then `I18N`, each with the English fallback. Every key must exist in all six languages.
- Screenshots are in `images/tms/<screen>.ru.jpg` and `<screen>.en.jpg` (1189×783, taken from the demo app). Russian visitors see `.ru`, everyone else `.en`. The list of screens is `SHOTS` in the page script, and each screen N needs `tms_shotN_h` (screen name, shown as the kicker and tab), `tms_shotN_t` (headline) and `tms_shotN_p` keys.
- The contact form posts to the same `/PharmAI/api/contact` endpoint; `interest` always names the product and chosen package in Russian.
- Two packages, no prices on the page (removed at the owner's request; quotes go through the form): «Базовый» (software + all-in-one PC + digital microscope, kit value `basic`) and «Стандарт» (Basic + digital indicator, kit value `standard`).
- `index.html` has a banner above the hero (`.product-banner`, `tb_*` keys in `I18N` and the four language files) presenting it as a separate, non-AI product.
- Never show the demo server's address (a raw IP) on the page or in a screenshot. The validation screen shows it, so it isn't used.

## Platform system pages: `qms.html`, `ectd.html`, `tasks.html`, `pv.html`

Pages for the working PharmAI systems (QMS, eCTD registration projects, TaskTracker = the app's «Поручения», pharmacovigilance), built from the PharmAI user guide and module docs (`~/PharmAI/docs/modules/`). Screenshots are copied from the app's guide (`PharmAI/frontend/static/guide/img`) into `images/platform/`; `dashboard_work.jpg` is cropped to hide LLM model names and costs.

- `window.PLATFORM` in `i18n.js` lists the systems: page, hero image, `shots`, `agents`, step and source-chip counts. The main page renders the `#platform` cards and the hero links from it.
- Each HTML file is a stub (`<body data-tool="…">`). `tool-page.js` renders the whole page and `tool-page.css` styles it. The texts live in `tools.i18n.js` (`window.TOOLS_I18N`, all six languages, prefixes `tp_` shared, `qms_`, `ectd_`, `tasks_`, `pvs_`). Lookup is TOOLS_I18N, then I18N.
- An agent in `agents` is an `AGENTS` id (name from the catalog) or `pv_intake` (built into the PV system). Each needs a `<prefix>_ag_<id>` text describing its role in that system. TaskTracker has no AI of its own; its agents are the ones whose output becomes assignments.
- Plans: «Individual» (cloud, shared instance, pay-as-you-go by model price, shared validation done by us) and «Enterprise» (on-premise, IQ/OQ/PQ validation package, training, SLA support online or on-site). No prices. The `plan*`/`plans_*` keys are in `I18N` and shared by `index.html#plans` and the system pages. The contact forms add «Формат: …» in Russian.
- Some AI-first catalog items (`qms`, `edms`, `audit`, `lms`, `ectd`, `rim`, `safety`, `signal`, `pvrpt`) link to these pages through `page`.

## Product screenshots

`images/products/*.png` (the AI-first system UI mockups) are generated, not hand-made:

```bash
python3 scripts/generate_screenshots.py   # requires Pillow; uses macOS Arial fonts at /System/Library/Fonts/Supplemental
```

Each screen is an `add(dict(file=..., product=..., nav=..., active=..., draw=lambda d: (...), ai=(title, items, actions)))` spec. The script re-renders all of them. `images/agents/*.png` are real screenshots of the agents and aren't generated.

## Deployment

`DEPLOYMENT.md` describes the production setup: Nginx serves the repo from `/var/www/pharmabrain.ru` with `try_files ... /index.html`, uses Certbot for HTTPS, and reverse-proxies `/PharmAI/` to the FastAPI app on `127.0.0.1:8002`. Deploying means updating the files in that web root.
