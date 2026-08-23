# Agent guidelines — turso-explain

The Turso Plan Visualizer. It draws the output of Turso's
`EXPLAIN QUERY PLAN FORMAT=JSON` as a dataflow graph you can pan, zoom and
click. There is one deliverable: `index.html`. It is the whole application —
markup, CSS and JavaScript in a single file, no build step, no dependencies,
no backend. `examples.js` rides along as an optional second file. Both are
copied verbatim to GitHub Pages.

`README.md` covers how to *use* the tool. This file covers how to *change*
it. Do not duplicate the README here.

## Repo layout

| Path                                          | What's in it                                                                                                                                                                                |
|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `index.html`                                  | The entire app: ~1070 lines. CSS in one `<style>` block (L7-163), markup (L165-209), all JS in one inline `<script>` (L211-1068).                                                           |
| `examples.js`                                 | **Generated.** Sets `window.PLAN_EXAMPLES = [{ name, plan }, …]` — 11 pre-computed plans. Never hand-edit; regenerate it.                                                                   |
| `scripts/gen-examples.mjs`                    | Node script that regenerates `examples.js` by running the demo queries through a `tursodb` binary. The query list lives in its `EXAMPLES` array.                                            |
| `scripts/demo-schema.sql`                     | Schema + seed data the example plans are built against. Shaped so the optimizer shows off (indexed and unindexed joins, a computed join key that forces a hash join, `ANALYZE` at the end). |
| `.github/workflows/pages.yml`                 | Deploy to GitHub Pages.                                                                                                                                                                     |
| `docs/screenshot.png`                         | Only used by the README. Not part of the app.                                                                                                                                               |
| `README.md`, `LICENSE.md` (MIT), `.gitignore` | Ignores `node_modules/` and `_site/`.                                                                                                                                                       |

There is no `package.json`, no lockfile, no bundler, no linter config, and no
test suite. Do not add one casually — see Constraints.

## How it works

### The pipeline

`visualize(text, updateHash = true)` (~L915) is the single entry point for
every input path (paste, Visualize button, Ctrl/Cmd+Enter, file drop, share
link, examples dropdown):

1. `JSON.parse` the text. Bad JSON → message in `#error`, bail.
2. Reject anything without an array `plan.nodes`.
3. `renderPlan(plan)` inside a try/catch.
4. **After** rendering, compare `plan.version` against `FORMAT_VERSION`
   (`1`, ~L899). A mismatch shows an amber warning but the graph still
   renders — the version check never blocks drawing.
5. `stripEqpPrefix(plan.sql)` drops the leading `EXPLAIN QUERY PLAN
   [FORMAT=…]` and shows the rest in the sidebar.
6. `refreshShareHash(raw)` rewrites the URL fragment — skipped when the plan
   *came from* a link.

`renderPlan(plan)` (~L827) wipes the SVG, builds the graph model, measures
it, places it, renders it, fits the viewport, and rebuilds the EQP text tree.

### Flat nodes → drawn graph

The plan's flat `nodes` list is **not** drawn one-to-one. Three transforms:

- `buildTree(plan)` (~L254) — rebuild the parent/child tree from `id` /
  `parent`. `parent: null` means root.
- `buildGraph(plan)` (~L580) — split the roots into pre-materialized CTE
  clusters (driven by `plan.cte_materializations`) and the main flow.
  Clusters are laid out to the left of the main flow.
- `buildFlow(nodeList, resultColumns)` (~L455) — **the core.** For one level
  of children it bins nodes into `ACCESS_TYPES` / `STAGE_TYPES` /
  `SIDE_TYPES` / `compound` / `hash_build` (~L448-450), then:
    - folds the access nodes into a left-deep chain of *synthetic* join
      elements — "nested loop", "semi join", "anti join", "outer nested loop",
      or "probe + match" for hash joins;
    - resolves each `hash_join` node's `op.build_node` to the sibling that
      fills its hash table, draws that sibling as the join's build input, and
      drops it from the join order so it is not also drawn as its own step
      (`buildInput` / `hashJoinEl`, ~L459-509);
    - hangs `list_subquery` / `scalar_subquery` off the base with dashed
      "per row ↻" or "once, before loop" edges;
    - stacks pipeline stages (sort, group, distinct) on top in plan order;
    - caps the main flow with a `result` card.

