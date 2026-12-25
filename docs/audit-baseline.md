# Audit baseline

`pnpm audit` reports advisories that have no fix available within the version
ranges this project declares. Rather than chase the number to zero or ignore
the command entirely, CI compares the current advisory set against the accepted
set recorded here and fails on anything outside it.

`scripts/check-audit-baseline.sh` enforces this. It fails when a **new** GHSA
appears, and reports (without failing) when an accepted one becomes fixable.

## How to read this

Each entry is a GHSA ID that is currently unfixable in place. "Unfixable in
place" means the patched version sits outside the semver range in
`package.json` — reaching it needs a deliberate major upgrade, not a lockfile
refresh.

Anything fixable by a lockfile refresh does **not** belong here. Run
`pnpm update` first; only what survives is a genuine acceptance.

The script treats **every** GHSA ID that appears anywhere in this file as
accepted, prose included. Do not name a resolved advisory here "for history";
that silently re-accepts it.

## Accepted advisories

Last reviewed: 2026-12-24 (css-what 7.0.0, domutils 3.2.2, css-select 6.0.0,
svgo 4.1.0)

The astro 5 -> 7 upgrade (#54) cleared all eleven astro-chain entries that used
to be listed here, including the critical one. See
[astro-upgrade-analysis.md](astro-upgrade-analysis.md) for how that upgrade was
verified.

### Pinned to css-what 7 by svgo

| GHSA | Severity | Package | Patched in |
|---|---|---|---|
| GHSA-2xp8-p559-r942 | moderate | css-what (astro > svgo > css-what) | >=8.1.0 |
| GHSA-9j36-46c5-8qff | moderate | css-what (astro > svgo > css-what) | >=8.1.0 |
| GHSA-4x64-245j-54h4 | moderate | css-what (astro > svgo > css-what) | >=8.1.0 |

Published 2026-12: deeply nested selectors overflow the parser call stack
(CWE-674), serializing deeply nested selector ASTs exhausts the call stack
(CWE-674), and raw CSS structural delimiters pass through selectors unescaped,
which can escape scope in consumers (CWE-116). All three affect css-what
before 8.1.0.

- **Why it cannot be fixed in place.** The patch exists only in css-what
  8.1.0. `svgo@4.1.0`, the latest release, declares `css-what: ^7.0.0`, and
  its `css-select: ^6.0.0` also requires `css-what: ^7.0.0`. Neither
  `pnpm update` nor an astro upgrade reaches it. A pnpm override to 8 would
  force a major bump under svgo, and nothing here tests svgo's selector
  handling.
- **Why it is accepted.** css-what is installed only through astro, which
  depends on svgo. svgo is a build-time tool: it works on this repo's own SVG
  files and CSS, and the built site ships none of it. `astro.config.mjs` sets no
  svgo option, and this review did not show whether astro calls svgo on the
  `.svg` imports under `src/assets/icons`. So svgo is
  installed through astro and used only at build time, if at all. The site is
  static, so no visitor input reaches the parser.

Remove this entry when svgo (or the svgo that astro uses) accepts
`css-what` >=8.1.0; the script reports it as fixable when that happens.

### Pinned to domutils 3 by css-select 6

| GHSA | Severity | Package | Patched in |
|---|---|---|---|
| GHSA-42h4-gpjh-8xhf | high | domutils (astro > svgo > css-select > domutils) | >=4.1.0 |
| GHSA-67qx-9g9r-35qr | high | domutils (astro > svgo > css-select > domutils) | >=4.1.0 |
| GHSA-5pwf-qwq7-cwxj | moderate | domutils (astro > svgo > css-select > domutils) | >=4.1.0 |
| GHSA-f3vc-4w2g-4762 | moderate | domutils (astro > svgo > css-select > domutils) | >=4.1.0 |
| GHSA-pvqx-4ghw-x6gp | moderate | domutils (astro > svgo > css-select > domutils) | >=4.1.0 |
| GHSA-qx47-vpjg-465w | moderate | domutils (astro > svgo > css-select > domutils) | >=4.1.0 |

Published 2026-12-22. All six are denial of service on crafted HTML or XML, and
each names the domutils functions it affects. In table order: quadratic time in
`removeSubsets()` (CWE-407); nested feed items multiplying media objects until
memory runs out in `getFeed()` (CWE-770); call stack overflow in `findOne()`,
`existsOne()` and `getElementById()` (CWE-674); the same overflow in
`getText()`, `textContent()` and `innerText()` (CWE-674); quadratic time in
`compareDocumentPosition()` and `uniqueSort()` (CWE-407); and quadratic time in
`find()`, `findAll()` and the helpers built on `find()` (CWE-407).

- **Why it cannot be fixed in place.** The patch exists only from domutils 4.1.0 on;
  the first advisory states that 3.x gets no fix. `css-select@6.0.0`, the only
  6.x release, declares `domutils: ^3.2.2`. css-select 7.0.0 moves to
  `domutils: ^4.0.2`, but `svgo@4.1.0`, the latest release, declares
  `css-select: ^6.0.0`. Neither `pnpm update` nor an astro upgrade reaches it.
  A pnpm override would force a major bump under css-select or svgo.
- **Why it is not reachable.** domutils is installed only through astro > svgo >
  css-select, and nothing on that path calls an affected function:
  - astro imports svgo only inside its opt-in `svgoOptimizer()`, which
    `astro.config.ts` does not use. A V8 coverage run of `astro build` on
    2026-12-24 loaded no file from svgo, css-select or domutils.
  - If svgo did run, it passes css-select its own adapter
    (`svgo/lib/svgo/css-select-adapter.js`), including its own
    `removeSubsets()`. css-select 6 uses domutils only as the default adapter
    when the caller supplies none. The input would be this repo's own SVG files.
  - The one piece of deployed server code, `netlify/functions/sync-substack.mts`,
    does parse an external feed, but with `rss-parser`, which does not depend on
    domutils. The `getFeed()` advisory does not apply to it.

Review this entry if `svgoOptimizer()` is ever enabled, or if a new dependency
brings in domutils by another path. Remove it when svgo accepts css-select 7
with `domutils` >=4.1.0; the script reports it as fixable when that happens.

## Two traps worth knowing (from issue #48)

- **Never run `pnpm audit fix --force` on this repo without reading the
  proposal.** npm's suggested "fix" for an Astro+Netlify tree has been a
  *major downgrade* of `@astrojs/netlify`, which would break the deploy.
- **Do not query the GitHub Advisory API by package name** to decide whether a
  fix exists. That returns every advisory ever filed against the package,
  including ones already patched in the installed version, and produces false
  "a fix now exists" reports. Scope to the GHSA IDs the current audit cites.

## Updating this file

1. `pnpm update` — refresh the lockfile first; most advisories die here.
2. `pnpm audit` — see what genuinely survives.
3. Add or remove GHSA entries, with the reason the fix is out of reach.
4. Update "Last reviewed".
