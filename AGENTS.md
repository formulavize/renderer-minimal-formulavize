# AGENTS.md

Design notes for `@formulavize/renderer-minimal-formulavize`.

## Project overview

A formulavize renderer that draws a compiled fiz `Dag` as a plain-text summary.
Extracted from `editor-formulavize`'s `src/renderers/minExample/` with its
history intact.

**Its primary job is to be the reference implementation** of
`@formulavize/renderer-api-formulavize`. Someone writing a renderer copies this
package. That gives it an unusual constraint: **keep it minimal on purpose.**
Before adding anything here, ask whether a person reading this package to learn
the contract would be helped or distracted by it. Features belong in a real
renderer; this one demonstrates the contract.

It is also the package to change when the contract itself gains something that
every renderer should show — it should stay the most complete _illustration_ of
the contract while remaining the smallest _implementation_ of it.

## Setup

Node >= 26, pnpm >= 12.

```sh
pnpm install
```

## Build and test commands

```sh
pnpm build         # run-s build:js build:types
pnpm build:js      # vite build (lib mode) -> dist/*.js
pnpm build:types   # vue-tsc -p tsconfig.build.json -> dist/*.d.ts
pnpm test          # vitest run
pnpm test:format   # prettier . --check
pnpm all           # run-s build test
```

## Architecture

Four source files, one per piece of the contract:

| File                         | Holds                                                                                           |
| ---------------------------- | ----------------------------------------------------------------------------------------------- |
| `meta.ts`                    | `minimalRendererMeta: RendererDescriptor` + `MINIMAL_RENDERER_NAME`, including `renderHeadless` |
| `index.ts`                   | `minimalPlugin: RendererPlugin` — the descriptor plus the component                             |
| `minimalExport.ts`           | `makeDagSummaryText(dag)`, shared by the component and the headless path                        |
| `MinimalExampleRenderer.vue` | The drawing component, implementing `IRenderer`                                                 |

### Load-bearing details

- **`renderHeadless` is in `meta.ts`, not a separate `headless.ts`.** That is
  only correct because producing this renderer's output needs no DOM. A renderer
  that needs a DOM shim for its headless path must keep it in a module the
  browser entry never imports — see the Cytoscape renderer's `headless.ts`.
  Do not move this one as a matter of symmetry; the asymmetry is the lesson.
- **`makeDagSummaryText` is shared deliberately.** The component's download path
  and `renderHeadless` must produce identical bytes. Inlining it into either one
  would let an app export and a CLI export drift.
- **No `completions`.** This renderer intentionally declares none, so it
  demonstrates what a renderer with no style vocabulary looks like. Do not add
  completions here just because the contract has a slot for them.
- **The `index.ts` / `meta.ts` split is the point.** `./meta` must stay free of
  the Vue component, because a headless caller imports it and loading a
  component would drag a browser rendering stack into a CLI.

## Package boundary

- `vue`, `@formulavize/renderer-api-formulavize` and
  `@formulavize/compiler-frontend-fiz` are **peerDependencies** so the host
  supplies exactly one copy of each. Two copies of the compiler frontend would
  make `Dag` two unrelated types. They are devDependencies too, so the build and
  tests resolve locally.
- `vue` is an **optional** peer, because `./meta` does not need it and that is
  the whole surface a node-side consumer such as `cli-formulavize` touches: it
  would otherwise have to install Vue to write a text summary in a terminal.
  Unlike `renderer-api-formulavize`, where `vue` is reached only by an
  `import type`, the `.` entry here really does need it at runtime —
  `MinimalExampleRenderer.vue` imports it to run. So an app that imports `.`
  without Vue installed fails when it loads the component rather than warning
  at install time. That is the intended trade.
- `file-saver` is a real dependency: it is this renderer's own business how it
  hands the user a file.
- Nothing here imports from the editor. A renderer that needs something from its
  host has found a gap in the contract — add it to
  `renderer-api-formulavize` instead.

## Build details

`vite.config.ts` builds in lib mode with **every `src/**/*.ts` as its own
entry**, so `dist/` mirrors `src/` 1:1 and the package's `"./*"` wildcard
subpath export resolves without per-module bookkeeping. `external` rejects
anything that is not a relative or absolute path, so no dependency or peer is
ever bundled in.