So a drawn card may be synthetic with no counterpart in the JSON. Only cards
carrying `card.planNode` are real plan nodes, and only those get a click
handler for the details panel.

### The element model

`el(card, inputs, inEdges)` (~L270) returns
`{ uid, card, panel, inputs, inEdges }`. Two flavors:

- **card** — a drawn box: `{ kind, title, subs, badges, planNode }`.
- **panel** — via `panelEl(title, cls, inner)` (~L380): a labeled dashed
  container wrapping exactly one inner flow. Classes: `mat` (materialize),
  `sub` (subquery/coroutine), `arm` (compound arm), `rec` (recursive).

Cross-links that break the tree shape use a two-sided key. A provider sets
`provideKey` (e.g. `"cte:0"`, `"recstep:17"`), a reader sets `refKey` +
`refLabel`, and `drawRefEdges(g)` (~L752) draws the dashed connector after
everything else is placed. That is how a shared-CTE reader links back to its
materialization cluster, and how a recursive step loops back to the queue.

### Layout

Hand-rolled, bottom-up, no library.

- `textWidth(s, px) = s.length * px * 0.62` (~L606) — a character-count
  estimate, not real text measurement. Widths are approximate by design.
- `measure(e)` (~L608) sizes each element depth-first: `cw`/`ch` for the
  card, `tw`/`th` for the whole subtree. Card width is clamped to a max of
    330.
- `place(e, x, y)` (~L647) assigns absolute `x`/`y` and `cardX`/`cardY`,
  centering each element over its inputs. **Roots are at the top and inputs
  go below**, which is why data reads bottom → top.
- Spacing constants at ~L249: `CARD_W`, `GAP_X`, `GAP_Y`, `PANEL_PAD`,
  `PANEL_TITLE`.

### Rendering

SVG DOM. No canvas, no HTML elements inside the graph. Everything is built
with `make(tag, attrs, parent)` (~L677), a thin `createElementNS` wrapper.
`renderEl(e, g)` (~L686) recurses: it draws input edges as cubic Beziers
first, then the panel rect or the card.

Colors are stored in JS as literal `"var(--amber)"` strings in `KIND_STYLE`
(~L217) and written straight into SVG `fill` / `stroke` attributes. The real
palette lives in the `:root` block at the top of the file (~L8-30). To
recolor anything, change the CSS variable, not the JS.

Container panels paint *after* the nodes they hold, so `.panel-box` and
`.panel-title` are `pointer-events: none` (~L156). Removing that breaks
clicking on every node inside a container — that was commit `d3b1e49`.

### Viewport

`view = { x, y, w, h }` written to the SVG `viewBox` by `applyView()`
(~L793). Wheel zooms about the cursor, mousedown+mousemove pans, `fit()`
(~L794) frames `contentBox` (from `gRoot.getBBox()`) with a 40px margin,
matched to the container aspect ratio. `window.resize` refits.

### Share links

`#plan=<base64url of deflate-raw JSON>` (~L983-1038). `refreshShareHash`
compresses with `CompressionStream("deflate-raw")` and falls back to
`#planb64=<base64url of plain JSON>` when `CompressionStream` is missing.
`loadFromHash` reads both. The plan lives in the fragment, which browsers
never send to the server — keep it that way. `history.replaceState` is used
so rendering does not spam browser history.

## Where to look

