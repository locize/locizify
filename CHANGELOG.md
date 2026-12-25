### 11.2.4

- security: update i18nextify to 6.0.7, which bundles i18next 27.2.17 and its fix for [GHSA-w4q2-6pcp-m7vr](https://github.com/i18next/i18next/security/advisories/GHSA-w4q2-6pcp-m7vr): a long text with many unclosed placeholders (`{{{{{{…`) blocked `t()` for seconds. locizify and i18nextify pass the text of the page to `t()`, so a page that shows long text from outside, comments for example, could freeze the browser tab. See the [i18next changelog](https://github.com/i18next/i18next/blob/master/CHANGELOG.md) for the other fixes.

### 11.2.3

- security: update i18nextify to 6.0.6, which bundles i18next 27.2.16 and its fix for [GHSA-5xg9-f724-hv46](https://github.com/i18next/i18next/security/advisories/GHSA-5xg9-f724-hv46): a value in the `defaultValue` or `joinArrays` of `$t()` options could add a placeholder or a nesting that the nested lookup resolved, so a `{{- var}}` in it wrote another value unescaped. locizify and i18nextify pass to `t()` only what the page holds (its text as `defaultValue` and the JSON of an `i18next-options` attribute), so only a page that puts outside input into `i18next-options` and has a translation with such a `$t()` was exposed. See the [i18next changelog](https://github.com/i18next/i18next/blob/master/CHANGELOG.md) for the other fixes.

### 11.2.2

- security: update i18nextify to 6.0.5, which bundles i18next 27.2.13 and its fix for [GHSA-8wxj-2q28-5gvw](https://github.com/i18next/i18next/security/advisories/GHSA-8wxj-2q28-5gvw): a `t()` call with `interpolation` options of its own could leave them, `escapeValue: false` included, on the interpolator for later calls. locizify and i18nextify pass no such options, so only code of the page that calls `t()` with them was exposed. See the [i18next changelog](https://github.com/i18next/i18next/blob/master/CHANGELOG.md) for the other fixes.

### 11.2.1

- security (defence-in-depth): update locize to 4.8.1: the InContext editor's HTML sanitizer, the layer behind the check of the editor's origin, inserts the cleaned nodes instead of parsing its output again, which a `<template>` inside MathML and a table could turn live. It also removes `<template>` and SVG `<animate>`/`<set>`, checks URL schemes without tabs, newlines and control characters, and inserts a translation it cannot parse as text instead of raw HTML. Reported by [@kta1kri](https://github.com/kta1kri).
- security: update i18nextify to 6.0.4, which checks the scheme of a translated `href` or `src` without tabs, newlines and control characters (this reached a scheme only in a document without a base URL), and bundles i18next 27.2.12: formatter options reach the formatter as written, and without `debug` a missing key is looked up once instead of twice.
- fix: with `namespaceFromPath`, a page path with a non-ASCII letter or a space gives the namespace as the address bar shows it again (`/über` is `root_über`, as before 9.0.10), through i18nextify 6.0.4. Since 9.0.10 such a page loaded nothing, as its escaped name (`root_%C3%BCber`) was refused, and with i18next-locize-backend 10.2.1 it would have been loaded and saved under that escaped name.
- fix: update i18next-locize-backend to 10.2.1: a version, language or namespace name with a space, such as a namespace "Login Screen", or with `?`, `#`, `%` or `@`, and a language or namespace with `:`, `&`, `=` or `;`, loads and saves again; names are percent-encoded in the request URL. A custom `backend.request` now receives `info.url` with every name encoded, so one that encodes the URL itself (`encodeURI(info.url)`) would encode it twice. A name that is just `.` is refused now.
- chore: the example uses i18next 27.2.12, i18next-http-middleware 3.11.2 and i18next-fs-backend 2.7.4.

### 11.2.0

- feat: update locize to 4.8.0: every translation in an element is its own key in the InContext editor. Several translations in one element, or joined into one text node, could only be picked one at a time (the last one); now each shows in the ribbon, and a live edit replaces only the edited translation instead of the element's whole text, so a link or a second translation next to it stays. A translation followed by plain text in its text node is found, and attribute translations (`title`, `placeholder`, `alt`) show on the page while editing. The invisible markers in edit mode are about a fifth as long (i18next-subliminal 2.0) and allow no line break.
- fix: update i18next-locize-backend to 10.2.0: missing keys are saved one request at a time per namespace instead of all pages at once, a 429, a 5xx or no answer is tried again, and what still fails is logged as a warning instead of being dropped silently. A write answered 404 no longer counts as saved.
- fix: uses i18nextify 6.0.2, which bundles i18next 27.2.9 (a language code in other casing, like `?lng=EN`, matches `en-US` in `supportedLngs` again, and `dir()` returns `rtl` for `AR`) and i18next-http-backend 4.1.2.
- chore: CI on Node 22, 24 and 26.

### 11.1.1

- fix: update locize to 4.7.1: with `fallbackLng` as an object with a string under `default`, such as `fallbackLng: { default: 'en' }`, the InContext editor took the whole object as the source language instead of `'en'`, so the source language was listed among the target languages, "Add project" in the InContext view could not use it, and the source text of the keys shown was looked up under `[object Object]`.

### 11.1.0

- feat: update locize to 4.6.0: the InContext editor stays open when you follow a link on your site. `?incontext=true` is remembered for the browser tab, so the next page in the same tab opens the editor again, and a minimized editor stays minimized; `?incontext=false` switches it off. Before, every link loaded a page without the parameter and the editor was gone.

### 11.0.2

- fix: uses i18nextify 6.0.1, which bundles i18next 27.2.3. A value passed on through the options of a nested translation (`$t(key, { "name": "{{name}}" })`) is now escaped once instead of twice, so `Tom & Jerry` no longer turns into `Tom &amp;amp; Jerry`. i18nextify 6.0.1 also brings i18next-browser-languagedetector 8.3.1 and i18next-http-backend 4.1.0.
- fix: update i18next-locize-backend to 10.1.0: a callback that throws (for example a `loaded` listener) is no longer called a second time with its own error, which marked the namespace that had just loaded as failed and read it again.

### 11.0.1

- fix: update locize to 4.5.2: a text that falls back to the page text because its translation is empty is no longer marked as a translation for the InContext editor (i18next-subliminal 1.0.2).

### 11.0.0

- BREAKING: uses i18nextify 6, which bundles i18next 27, and i18next-locize-backend 10.0.6. Sites that load `https://unpkg.com/locizify@^10` stay on 10.x and are not affected; switch the URL to `@^11` to update.
- BREAKING: an empty translation (`""`, for example from a project that publishes empty strings) now shows the page's own text, like a missing one, instead of an empty element (i18next 27 defaults `returnEmptyString` to `false`). To keep empty translations blank, pass `returnEmptyString: true` to `locizify.init()`.
- BREAKING: minimum Node version is now 22 (`engines.node = ">=22"`), as for i18next 27.
- i18next 27 also refuses language codes that look like markup or paths, for example from a `?lng=` parameter, unless they are listed in `supportedLngs`. The [i18next migration guide](https://www.i18next.com/misc/migration-guide#v26.x.x-to-v27.0.0) lists every change.

### 10.0.10

- update i18next and locize deps

### 10.0.9

- update locize dep to 4.5.1: teams that sign in to locize through SAML SSO can pass `editor: { ssoIdentifier: 'your-sso-id' }`, so the InContext editor's sign-in goes straight to their identity provider instead of asking for the email first

### 10.0.8

- update i18nextify dep

### 10.0.7

- update i18next-locize-backend dep

### 10.0.6

- update locize dep

### 10.0.5

- update i18next and locize deps

### 10.0.4

- update locize dep

### 10.0.3

- update locize dep

### 10.0.2

- update locize deps

### 10.0.1

- update locize dep

### 10.0.0

- BREAKING: bumped `i18next-locize-backend` to v10 and `i18nextify` to v5. Both dropped their `cross-fetch` dependency, so locizify no longer ships the `cross-fetch` / `node-fetch` fallback in its bundle. Native `fetch` is now required (Node ≥ 18, modern browsers, Deno, Bun — all of which ship it). For runtimes without native `fetch`, supply a ponyfill yourself before loading this script, or stay on v9.
- BREAKING: minimum Node version is now 18 (`engines.node = ">=18"`), inherited from the upstream bumps.
- BREAKING: dropped the AMD output format. The `build:amd` script had been silently emitting UMD anyway (typo: `--format umd --uglify` instead of `--format amd --uglify`), so no real consumers existed. Major bump covers the formal removal.
- build: replaced babel + rollup 1 + terser with [`tsdown`](https://tsdown.dev) (rolldown + oxc). One config produces ESM, CJS, and IIFE bundles. Output layout collapsed from `dist/{commonjs,es,umd,amd}/` to `dist/{cjs,esm}/`. The root `locizify.js` / `locizify.min.js` are emitted directly by tsdown, no `cp` step needed. `package.json#exports` map added.
- build: minified browser bundle: 245 KB → 219 KB (−11%); unminified 495 KB → 402 KB (−19%).
- chore: declared `"type": "module"` and `"sideEffects": false`.
- chore: dropped 13 dev dependencies (`@babel/*` × 10 including the deprecated `@babel/polyfill`, `rollup-plugin-*` × 5, `mkdirp`, `rimraf`, `yargs`). Net devDeps: 17 → 4. Vulnerabilities: down to 0.
- chore: ESLint config converted from CommonJS (`eslint.config.js` with `require`) to ESM (`eslint.config.mjs` with `import`) since the package is now `"type": "module"`. neostandard rules unchanged.
- chore: tightened `.npmignore` — `example/` (with all its built assets / fonts / images) was leaking into the published tarball; added `example`, `.vscode`, plus the new `tsdown.config.ts`. Tarball: 4.7 MB → 175 KB (−96%); files: 567 → 8.
- chore: added `.github/workflows/node.yml` — first CI workflow for this repo. Runs lint + build on Node 20 / 22 / 24.
- docs: bumped CDN script-tag pins in README from `@^9.0.3` to `@^10`. Added v10 migration callout.

### 9.0.11

- update locize dep

### 9.0.10

Security release — includes upstream fixes from `i18next-locize-backend`, `i18nextify`, and `locize`.

- security: emit a one-time `console.warn` when `?apikey=` or `?projectid=` is read from the URL query string on a non-local host (anything other than `localhost`, `127.0.0.1`, `::1`, `*.localhost`, `*.local`). The feature itself is preserved — an attacker-crafted link on a production host could otherwise silently redirect translations (and `saveMissing` writes) to an attacker-chosen locize project (CWE-522); the warning is there so maintainers notice when it happens and can decide to disable the URL-credential path in their deployment. Prefer configuring credentials via the `<script id="locizify" apikey="…" projectid="…">` attributes, which are not attacker-controllable.
- chore: bump pinned deps (security releases): `i18next-locize-backend` 9.0.1 → **9.0.2** ([GHSA-mgcp-mfp8-3q45](https://github.com/locize/i18next-locize-backend/security/advisories/GHSA-mgcp-mfp8-3q45)), `i18nextify` 4.0.7 → **4.0.8** ([GHSA-6457-mxpq-4fqq](https://github.com/i18next/i18nextify/security/advisories/GHSA-6457-mxpq-4fqq)), `locize` 4.0.16 → **4.0.21** ([GHSA-w937-fg2h-xhq2](https://github.com/locize/locize/security/advisories/GHSA-w937-fg2h-xhq2)).
- chore: ignore `.env*` and `*.pem`/`*.key` files in `.gitignore`.

### 9.0.9

- update i18nextify

### 9.0.8

- update i18nextify

### 9.0.7

- update i18nextify

### 9.0.6

- update i18nextify

### 9.0.5

- update i18nextify

### 9.0.4

- update i18next and locize deps

### 9.0.3

- update locize dep

### 9.0.2

- update i18next-locize-backend

### 9.0.1

- update i18nextify

### 9.0.0

- update i18next-locize-backend
- changed default cdnType to "standard" instead of "prod"

### 8.0.2

- update i18next-locize-backend

### 8.0.1

- update i18next-locize-backend

### 8.0.0

- update i18next-locize-backend
- log/error is shown if cdnType is not defined, because of changing default to 'standard' instead of 'pro'

### 7.0.4

- update i18next-locize-backend

### 7.0.3

- update i18next-locize-backend

### 7.0.2

- update i18next-locize-backend

### 7.0.1

- update i18next-locize-backend

### 7.0.0

- update i18next and locize dependencies to the current major versions
  - for more information read:
    - https://github.com/i18next/i18nextify/blob/master/CHANGELOG.md#400
    - https://github.com/i18next/i18next/blob/master/CHANGELOG.md#2400
    - https://github.com/i18next/i18next-http-backend/blob/master/CHANGELOG.md#300
    - https://github.com/i18next/i18next-browser-languageDetector/blob/master/CHANGELOG.md#800
    - https://github.com/locize/i18next-locize-backend/blob/master/CHANGELOG.md#700

### 6.1.5

- update locize script for incontext editor (improvement for firefox)

### 6.1.4

- update locize script for incontext editor (start i18next-subliminal only if popup or in iframe)

### 6.1.3

- update locize script for incontext editor (added classes and zindex for better modal support)

### 6.1.2

- update locize script for incontext editor

### 6.1.1

- update locize script for incontext editor

### 6.0.12

- update i18next-locize-backend and i18nextify dep (before next major versions)

### 6.0.11

- update i18next-locize-backend dep

### 6.0.10

- update i18next and locize deps

### 6.0.9

- update locize plugin

### 6.0.8

- update locize plugin

### 6.0.7

- update locize plugin

### 6.0.6

- update locize plugin

### 6.0.5

- update locize plugin

### 6.0.4

- update locize plugin

### 6.0.3

- update locize plugin

### 6.0.2

- update locize plugin

### 6.0.1

- update locize plugin

### 6.0.0

- major update of locize plugin
- showLocizeLink has been removed, since conflicting with new incontext editor

### 5.5.1

- update deps

### 5.5.0

- update deps

### 5.4.0

- optional data-\* attributes for script tag usage

### 5.3.3

- ignoreTags support for SVG

### 5.3.2

- get apikey from query param as fallback

### 5.3.1

- optimize autopilot handling

### 5.3.0

- add possibility to read locize options also from url if option not defined

### 5.2.11

- update i18nextify dependency

### 5.2.10

- update dependencies

### 5.2.9

- update locize dependency

### 5.2.8

- update locize dependency

### 5.2.7

- on languageChanged, update document language

### 5.2.6

- export setEditorLng
- update locize dependency

### 5.2.5

- update locize dependency

### 5.2.4

- update locize dependency

### 5.2.3

- update i18next dependencies

### 5.2.2

- update i18next dependencies

### 5.2.1

- update i18next dependencies

### 5.2.0

- update i18next dependencies

### 5.1.0

- update locize dependecy and expose editor functions turnOn/Off

### 5.0.6

- update locize dependencies

### 5.0.5

- update locize dependencies

### 5.0.4

- update i18next dependencies

### 5.0.3

- update i18next dependencies
- remove old locize-editor

### 5.0.2

- update i18nextify dependency

### 5.0.1

- update i18nextify dependency

### 5.0.0

- update to major i18next version

### 4.2.0

- update i18next dependencies

### 4.1.4

- update locize-editor dependency

### 4.1.3

- update locize dependency

### 4.1.2

- update locize dependency

### 4.1.1

- update locize dependency

### 4.1.0

- should now work for new and for old client

### 4.0.11

- lookup load option in html element

### 4.0.10

- update dependencies

### 4.0.9

- update dependencies

### 4.0.8

- update dependencies

### 4.0.7

- update i18nextify

### 4.0.6

- update dependencies

### 4.0.5

- update dependencies

### 4.0.4

- update dependencies

### 4.0.3

- update dependencies

### 4.0.2

- update dependencies

### 4.0.1

- update dependencies

### 4.0.0

- update major dependencies

### 3.1.3

- update dependencies

### 3.1.2

- update dependencies and introduce allowedAddOrUpdateHost option

### 3.1.1

- update dependencies

### 3.1.0

- update dependencies

### 3.0.1

- update dependencies

### 3.0.0

- update deps using `locize.app` instead of `locize.io`
- remove bower

### 2.15.1

- update deps

### 2.15.0

- use the forceRerender on i18nextify to make the DX nicer

### 2.14.2

- append editor reloadOnSave also if having editor options set already

### 2.14.1

- update editor

### 2.14.0

- update locize-editor, i18next-locize-backend
- adds option bindSavedMissing (default true)

### 2.13.2

- update locize-editor version

### 2.13.1

- update locize-editor version

### 2.13.0

- editor now by default opens the project instead of dashboard

### 2.12.0

- update editor and backend

### 2.11.0

- update i18nextify to allow key usage `keyAttr: 'i18next-key'`, `ignoreWithoutKey: false`

### 2.10.0

- update dependencies (adds host check for add, update)

### 2.9.1

- just republish on unpkg

### 2.9.0

- make all options configurable via script attributes

### 2.8.0

- support for reloadOnSave

### 2.7.0

- update dependencies

### 2.6.0

- update dependencies
- introduce autoPilot option

### 2.5.0

- update to locize-editor enabling passthrough of keypress from iframe to editor for toggling on/off

### 2.4.0

- update dependencies

### 2.3.0

- update editor with new non follow link behaviour

### 2.2.0

- update editor with new default mode iframe

### 2.1.1

- fix in cimode lng for editor

### 2.1.0

- adds editor linking module

### 2.0.1

- browser entrypoint

### 2.0.0

- update dependencies
- breaking new defaults enabling cleaning per default

### 1.6.1

- take both properties and atrributes on properties for translating

### 1.6.0

- update i18next dependencies
- allow setting translateAttributes in init options (incl. conditions)

### 1.5.0

- improve merge
- fix issue with walk over merge on next dom change

### 1.4.0

- better merge, more options

### 1.3.0

- introduces merge, clean feature in backward compatible way...expect a breaking major version in future enabling this as default

### 1.2.2

- fixes issue in safari using the fragment replacement for src and href
- update all dependencies

### 1.2.1

- updates i18nextify fixing not translating virtualtext nodes already translated

### 1.2.0

- adds module entry point for webpack 2
- updates dependencies
- updates build chain