Types come from `vue-tsc`, not `tsc` — plain `tsc` cannot read a `.vue` file.
It emits `MinimalExampleRenderer.vue.d.ts`. No other declaration imports it:
`dist/index.d.ts` types the component only as part of `RendererPlugin`. It pins
`typescript` to 6; see "Pending: replace vue-tsc with `@vue/content-mapper`"
below.

### Inlining the SFC styles

A lib-mode build extracts an SFC's `<style>` block into a `.css` asset that
nothing imports, so a consumer would get a **silently unstyled** renderer.
`vite-plugin-css-injected-by-js` in `vite.config.ts` folds that CSS back into
the chunk that carries the component and drops the asset. This replaced a
hand-rolled `inlineSfcStyles` plugin; the output is byte-identical apart from a
stray `/*$vite$:1*/` marker the plugin strips.

`relativeCSSInjection: true` is what makes it inject per chunk, into only the
chunks that imported CSS. That is deliberate: it keeps `dist/meta.js` — the
entry a CLI loads — free of any reference to `document`. The plugin's injected
code is itself guarded by `typeof document != "undefined"` and wrapped in a
try/catch, and because it only injects the CSS a chunk actually imported, no
de-duplication marker is needed; the `attributes` option only labels the
`<style>` tag for debuggability. The plugin logs that it overrides
`build.cssCodeSplit` to `true`; that is required by relative injection and is
expected. **If you add a second SFC, re-check that the DOM-free entry points
stayed DOM-free** (`grep document dist/meta.js` should find nothing).

## Pending: replace vue-tsc with `@vue/content-mapper`

`typescript` is held at `^6`, and **ncu proposes `^7` on every run: reject it**
until the steps below are taken. `vue-tsc` 3 loads `typescript/lib/tsc`, which
TypeScript 7 no longer ships, so `build:types` fails with
`ERR_PACKAGE_PATH_NOT_EXPORTED` (its `typescript: >=5.0.0` peer range does not
say so). Its replacement is `@vue/content-mapper`, Vue language tools v4: a
TypeScript 7.1 content mapper that `tsc` itself loads, so there is no wrapper
binary any more.

### When to do it

ncu does not report `@vue/content-mapper`, since it is not a dependency yet.
When ncu offers `typescript` 7, check it by hand:

```sh
npm view @vue/content-mapper dist-tags
```

Act once `latest` is a 4.x **without** a prerelease suffix — at the time of
writing, `latest` points at `4.0.0-alpha.0`, so the tag alone is not proof —
and vuejs/language-tools#6170, the v4 PR, has merged. Re-read the package
README's "Configuration" section first: it states the TypeScript and Node
versions it needs (7.1 or later, and Node 20.19 or 22.12 or later, as of
alpha.21).

### Steps

1. `pnpm remove vue-tsc`, then
   `pnpm add -D typescript@^7 @vue/content-mapper@^4`.
2. In `tsconfig.json`, beside `compilerOptions` (not inside it), add:

   ```jsonc
   "contentMappers": [
     { "package": "@vue/content-mapper", "extensions": [".vue"], "include": ["src/**/*"] }
   ]
   ```

   `tsconfig.build.json` inherits it through `extends`. `include` keeps a
   dependency's compiled `.vue` files out of the mapper, which the README warns
   would otherwise hide types that only their declarations export.

3. Change `build:types` to `tsc --runExternalCode -p tsconfig.build.json`. The
   flag is what lets `tsc` run the mapper, which is code from `node_modules`
   executing inside the type checker.
4. Update the docs that name `vue-tsc`: the `build:types` line under "Build and
   test commands", the "Types come from `vue-tsc`" paragraph in "Build
   details", and the build line in `README.md`. Then delete this section.

### What changes in `dist/`

The component's declaration is emitted as `MinimalExampleRenderer.d.vue.ts`
rather than `MinimalExampleRenderer.vue.d.ts`. Nothing else should notice: no
other `.d.ts` in `dist/` references it (the component is compiled into
`index.js` and typed through the public API), and no
`MinimalExampleRenderer.vue.js` exists, so the `"./*"` subpath never made `.vue`
importable at runtime. A TypeScript consumer importing the `.vue` file directly
would need `allowArbitraryExtensions` (TS6263), and none does. The component's
type gains a `__VLS_helpers` intersection for fallthrough attributes; the other
declaration files are unchanged.