| Task                                              | Where in `index.html`                                                                                                                                                                                                                                       |
|---------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Change a node color or kind label                 | `KIND_STYLE` ~L217, `LEGEND` ~L237, palette `:root` ~L8                                                                                                                                                                                                     |
| Support a new `op.type`                           | Add a `case` to `accessCard` (~L289) or `stageCard` (~L406), then add the type to `ACCESS_TYPES` / `STAGE_TYPES` / `SIDE_TYPES` (~L448). Unknown types already fall through to a generic `join` card titled with `node.detail` — they render, just plainly. |
| Change join badges (LEFT JOIN, EXISTS, COVERING…) | `joinBadges` ~L278 and the `badges.push` calls in `accessCard`                                                                                                                                                                                              |
| Change join shape or ordering                     | `buildFlow` ~L455                                                                                                                                                                                                                                           |
| Hash join build/probe pairing                     | `buildInput` map ~L459, `buildSideEl` / `hashJoinEl` ~L490                                                                                                                                                                                                  |
| UNION / INTERSECT / EXCEPT                        | `compoundEl` ~L554                                                                                                                                                                                                                                          |
| Recursive CTEs                                    | `recursivePanel` ~L387                                                                                                                                                                                                                                      |
| Shared CTE clusters and their dashed links        | `buildGraph` ~L580, `drawRefEdges` ~L752                                                                                                                                                                                                                    |
| Card size, gaps, spacing                          | constants ~L249, `measure` ~L608, `place` ~L647                                                                                                                                                                                                             |
| Edge curves and edge labels                       | `renderEl` ~L690-712, `drawRefEdges` ~L752                                                                                                                                                                                                                  |
| Card drawing (rect, accent bar, text, badges)     | `renderEl` ~L725-750                                                                                                                                                                                                                                        |
| Pan / zoom / Fit                                  | ~L787-821                                                                                                                                                                                                                                                   |
| Node details panel                                | `showDetails` ~L880, wired in `renderEl` ~L747                                                                                                                                                                                                              |
| EQP text toggle                                   | `renderRawTree` ~L866, button handler ~L955                                                                                                                                                                                                                 |
| Share-link encoding                               | `toB64url` / `fromB64url` / `pipeBytes` / `refreshShareHash` / `loadFromHash` ~L987-1038                                                                                                                                                                    |
| Input, errors, version check                      | `visualize` ~L915, `FORMAT_VERSION` ~L899                                                                                                                                                                                                                   |
| File drop                                         | ~L969-981                                                                                                                                                                                                                                                   |
| Examples dropdown                                 | ~L1043-1058                                                                                                                                                                                                                                                 |
| Embed mode                                        | CSS `body.embed` / `body.noside` ~L101-102, boot ~L1063-1067, `#side-toggle` ~L959                                                                                                                                                                          |
| Sidebar / canvas / SVG CSS                        | three commented CSS sections at ~L57, ~L109, ~L142                                                                                                                                                                                                          |

## Plan JSON format

The tool reads exactly five top-level fields: `version`, `sql`,
`result_columns`, `nodes`, `cte_materializations`. Only `nodes` is required;
everything else is optional and guarded.

Each node is `{ id, parent, detail, op }`. `op.type` discriminates the union.
Types handled today: `scan`, `search`, `multi_index`, `index_method`,
`hash_join`, `hash_build`, `constant_row`, `order_by`, `group_by`,
`distinct`, `distinct_aggregate`, `compound`, `compound_arm`,
`list_subquery`, `scalar_subquery`, `recursive_setup`, `recursive_step`.

**The format is owned upstream by the `turso` repo, in
`docs/eqp-json.md`.** Format changes originate there, not here. That doc
marks the format as not yet stable. This repo only consumes it, so a format
change means: bump `FORMAT_VERSION` (~L899), teach `accessCard` / `stageCard`
/ `buildFlow` about the new shape, and regenerate `examples.js`.

Version handling is deliberately lenient: an unknown version warns and still
draws. Do not turn that into a hard failure.

## Constraints

These are the rules that make the tool what it is. Breaking any of them is a
real regression, not a style nit.

- **No build step.** `index.html` is served as-is. No transpiling, no
  minifying, no JSX, no TypeScript, no module bundler.
- **No dependencies.** No npm packages at runtime, no framework, no
  layout/graph library. Everything is hand-rolled vanilla JS.