### Verifying

```sh
pnpm build && pnpm test && pnpm test:format
pnpm exec tsc --runExternalCode -p tsconfig.json --noEmit   # tests included
```

Diff `dist/*.d.ts` against a build from before the change: only the component's
file should differ. v4's template checks are always strict, so new errors are
possible.

A trial on a scratch copy on 2026-12-31 (TypeScript 7.1.2, `@vue/content-mapper`
4.0.0-alpha.21) emitted all declarations, with both renderers' `build:types`
passing and renderer-cytoscape type-checking with 0 errors.

### Outside this repo

`editor-formulavize` builds with `vue-tsc --noEmit` and is blocked separately:
`typescript-eslint` peers `typescript <6.1.0`. The mapper's README covers that
case by installing TypeScript 7.1 under the alias `@typescript/native`
(`@typescript/native@npm:typescript@^7.1`) while `typescript` stays on 6.

## Testing instructions

`tests/unit/*.test.ts`, run by vitest. Tests import this package's own source
through the `src/*` alias (`src/meta`), and compile fixtures with the real
`Compiler` from `@formulavize/compiler-frontend-fiz/driver` rather than building
a `Dag` by hand.

## Commit and PR guidelines

Conventional commits; they feed release-please, which opens the version-bump PR.

## Publishing

Automated, the same way as the other formulavize packages. release-please
reads the conventional commits on `main` and keeps a release PR open that bumps
`package.json`, writes `CHANGELOG.md` and, once merged, tags `vX.Y.Z` and cuts
a GitHub release. The `publish` job in the same workflow
(`.github/workflows/release-please.yml`) then checks out that tag and runs
`npm stage publish --access public --provenance`.

That **stages** the version rather than publishing it: it sits in the registry
unavailable to installs until a maintainer approves it, with 2FA, so every
release has a human in the loop:

```sh
npm stage list @formulavize/renderer-minimal-formulavize
npm stage download <stage-id>   # optional: inspect the tarball
npm stage approve <stage-id>    # or: npm stage reject <stage-id>
```

A staged version holds its version number, so a bad stage must be rejected
before the same version can be staged again.

It is a job in that workflow, not a separate `on: release` workflow, on
purpose: a release created with `GITHUB_TOKEN` does not trigger other
workflows, so a `release: published` trigger would never fire for
release-please's releases.

It authenticates with npm **trusted publishing** (OIDC, `id-token: write`), so
there is no `NPM_TOKEN` secret. `--provenance` is passed explicitly because
`npm stage publish` defaults it to false. That needs a trusted publisher on
npmjs.com for `@formulavize/renderer-minimal-formulavize`: repository
`formulavize/renderer-minimal-formulavize`, workflow `release-please.yml`, no
environment, and **"Allow npm publish" left unticked** — the workflow only ever
runs `npm stage publish`, which is always allowed, and leaving direct publish
off is what npm recommends. Renaming the workflow file breaks publishing until
that setting is updated. `npm stage` is recent: it was verified against npm
11.19 (Node 26.7), and the job relies on the npm bundled with the Node 26 that
`setup-node` resolves. Provenance also requires `repository.url` in
`package.json` to keep matching the repository.

A manual fallback, from the tagged commit:

```sh
pnpm publish --access public
```

release-please runs from a manifest config: `release-please-config.json` holds
the settings and `.release-please-manifest.json` the current version, which each
release PR bumps along with `package.json`. Do not edit either version by hand.
`include-component-in-tag` is `false` so tags stay plain `vX.Y.Z`, like
`v1.0.1`; manifest mode otherwise defaults to
`renderer-minimal-formulavize-vX.Y.Z`, which would not match the existing tags.
No `bootstrap-sha` is needed: `v1.0.1` was itself cut by release-please, so the
first release PR starts from that tag.

`prepack` is `run-s build test`, so packing or publishing rebuilds and retests
first — a stale `dist/` cannot be published by accident.

`@formulavize/renderer-api-formulavize` must be published **before** this
package, since this one peer-depends on it. Consumers resolve from the registry,
not a workspace link, so local edits are invisible to the editor until a
publish.