- **Must work from `file://`.** Open the file directly and it works. No
  fetch, no XHR, no ES module imports (they would hit CORS on `file://`);
  `examples.js` is loaded with a plain `<script src>`, and the code guards
  with `Array.isArray(window.PLAN_EXAMPLES)` so `index.html` alone still
  works if `examples.js` is missing.
- **No external network at runtime.** The only absolute URLs in the file are
  the GitHub link in the header and the SVG namespace string. Do not add
  CDN scripts, web fonts, analytics, or remote images. Nothing about a
  pasted plan may leave the browser.
- **Embed mode must keep working.** `?embed=1` hides the header; with a
  `#plan=` fragment it also folds the sidebar away. The `◧` button must
  always bring the sidebar back.
- **Style:** `"use strict"`, plain functions, `const`/`let`, no classes, no
  `this`. Section headers are `/* ==== */` banners. Comments explain *why*,
  in plain language — match that.
- **CSS** stays in the one `<style>` block, organized as: `:root` variables,
  base/header, `/* ---- sidebar ---- */`, `/* ---- canvas ---- */`,
  `/* ---- svg node styles ---- */`. New colors go in `:root` as variables.

## Testing and verifying

**There is no test suite and no `npm test`.** Do not invent one. Verification
is manual, in a browser:

1. Open `index.html` directly (`file://`). The empty state should show.
2. Pick each entry in the **Examples** dropdown. Every one should render
   without an error banner. The examples cover the interesting shapes:
   nested loops, index search, hash join, shared CTE, recursive CTE,
   compound `UNION`, correlated and IN subqueries, multi-index OR, window
   function.
3. Click nodes — the details panel should open, including nodes *inside*
   dashed container panels (the historical bug).
4. Toggle **EQP text** and compare the tree against the same query's plain
   `EXPLAIN QUERY PLAN`.
5. Press **Copy link**, open the URL in a fresh tab. It must render the same
   graph without touching the textarea.
6. Append `?embed=1` to that URL: header gone, sidebar folded, `◧` restores
   it.
7. Bad input: paste `{`, then `{"nodes":"x"}`, then a plan with
   `"version": 99`. Expect a red error, a red error, and an amber warning
   with the graph still drawn.
8. Drag a `.json` plan file anywhere on the page.

If a change touches layout, check a big plan (the "Kitchen sink" example) —
overlapping cards and edges are the usual failure mode, and nothing catches
them but looking.

Past changes were verified by driving `file://.../index.html` with Playwright
ad hoc. Playwright is not a repo dependency and no browsers are installed by
default; if you go that route, install a browser first and do not commit any
scaffolding.

## Regenerating examples

Only needed when the plan JSON format changes upstream, or when you add or
change a query in the `EXAMPLES` array in `scripts/gen-examples.mjs`.

```console
$ node scripts/gen-examples.mjs path/to/tursodb
```

Needs a `tursodb` binary built with `FORMAT=JSON` support. The script creates
a temp database, applies `scripts/demo-schema.sql`, runs each query through
`EXPLAIN QUERY PLAN FORMAT=JSON`, and rewrites `examples.js` wholesale. It
throws if any query yields non-JSON or an empty `nodes` array. It also
deletes its temp directory on the way out.

Regenerating changes every plan in the file, so review the diff for real
format differences rather than skimming it.

## Deploy

`.github/workflows/pages.yml` runs on push to `main` (and to `claude/**`, a
leftover bootstrap allowance) or via `workflow_dispatch`. It copies exactly
`index.html` and `examples.js` into `_site/` and publishes that to GitHub
Pages, with `actions/configure-pages` `enablement: true` so the site
self-creates on first run.

**Only those two files ship.** Anything the app needs at runtime must live
inside them, or be added to the `cp` line in the workflow.

## Commit messages

Follow what's already in `git log`: an optional lowercase scope, then a
lowercase imperative summary, no trailing period.

```text
[scope: ]<imperative summary>

<why the change is needed and what it fixes>

Tests: <how it was verified>
```

Real examples from this repo: `make container boxes click-transparent`,
`pages: auto-enable the Pages site on first deploy`. Bodies explain intent,
not the diff. The `Tests:` trailer names what was actually exercised.
