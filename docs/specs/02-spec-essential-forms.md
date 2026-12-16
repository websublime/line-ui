# SPEC: Phase 2 — Essential Forms

**Status:** APPROVED — 2026-12-16, after the coherence review (PROCESS §5) passed with three consecutive clean rounds (51, 52
and 53) of the plan↔PRD, spec↔research and spec↔ARCHITECTURE lenses and a coordinator, under Miguel's convergence rule
(2026-12-02, reconfirmed 2026-12-15) and his phase-review scope ruling (2026-12-15; §6.C.3). Miguel approved SD1–SD25 on 2026-11-30, SD26–SD42 and the SD5 consequence on 2026-12-02, SD43, SD44, SD45 and the SD6
consequences on 2026-12-03, SD46, SD47 and SD48 on 2026-12-04, and SD48's fork 1 and five SD48 consequences on 2026-12-09, and the consequences each row's Origin records; the main session corrected SD40's mechanism and added
consequences to SD6, SD9, SD29, SD35 and SD43 on 2026-12-03, to SD6, SD27, SD28, SD44, SD45 and SD46 on 2026-12-04, and to SD6, SD32, SD42, SD43 and SD48 on 2026-12-09.
§11.1 is resolved.
**Author:** Ada (architect), for row 01-Z34
**Date:** 2026-11-30
**Phase target:** line://ui v0.3.0
**Source PRD:** [`docs/PRD.md`](../PRD.md) (v0.8.40)
**Source Plan:** [`docs/plans/02-plan-essential-forms.md`](../plans/02-plan-essential-forms.md) (APPROVED; revised by rows
01-Z27, 01-Z29, 01-Z30, 01-Z31 and 01-Z34)
**Source Architecture:** [`docs/ARCHITECTURE.md`](../ARCHITECTURE.md) (v0.8.32)
**Source MANIFESTO:** [`docs/MANIFESTO.md`](../MANIFESTO.md) (revised 2026-11-27)
**Source decisions:** `docs/context/01-z29.md` (D1–D33, the follow-up decisions and the review round 1 rulings, all
binding); `docs/context/01-z29-register.md` (the options and evidence behind them); `docs/context/01-z34.md` (Miguel's
01-Z34 rulings and the main-session defaults of the coherence review)
**Source Research:**
- R1 — [`docs/research/02-research-zag-form-machines.md`](../research/02-research-zag-form-machines.md)
- R2 — [`docs/research/02-research-form-associated-contract.md`](../research/02-research-form-associated-contract.md)
- R3 — [`docs/research/02-research-field-labelling.md`](../research/02-research-field-labelling.md)
- R4 — [`docs/research/02-research-select.md`](../research/02-research-select.md)
- R5 — [`docs/research/02-research-date-input.md`](../research/02-research-date-input.md)
- R6 — [`docs/research/02-research-a2ui-form-types.md`](../research/02-research-a2ui-form-types.md)
- R6 round 2 — [`docs/research/02-research-a2ui-form-types-round2.md`](../research/02-research-a2ui-form-types-round2.md)
  (`@a2ui/web_core` 0.17.0 and 0.18.0; added by §12 AM-001)
- R7 — [`docs/research/02-research-progressive-enhancement-ssr.md`](../research/02-research-progressive-enhancement-ssr.md)
- R8 — [`docs/research/02-research-packaging-weight.md`](../research/02-research-packaging-weight.md)
- R9 — [`docs/research/02-research-fieldset.md`](../research/02-research-fieldset.md)
- R10 — [`docs/research/02-research-theming-showcase.md`](../research/02-research-theming-showcase.md)
- R11 — [`docs/research/02-research-host-write-lifecycle.md`](../research/02-research-host-write-lifecycle.md)

**Locators.** Every `file:N` locator resolves in the worktree of row 01-Z34, which is `origin/main` plus the row commit.
"R1"–"R11" name the Phase 2 notes above; a Phase 1 note is named "Phase 1 research". "Phase 1 spec" is
`docs/specs/01-spec-core-primitives.md` through AM-128. "D1"–"D33" are Miguel's decisions in `docs/context/01-z29.md`,
and the stream D rows are written "row D1"–"row D3". "C1"–"C15" are this spec's component rows, and the agent contract
rules of ARCHITECTURE §17.2 are written "rule C1"–"rule C9"; in the verbatim criteria of §9, "C4" is rule C4, "§5.2" and
"§5.3" are PRD sections, and "§5.5" is plan §5.5. "SDn" is a
row of this spec's §10; a Phase 1 row is written "Phase 1 spec SDn", except "the SD76 widening", the Phase 1 peer-range
duty that keeps its name. Phase 2 component specs pin this spec through its last `AM-nnn` (PROCESS §3).

> **What this document is.** The implementation specification for Phase 2 of line://ui. It is the contract for the
> shared form layer in `line-core`, the controller changes, the 15 form components as a set, the agent-driven UI work,
> platform and release, documentation, the site showcase and the cross-cutting test rules. Section §10 records every
> phase decision it rests on, and §10.2 maps every question the plan left to it.
>
> **What this document is NOT.** It is not a plan; scope, streams and exit criteria belong to the plan. It is not
> research; facts come from R1–R11, and a fact no note probed carries `[INFERENCE]` and becomes a gate. It is not a
> component spec; each component's anatomy details, keyboard map and parts belong to `docs/specs/0023`–`0037`, which
> this spec binds through rules and probe gates (plan §2.1).

---

## 1. Goals

1. Ship a shared form-control layer in `line-core` that gives every form-associated Phase 2 component the native form
   contract: value, default value, validity, reset, restore, disabled, the error-after-interaction state and implicit
   submission (plan §1, §4.1, O1 (a)).
2. Give `LineMachineController` an opt-in start after the first render and a run-time catch that switches to the
   static fallback, the run-time catch only after a probe shows where it can sit (D5, D8; plan §4.1).
3. Ship the 15 form components of PRD §7.4 in the `@websublime/line-components` umbrella, the validating set
   (SearchInput, Field, Checkbox) with Input and PasswordInput first, then the other 10, each with its descriptor
   (plan §2.1, §6, O1; §10 SD47).
4. Prove the native form contract of plan §2.3 for every form-associated component, and for Input, Textarea and
   PasswordInput (§10 SD46) through the author's slotted native control, in Chromium, Firefox and WebKit, with Linux
   WebKit in CI (plan §2.3, §5.3).
5. Map the five A2UI basic form types, each in `<line-field>`, on A2UI v0.9.1 and v1.0, and end the renderer preview at
   the phase exit (plan §2.4, O3 (b); PRD §7.4 `docs/PRD.md:977`).
6. State one rule for every form control the surface creates inside a host-page `<form>` (plan §2.4, §7.2; R6 §2.4).
7. Document forms: the Storybook `Patterns` section with the floating label, a forms guide and Getting Started (plan
   §2.5, §4.5).
8. Build the site's Theming showcase with five Phase 2 controls and deploy it at `line-ui.websublime.com` (plan §2.8,
   O5 (b), D31).
9. Release every package in `0.3.x` through `release.yml` with provenance, each package's first Phase 2 `minor` as its
   `0.3.0` (plan §2.6, §2.7, §7.4).

---

## 2. Non-Goals

These stay out of Phase 2, and no task in this spec introduces them (plan §3).

- Combobox, Date Picker and Time Picker, the Phase 4 refinements of ChoicePicker and DateTimeInput
  (`docs/ARCHITECTURE.md:1687`).
- `line-form`, cross-field validation and FloatingField (PRD §7.11; ARCHITECTURE §7 `:425-426`).
- A `native-mobile` prop on Select (ARCHITECTURE §16.2 `:1518`).
- WebMCP for form-associated elements (ARCHITECTURE §17.8 `:1750`).
- Server-side A2UI → `<line-*>` HTML, and model-authored markup (PRD Appendix D; ARCHITECTURE §17.8).
- `@zag-js/field` and `@zag-js/fieldset`, which have only 2.0.0-next releases (plan §3; R1 §2.1).
- SSR/SSG support. R7 is the investigation O8 (a) asked for, and §10 SD22 states only an authoring rule; no row ships
  SSR support (plan §3).
- A DateInput range selection (`selectionMode: "range"`). PRD §4.2 lists a single DateInput (`docs/PRD.md:283`;
  R5 §6 Q12).
- Lazily created `line-core` reset sheets. R7 §7 Q7 makes that change its own row, and Phase 2 opens none.
- SSR rows for Avatar, AvatarGroup and Badge. SSR is no requirement, so R7 §2.5 is the record (R7 §7 Q8).
- Component internals: parts, slot names beyond those this spec fixes, keyboard maps and machine shapes. Each
  component spec owns them (plan §2.1).

---

## 3. Architecture Summary

### 3.1 Packages and apps

Phase 2 adds no package and no layer edge. The nine published packages and the two apps keep the Phase 1 layout
(Phase 1 spec §3.1).

| Package or app | What Phase 2 changes | Stream |
|---|---|---|
| `@websublime/line-core` | The `FormControl` mixin (§10 SD1), the controller start option and the run-time catch | F |
| `@websublime/line-components` | 15 components: 12 independent subpaths and 3 light-DOM families; the Zag machines and `@internationalized/date` as dependencies | C, P |
| `@websublime/line-genui` | `@a2ui/web_core` 0.18.0, the v1.0 `line` and `basic` catalogs, the surface on both protocol versions, the five form types, the surface form rule, the live write-back | G |
| `@websublime/line-icons` | No code change; `./a2ui` leaves preview at the phase exit with the renderer (`docs/ARCHITECTURE.md:1743`) | G, P |
| `line-tokens`, `line-colors`, `line-schemas`, `line-themes`, `line-utils` | No Phase 2 change; the phase-exit row takes each to `0.3.0` | P |
| `apps/storybook` | Stories of the 15 components, the `Patterns` section, the forms guide, Getting Started | C, D |
| `apps/site` | The `/theming/` route | S |
| `scripts/` | The per-machine size table (`scripts/report-size.mjs`) | P |
| `packages/line-components/__tests__/cdn.e2e.ts` | The derived CDN import map | P |
| Root `package.json` and `bun.lock` | Playwright 1.66 when it ships | P |

### 3.2 Layer edges

`lint-layers` keeps the Phase 1 `ALLOWED_EDGES` block unchanged (Phase 1 spec §3.3). The new dependencies are
third-party: the `@zag-js/*` machines and `@internationalized/date` in `line-components` (D22, D23; R8 §2.7). No
component imports another (MANIFESTO Law 4, `docs/MANIFESTO.md:45`; Phase 1 spec §10 SD4).

### 3.3 How the form pieces fit

A form-associated control has three layers. The host carries the form contract through `ElementInternals`. The machine
drives behaviour inside the shadow root. Any native input inside that shadow root has no form owner and never joins the
page's form (R1 §2.3, probe P1).

```
<form>                                    author's light DOM
 └─ <line-field>                          orchestrator: reads native events and validity,
     │                                    sets ARIA reflection properties on its control (D11, D12)
     ├─ <label slot="label">              author
     ├─ <line-search-input name="q">      form-associated host: FormControl layer → ElementInternals
     │    └─ #shadow-root                 machine through LineMachineController (start after first render)
     │         └─ <input part="input">    role element; no form owner, never in FormData (R1 §2.3)
     └─ <span slot="error">               author, or the surface

 └─ <line-input>                          frame and state reflection; host shape per §10 SD6 (PasswordInput alike, SD46)
      └─ <input name="email">             author's slotted control: the only form participant (D1)

 └─ <line-fieldset>                       reads, never writes (D19)
      └─ <fieldset disabled>              author's native fieldset: the disabled source (R9 §2.10 C)
```

- The layer holds the value, the default, the validity and the interaction state on the host, independent of the
  machine. In fallback the template's own native controls write through the layer, so the form keeps working when the
  machine does not (D5; R1 §2.10).
- Input, Textarea and PasswordInput (§10 SD46) take the author's native control in light DOM, which participates
  natively before upgrade, after upgrade and without JavaScript (D1; MANIFESTO Law 8 `:53`; R7 §2.2, §2.3
  `[INFERENCE: R7's adopt shape is not form-associated; the SD6 host is, and the C1 gate covers it]`).
- Select, Radio Group and Toggle Group are light-DOM families. Their parts are elements the author writes inside the
  family host, so every ID reference stays in one tree (D6; ARCHITECTURE §12 `:597`; R4 §2.5).

---

## 4. Package Inventory & Exports

### 4.0 Ownership by file class

This table replaces the Phase 1 spec §4 table for Phase 2 work. PROCESS §4 points at "Phase 1 spec §4" today
(`docs/PROCESS.md:108`), and the ledger PR aligns that pointer (plan §4.0, §10 step 6). The rules of the Phase 1 table
carry over. Each P, C, G, D and S owner is the accountable supervisor (§6 Owner lines; plan §4.0), and Z rows name the
main session. When a task touches a class the table gives the other supervisor, the orchestrator dispatches that
supervisor on the same branch, one after the other. The second dispatch adds no changeset entry, and the accountable
supervisor writes the changeset entry last (PROCESS §4, §6). "wc" cites `.claude/agents/webcomponents-supervisor.md` and
"infra" cites `.claude/agents/infra-supervisor.md`, at their current lines.

| File class | Edited by | Evidence |
|---|---|---|
| `.github/workflows/*` and `.githooks/*` | infra-supervisor | infra:98-100 |
| `playwright.config.ts` and `bun-test-preload.ts` (closed list) | infra-supervisor | infra:104 ("Test harness plumbing") |
| Root `package.json` (scripts and `devDependencies`) and `bun.lock` | infra-supervisor | infra:97 ("Bun workspace topology, root scripts"); wc:112 escalates "workspace topology" |
| Per-package `package.json` build wiring: scripts, `dependencies` (each Zag machine and `@internationalized/date` included), `peerDependencies` (the SD76 widening included), `devDependencies`, `files`, `customElements`, and every `exports` entry the next row does not cover | infra-supervisor | infra:97 ("per-package `package.json` build wiring and `exports` maps") |
| An `exports` entry and its `vite.config.mjs` entry that a C or G row adds for the subpath it ships (the 15 component subpaths; G2's v1.0 catalog file in `line-genui`) | webcomponents-supervisor | Phase 1 spec §4 (AM-021 default): the entry exposes the source the row ships (wc:100-103) |
| Per-package build config other than the row above: `packages/*/vite.config.mjs`, `packages/*/tsconfig*.json`, `packages/*/custom-elements-manifest.config.mjs` | infra-supervisor | infra:97 (closest stated scope, as Phase 1 spec §4) |
| `apps/site` scaffold, deploy config and `apps/site/package.json` | infra-supervisor | infra:103 |
| `apps/storybook` build wiring (`.storybook/main.ts`, the wiring in `.storybook/preview.ts`, `apps/storybook/package.json`) | infra-supervisor | infra:104 ("Storybook build wiring") |
| `apps/site` page content, its client modules and its tests (`apps/site/__tests__/theming.e2e.ts` included) | webcomponents-supervisor | infra:107 ("docs content → `webcomponents-supervisor`"), as Phase 1 spec §4 |
| Storybook stories and MDX (the `Patterns` section, the forms guide and Getting Started included) | webcomponents-supervisor | wc:106 |
| Package source `packages/*/src/` (the `FormControl` mixin, the controller, the components, `line-components/src/shared/*`, `line-genui/src/**`), CSS, every file under a package's `__tests__/` and under `apps/storybook/__tests__/` (the form fixtures, `cdn.e2e.ts` and `bundle-splitting.test.ts` included), package `README.md` | webcomponents-supervisor | wc:96-107; infra:107 |
| `biome.json`; generator scripts (`scripts/emit-catalog.mjs` included) | webcomponents-supervisor | wc:96-97, :100-101, :107, as Phase 1 spec §4 |
| `scripts/publish.mjs`, `.changeset/config.json`, `scripts/verify-peer-ranges.mjs`, `scripts/release-records.mjs` | infra-supervisor | infra:101 ("Changesets config and the release pipeline"); the last two run as workflow steps (infra:98) |
| `scripts/lint-layers.mjs`, `scripts/verify-pack.mjs`, `scripts/report-size.mjs` | infra-supervisor | infra:123; Phase 1 spec §4 (closest stated scope infra:98, :101) |
| `.npmrc`, `bunfig.toml`, `tsconfig.base.json`, `vite.config.shared.mjs` | infra-supervisor | infra:97, :102 |
| Any other file, including the task's changeset entry and its `AM-nnn` rows | the accountable owner (the main session for Z rows) | No class above; both definitions name changeset entries (wc:107) |

### 4.1 `@websublime/line-core`

- **New module.** `src/form-control.ts` holds the `FormControl` mixin and its member types (§6.F.1; §10 SD1). The root
  `"."` entry re-exports them, as it re-exports `FormAssociated` (Phase 1 spec §6.C.2). No new subpath is added, so a
  jsDelivr `+esm` page resolves one copy of the layer and one `INTERNALS` Symbol (Phase 1 spec §7.7).
- **New module.** `src/label-writer.ts` holds the label writer (§6.F.1 Field hooks; §10 SD43), which the mixin and
  C1's `shared/slotted-control.ts` use. The root `"."` entry re-exports it and its types, so it adds no subpath.
- **Changed module.** `src/machine/line-machine-controller.ts` gains the start option (§6.F.2) and the run-time catch
  (§6.F.3).
- **Comment fix.** `src/form-associated.ts:48` says "navigation or autofill". No engine ever restores for autofill
  (R2 §2.4, §6 Q10).
- **Manifest.** No `exports`, dependency or peer change. Zag stays at `^1.49.0` (D23).

### 4.2 `@websublime/line-components`

Subpaths follow the ARCHITECTURE §12 rule (`docs/ARCHITECTURE.md:580`). A sub-component that requires its parent shares
the family's subpath, and an independently usable component keeps its own (D6; R8 §2.2).

| Subpath | Registers | Kind | Tier and machine | Form participation |
|---|---|---|---|---|
| `./input` | `line-input` | independent | Custom, `createMachine` on `@zag-js/core` | the author's slotted `<input>` (D1); host per §10 SD6 |
| `./password-input` | `line-password-input` | independent | Custom (settled 2026-11-27), the machine holding only the visibility | the author's slotted `<input type="password">` (§10 SD46); host per §10 SD6 |
| `./search-input` | `line-search-input` | independent | Custom | form-associated, `FormControl` |
| `./date-input` | `line-date-input` | independent | Pre-built, `@zag-js/date-input` (D15) | form-associated, `FormControl` |
| `./textarea` | `line-textarea` | independent | Custom, with its own height-only resize (§10 SD32) | the author's slotted `<textarea>` (D1); host per §10 SD6 |
| `./field` | `line-field` | independent | Custom | none |
| `./fieldset` | `line-fieldset` | independent | Static | none; wraps the author's `<fieldset>` (D19) |
| `./checkbox` | `line-checkbox` | independent | Pre-built, `@zag-js/checkbox` | form-associated, `FormControl` |
| `./radio-group` | `line-radio-group`, `line-radio-group-item` (§10 SD13) | family | Pre-built, `@zag-js/radio-group` | form-associated host, `FormControl` |
| `./switch` | `line-switch` | independent | Pre-built, `@zag-js/switch` | form-associated, `FormControl` |
| `./select` | `line-select`, `line-select-trigger`, `line-select-content`, `line-select-item`, `line-select-group` (`docs/ARCHITECTURE.md:605`), plus any part tag the Select spec adds under the rule | family | Pre-built, `@zag-js/select` | form-associated host, `FormControl` |
| `./toggle-group` | `line-toggle-group`, `line-toggle-group-item` (§10 SD13) | family | Pre-built, `@zag-js/toggle-group` | form-associated host, `FormControl` |
| `./slider` | `line-slider` | independent | Pre-built, `@zag-js/slider` | form-associated, `FormControl` |
| `./number-input` | `line-number-input` | independent | Pre-built, `@zag-js/number-input` | form-associated, `FormControl` |
| `./editable` | `line-editable` | independent | Pre-built, `@zag-js/editable` | form-associated, `FormControl` |

- **Dependencies.** Each C row that ships a pre-built component adds its machine at `^1.49.0`: `@zag-js/checkbox`,
  `radio-group`, `switch`, `select`, `toggle-group`, `slider`, `number-input`, `editable` and `date-input`. C5 adds no
  machine (§10 SD32). C4 adds `@internationalized/date` at `^3.12.4` in its own PR (D22; R8 §6 item 8; §6.C.2 C4; main session 2026-12-14). Every bare
  specifier that line code imports is declared, or the Phase 1 "Undeclared bare specifiers" check fails (Phase 1 spec
  §7.5; R8 §2.7). `@zag-js/password-input` is not a dependency, because PasswordInput is Custom (`docs/PRD.md:281`).
  If C11's §10 SD34 mechanism imports `@zag-js/focus-visible`, C11 declares it at `^1.49.0`, an infra-supervisor edit
  (§5; §6.C.2 C11). C4 declares `@zag-js/live-region` at `^1.49.0`, because its §10 SD39 override imports
  `createLiveRegion` from it (`dist/index.mjs:24-27`), an infra-supervisor edit (§5). `line-components` otherwise
  reaches that package only through Zag machines, `@zag-js/date-input` and, if C11 adds it, `@zag-js/combobox`
  (`combobox.machine.mjs:6`; §10 SD42).
  If C8's §10 SD41 Safari focus imports `isSafari` from `@zag-js/dom-query` (`platform.mjs:29`), C8 declares it at
  `^1.49.0`, an infra-supervisor edit (§5).
- **Version policy.** Every `@zag-js/*` range in `line-core`, `line-components` and the root manifest is a caret on one
  version, `^1.49.0`. Each machine pins its Zag internals exactly, so a consumer tree with mixed Zag versions bundles two
  copies of `@zag-js/core` (R8 §2.4, probe 3.3). The docs tell consumers to keep every `@zag-js/*` package on one
  version (D23; §6.D.3).
- **Registration.** Each subpath adds its `EXPECTED_TAGS` row to `packages/line-components/__tests__/bundle-splitting.test.ts`;
  a family row lists all its tags, and the scan already accepts a subpath's own tags (R8 §2.2 option (a);
  `bundle-splitting.test.ts:204-207`). A host that matches another subpath's tag by name adds an
  `ALLOWED_TAG_REFERENCES` row, as ButtonGroup did (Phase 1 spec AM-090).
- **No barrel.** The root `"."` stays minimal (ARCHITECTURE §12 `:618`).

### 4.3 `@websublime/line-genui`

- `@a2ui/web_core` moves from exactly `0.14.0` to exactly `0.18.0` in row G1, through this spec's §12 AM-001 and
  Phase 1 spec AM-129 (§6.G.1; R6 §2.6, §4 item 12; R6 round 2 §2.1; Phase 1 spec §10 SD6).
- The v1.0 `line` catalog gets its own id and its own emitted file (§10 SD24; D25). `./catalog.json` stays the v0.9.1
  `line` catalog (§10 SD24).
- The peers `@websublime/line-components` and `@websublime/line-icons` read `workspace:^0.1.0 || ^0.2.0`
  (`packages/line-genui/package.json:37-40`). The first Phase 2 PR that adds a `minor` changeset for either package
  widens both to `workspace:^0.1.0 || ^0.2.0 || ^0.3.0` on `main` (Phase 1 spec §7.2, §10 SD76; §7.1).
- No new subpath beyond the v1.0 catalog file. `./a2ui` defines only `line-a2ui-surface` (Phase 1 spec §7.5).

### 4.4 `@websublime/line-icons`

No code change. `A2uiIconName` holds for v1.0, whose Icon enum keeps the same 59 names (R6 §2.5). Its `./a2ui` subpath
leaves preview with the renderer (`docs/ARCHITECTURE.md:1743`; §6.G.9).

### 4.5 `@websublime/line-testing` (private)

- F1 adds `src/form-control.ts` and the `./form-control` export: the F1 test element, a form-associated element with
  an inner native `<input>` in a shadow root attached with `delegatesFocus: true`, as §6.C.1 requires of such a
  control, and an optional own name element registered through the label writer's hook (§6.F.1 Field hooks; R11
  §3.2); its fallback template renders a different inner `<input>` from its machine template, so a flip replaces the
  role element (R11 §3.2, §2.4). C1, C5, C6 and C7 import it by package name, because a test never reaches another package
  by a relative path (Phase 1 spec §7.8; §7.6). Phase 1 spec AM-055 moved `measureHostUpdates` to `./update-rate` for
  the same reason.
- The package keeps no `@websublime/*` in `dependencies` or `peerDependencies` (Phase 1 spec §4.6), so the module
  defines the element from the `FormControl` mixin and base class that the importing test passes in, takes a controller
  class and a machine from the importing test too, for the F3 and C6 flip cases and the restore-before-start case
  (§6.F.3; §6.C.2 C6; R1 probe P6), and imports no
  `@websublime/line-core` itself `[INFERENCE: the shape is unprobed; F1 proves install, typecheck and lint-layers]`.
- The Phase 1 spec §4.6 manifest gains the export through an `AM-nnn` that F1 lands (§11.2). A package declares
  `@websublime/line-testing` in `devDependencies` when its tests first import it (Phase 1 spec §4.6).

---

## 5. Repository Layout

New and changed files, by the row that creates them. File classes follow §4.0.

| Path | Row | Owner |
|---|---|---|
| `packages/line-core/src/form-control.ts` (+) | F1 | webcomponents-supervisor |
| `packages/line-core/src/label-writer.ts` (+): the label writer (§6.F.1 Field hooks) | F1 | webcomponents-supervisor |
| `packages/line-core/src/index.ts`, `src/form-associated.ts:48` | F1 | webcomponents-supervisor |
| `packages/line-testing/src/form-control.ts` (+) and its `./form-control` export: the F1 test element (§4.5) | F1 | webcomponents-supervisor; the `package.json` export per §4.0 |
| `packages/line-core/__tests__/integration/form-control/` (+): the fixture pages and the `*.e2e.ts` proofs of plan §2.3 | F1 | webcomponents-supervisor |
| `packages/line-core/src/machine/line-machine-controller.ts` and its tests | F2, F3 | webcomponents-supervisor |
| `packages/line-components/src/<component>/` (+), one directory per subpath of §4.2 | C1–C15 | webcomponents-supervisor |
| `packages/line-components/src/shared/slotted-control.ts` (+): the adopted-control helper Input, PasswordInput and Textarea share (§10 SD6, SD46) | C1 | webcomponents-supervisor |
| `packages/line-components/src/shared/focus-outside.ts` (+): the zag#3088 remedy (§10 SD15) | C11 | webcomponents-supervisor |
| `packages/line-components/__tests__/integration/<component>/`, `__tests__/a11y/<component>.e2e.ts`, `__tests__/visual/<component>.visual.ts` and baselines (+) | C1–C15 | webcomponents-supervisor |
| `packages/line-components/package.json` (`exports` keys) and `vite.config.mjs` entries | C1–C15 | webcomponents-supervisor |
| `packages/line-components/package.json` (`dependencies`), `bun.lock` | C rows; C4 adds `@zag-js/live-region` (§10 SD39) and `@internationalized/date` (D22); C8 adds `@zag-js/dom-query` only if its §10 SD41 focus imports `isSafari`; C11 adds `@zag-js/focus-visible` only if its §10 SD34 mechanism imports it (§4.2) | infra-supervisor |
| `packages/line-genui/src/catalog/descriptors/<component>.ts` (+) | C1–C15 | webcomponents-supervisor |
| `packages/line-genui/src/catalog/**`, `src/a2ui/**`, `__tests__/**` | G1–G9 | webcomponents-supervisor |
| `packages/line-genui/package.json` (`@a2ui/web_core` pin, peers, the v1.0 catalog export) | G1, G2, first `minor` PR | infra-supervisor; the v1.0 catalog `exports` key is webcomponents-supervisor (§4.0) |
| `scripts/report-size.mjs` | P1 | infra-supervisor |
| `packages/line-components/__tests__/cdn.e2e.ts` | P3 | webcomponents-supervisor |
| `playwright.config.ts`: a `channel: 'chromium'` project on the full Chromium binary for the autofill gate | C1 | infra-supervisor |
| Root `package.json`, `bun.lock` (Playwright 1.66, `@axe-core/playwright`) | P4 | infra-supervisor |
| `packages/line-testing/package.json` (the `playwright` peer at the root range) | P4 | infra-supervisor |
| `apps/storybook/stories/components/<component>.stories.ts` (+) | C1–C15 | webcomponents-supervisor |
| `apps/storybook/stories/patterns/` (+), the forms guide MDX (+) | rows D1, D2 | webcomponents-supervisor |
| `getting-started.mdx`, including its import map from P3's derived closure (§6.P.3) | row D3 | webcomponents-supervisor |
| `apps/site/src/pages/theming.astro` (+), its client module and site CSS, `apps/site/__tests__/theming.e2e.ts` (+) | S1 | webcomponents-supervisor |
| `apps/site/package.json` (`devDependencies`: `@websublime/line-utils` and `@websublime/line-schemas`, whose `contrastFor(hue, mode)` over `PER_HUE_CONTRAST` and `PER_HUE_CONTRAST_DARK` the readout uses), `bun.lock` | S1 | infra-supervisor |
| `docs/specs/0023-input.md` … `0037-editable.md` (+) | C1–C15, each before its code (§6.C.3) | the accountable owner |
| `docs/COMPETITIVE-COMPONENT-ANALYSIS.md` §4.2 rows | C1–C15 | the accountable owner |
| `docs/retrospective/02-phase-02-retro.md` (+) | Z1 | main session |

---

## 6. Implementation Detail Per Stream

### 6.0 Order

The ledger cuts one row per task below. Row ids are `<Stream><n>` inside the Phase 2 ledger and `02-<Stream><n>`
elsewhere (PROCESS §6). The order follows plan §6 as revised by O1 on 2026-11-27 and 2026-12-04 (§10 SD47) and by this
row on 2026-11-30 and 2026-12-02, which runs G1, G2, G3 and G4 before the first wave (§11.1 Q3).

```
spec APPROVED
 ├─► F1 FormControl mixin
 ├─► F2 controller start option ─► F3 run-time catch (probe gate; after F1 and F2)
 ├─► G1 web_core 0.18.0 ─► G2 v1.0 catalogs and session ─► G3 live write-back, native-control map ─► G4 surface form rule
 │                                       └─► G5 agent Button checks · G6 v1.0 Text headings
 └─► P1 per-machine size table · P3 derived CDN import map
          ▼   (step 3 gate: F1–F3, G2–G4, P1, P3; the table below)
first wave: C3 SearchInput, C6 Field, C8 Checkbox (validating set) + C1 Input, C2 PasswordInput   (Phase 1 P17 before the C1 spec)
          ▼
G7 TextField and CheckBox on both protocol versions (after G5 too)
          ▼
the other 10: C4 C5 C7 C9 C10 C11 C12 C13 C14 C15   (C5 after C1; Phase 1 P17 before the C11 spec)
          ▼
G8 ChoicePicker, Slider, DateTimeInput, TextField longText and number · S1 showcase (after C9–C13) · rows D1, D2, D3 (gates per the table)
          ▼
G9 preview exit (per the step table) ─► P5 phase-exit minors (after the exit sweep) ─► phase-exit Version PR ─► Z1 exit and retrospective
Phase 1 D5 ─► before Miguel merges the first Phase 2 Version PR (its first release) · P4 Playwright 1.66, when it ships; no exit dependency (§6.P.4)
P6 Firefox engine tree (after C6; only P5 and Z1 wait on it, §6.P.6)
```

| Step | Rows | Gate |
|---|---|---|
| 1 | F1, F2, G1, P1, P3 | Spec APPROVED, every §10 row approved. F1 and F2 touch different `line-core` files and may run on parallel branches (PROCESS §4) |
| 2 | F3, G2–G6 | F3 after F1 and F2. G2 after G1; G3, G5 and G6 after G2; G4 after G3 |
| 3 | C1, C2, C3, C6, C8 | F1, F2, F3, G2, G3, G4, P1 and P3 merged, so C8 lands in the per-machine table (§7.4) and each row's Zag dependency chain reaches the derived import map (§6.P.3). Each ships its descriptor in the same PR, on both protocol versions (plan §2.4; PRD §7.3). C1's spec after Phase 1 row P17 (plan §1.2). C2 after C1 (§10 SD46), and C2 merges after its §10 SD45 security review (§6.C.3). C3 joins the first wave by §10 SD47 |
| 4 | G7, P6 | G7 after C1, C2, C3, C6, C8, G3, G4 and G5 merged; P6 after C6. No C, G, D or S row waits on P6; P5 and Z1 do (§6.P.6) |
| 5 | C4, C5, C7, C9–C15 | G7 merged (plan §6). C5 after C1; C9's spec after its probe gate (§6.C.2); C11's spec after Phase 1 row P17; C4, C5 and C9–C15 run their `<line-fieldset>` assertion after C7 merges (§6.C.2 C7); C4 merges after Miguel's iOS VoiceOver decision (plan §10.1) |
| 6 | G8, S1, rows D1, D2, D3 | G8 after C4, C5, C7, C9, C11, C12, C13 and C14; S1 after C9–C13 (D31); row D1 after C1 and C6; row D2 after C1, C5, C6, C7, C11 and G7; row D3 after Phase 1 row D5, P3 and step 5 |
| 7 | G9, P5, Z1 | G9 after every G and agent-exposed C row; P5 after every other row except P4 and Z1, and its ledger row stays `blocked` until the main session has run the exit sweep and the sweep's rows are `done` (§6.P.5; Phase 1 spec §6.P.13); Z1 after P5's Version PR merges. P4 runs when Playwright 1.66 ships and is no exit dependency (§6.P.4) |

- The O4 (c) dependency baseline that plan §6 puts first landed in Phase 1 row 01-Z14: the lock resolves Zag 1.49.0,
  Playwright 1.65.1 and Changesets 3 (Phase 1 spec AM-120, §10 SD77; root `package.json:54`, `:64-65`, `:73`; R1 §2.1
  for Zag 1.49.0).
  No Phase 2 row repeats it.
- In the first wave, C3 and C8 are F1's first `FormControl` consumers (§10 SD47). C2 takes the Input shape (§10 SD46),
  so it uses F1's label writer through `src/shared/slotted-control.ts`, as C1 does, and not the mixin.
- Phase 1 row D5 lands before Miguel merges the first Phase 2 Version PR (its first release) (plan §1.2, §6).

### 6.F Stream F — Form foundation (`line-core`)

#### 6.F.1 F1 — The `FormControl` mixin

- **Owner:** webcomponents-supervisor (plan §4.0). File classes follow §4.0.
- **Deps:** spec APPROVED. Blocks every `FormControl` C row (C3, C4, C8–C15), and C1, C2, C5, C6 and C7, which use
  its label writer (§10 SD6, SD46) or its test element from `@websublime/line-testing/form-control` (§4.5).
- **Changes**
  - `packages/line-core/src/form-control.ts` (+): the `FormControl` mixin, applied over `FormAssociated(LineElement)`
    (§10 SD1). It implements `formResetCallback`, `formDisabledCallback` and `formStateRestoreCallback`, the value
    model of §10 SD2, validity (§10 SD3), the `user-invalid` state (§10 SD4), implicit submission (§10 SD5), the
    `ariaLabelledByElements` and `ariaDescribedByElements` overrides, and the `line-validity-change` event (§10 SD7).
    A component supplies hooks: its value-to-form-value conversion, its constraint set, its role element, its own name
    elements (its label part), the validation anchor and the machine setter that a reset calls.
  - `packages/line-core/src/label-writer.ts` (+): the label writer of the Field hooks below, a unit apart from the
    mixin, so C1, C2 and C5 use it without `FormControl` (§10 SD6, SD43, SD46). It takes the role element, the
    component's own name elements and its label targets (the host, and for a slotted control also the control), whose
    labels it resolves itself (Field hooks below), and forwards a host's `aria-label` and `aria-description` when
    asked. For a slotted control (C1, C2, C5) it also owns, for its three entries (`aria-labelledby`, `aria-label`
    and `aria-description`), the capture at adoption and at each resume, the stop on an observed author change, and a
    release step that restores the captured values, absence included, and it marks every write it makes with
    `takeRecords()`, so the host's `MutationObserver` tells the writer's writes from an author's (§6.C.2 C1; §10 SD48;
    R11 §2.1, §5 G11).
  - `packages/line-core/src/index.ts`: re-exports the mixin, the label writer and their types (§4.1).
  - `packages/line-core/src/form-associated.ts:48`: the restore callback comment names navigation only (R2 §2.4, §5 C6).
  - `packages/line-testing/src/form-control.ts` (+) and the `./form-control` export: the F1 test element, a
    form-associated element with an inner native `<input>`, which also takes a controller class and a machine from the importing test (§4.5). `packages/line-core/__tests__/integration/form-control/`
    (+) holds its fixture pages and the Browser-tier proofs below.
  - A `line-core` changeset. The first of F1 and F2 to merge carries `line-core`'s first Phase 2 `minor`, which
    releases it as `0.3.0`; the other uses `patch` once that Version PR has merged (§7.1).

**Contract**

*Value and default (§10 SD2).*

- The `value` attribute, or `checked` on a checkable control, is the default value, as on native controls. The
  `value` property is the current value. `defaultValue`, or `defaultChecked`, reflects the attribute.
- A user edit or a property write makes the control dirty. While it is not dirty, a change of the attribute moves the
  current value. A reset clears the dirty flag and returns to the attribute.
- Every public input is JSON-serialisable (ARCHITECTURE §17.2 rule C1 `:1634`). A machine type such as Zag's `DateValue`
  is converted at the host boundary (R5 §2.3).

*Form value.*

- The layer MUST call `setFormValue` at connect with the value derived from the default, because no machine reports
  its default through its change callback (R1 §2.4, probe P5, which ran a checkbox; the other machines' defaults from
  R1's source reading `[INFERENCE: read from source; unprobed for the other machines]`; R5 §2.3).
- It MUST call `setFormValue` on every value change, whatever the source: a user edit, a property or attribute write,
  a reset, a restore, or an agent through the surface.
- A multi-value control submits a `FormData` with one entry per value under its `name`. With no `name` it submits
  `null`, because a list of entries skips the name check (R1 §2.9, probes P4 and P11; R1 §5 item 3).
- A number submits `String(valueAsNumber)`, or `""` when the field is empty and `valueAsNumber` is `NaN`, as a native
  number input does; never the locale-formatted display (ARCHITECTURE §16.2 `:1502`; R1 §2.8; §6.C.2 C14).
- A date, a date-time or a time submits the HTML normalized string a native `<input type="date">`,
  `type="datetime-local"` or `type="time"` submits at the same granularity, so a field without date parts submits no
  date (D18; R5 §2.6; §10 SD25, which drops the seconds R5 §4 item 7 recommends).
- A native input inside the component's shadow root never joins the page's form, because its form owner is looked up
  in its own tree (R1 §2.3, probe P1, where a `form` attribute on the inner input still gave no form owner). It MAY keep
  a `name` the machine needs (R1 §5 item 3) and, by this spec's rule, MUST NOT carry a `form` attribute.
- A machine input in the page tree, as in a light-DOM family (Radio Group's radios, Select's hidden `<select>`), would
  join the author's form. The component passes `form: ""` through the machine's `form` prop
  (`radio-group.connect.mjs:162`, `select.connect.mjs:354`), so every later spread keeps it, because `spreadProps`
  removes an attribute that a later spread leaves out (R3 §2.3); the input has no form owner and adds no `FormData`
  entry. The family does not pass its form `name` to the machine, so the radios group by the machine `id`, unique in the root
  (§6.F.2), and two ownerless groups with the same form `name` never merge (HTML radio group rule; R1 §2.9)
  `[INFERENCE: the C9 gate proves it]`. The `form=""` rule mirrors §10 SD17; whether the node sits in author light DOM,
  outside the four Law 5 kinds (MANIFESTO `:47`), is pending on the C9 and C11 gates (§10 SD30).

*Disabled.*

- The effective disabled state is the host's own `disabled` or the last `formDisabledCallback(true)` (R9 §6 Q4).
- The layer reflects it as `data-disabled` and `:state(disabled)` (ARCHITECTURE §14.8). It MUST NOT write the host's
  `disabled` attribute from `formDisabledCallback`, which would override an ancestor fieldset (R9 §6 Q4,
  whatwg/html#8365).
- The layer folds the state into the machine's `disabled` prop, never into `CONTEXT.SET fieldsetDisabled`, which
  leaves the hidden input enabled `[INFERENCE: from source; not probed]` (R1 §2.4, §5 item 4).
- The component disables every native control in its shadow root while disabled, the inner text input and any hidden
  machine input included. A host disabled through an ancestor `<fieldset disabled>` that delegates focus to an enabled
  inner input still takes focus and typing (R9 §2.4, probe P5, which ran only fieldset-disabled hosts).
- Zag's own `trackFieldsetDisabled` stays inert for a machine input inside a shadow root, because `closest('fieldset')`
  finds nothing there (R1 §2.4; R9 §2.8). No component template puts a `<fieldset>` above a machine input in its shadow
  root, which would wake that tracking with its 1.49.0 defects. In a light-DOM family, Radio Group's tracking runs
  `closest('form')` and `closest('fieldset')` on its light-DOM root. Select's tracks `hiddenSelect.form`, which is `null`
  under `form=""`, and `closest('fieldset')`, which is active with the R9 §2.8 defects, probed in the page tree
  (R9 §2.8); Select's wiring is read from source `[INFERENCE: R1 probed Zag's tracking only inside shadow roots]`
  (R1 §2.3, §2.4, §6 X6). Neither family's tracking can stay inert,
  so C9, and C11 if it renders the hidden `<select>`, override it `[INFERENCE: unprobed, R1 §7]`; if the override
  does not take effect, the row returns to Miguel (§6.C.2).

*Reset (R2 §4 item 3).*

- `formResetCallback` restores the default value, the inner control, the machine context through the machine's setter
  (R1 §2.4: `setChecked` or `setValue`), the submission value and the validity. It clears the dirty flag and the
  `user-invalid` state.
- The platform resets nothing inside a shadow root, so the layer owns all of it (R2 §2.3).

*Restore (R2 §4 item 4).*

- The saved state is a string, or a `FormData` of string entries for a multi-value control, stamped with the host's
  `localName` and `name`. `formStateRestoreCallback` ignores a state stamped for another element and still calls
  `setFormValue` with the default, because Firefox restores the misrouted submission value itself (R2 §2.4). A
  multi-value state carries the stamp as entries, so it is never empty, because WebKit saves two items per `FormData`
  entry and restores only a non-empty saved state; a one-entry `FormData` comes back as a `FormData` (WebKit `5b391e6`
  `FormAssociatedCustomElement.cpp:236-303`, `FormController.cpp:351-353`) `[INFERENCE: read from source; R2 §2.4
  infers that a one-item list becomes a string]`.
- The callback always calls `setFormValue` itself, because Chromium and Firefox restore the submission value and WebKit
  does not (R2 §2.4).
- It accepts a restore that arrives after the first render, and in Chromium after `load` (R2 §2.4, §4 item 4).
- A restore that arrives before the machine starts seeds the machine's start value; one that arrives after start goes
  through the value setter, as reset does. The seeding branch exists only under F2's `start: 'first-update'`, because
  under the default `'connected'` the controller starts the machine in `hostConnected()`
  (`packages/line-core/src/machine/line-machine-controller.ts:92-96`; §6.F.2), which runs before any restore
  (R2 §2.4: `connectedCallback`, `formAssociatedCallback`, then `formStateRestoreCallback`, in every engine)
  `[INFERENCE: R2 measured no restore relative to a first render]`. R2 §3.4 shows the callback arriving while the
  document loads in all three engines on upgrade, and Firefox also delivers one at creation for a definition in
  `<head>` (R2 §2.4) `[INFERENCE: R2 §3.4 used
  a plain `HTMLElement`, with no render and no machine start]`; R2's end-of-`<body>` definitions restore during
  upgrade, before a Lit element's first render (R2 §2.4, §3.4) `[INFERENCE: derived from R2's callback order and Lit's
  microtask render; R2 ran no Lit element]`. With a Lit element defined in `<head>` and a back navigation, R11 saw only the late order, the restore after
  the first render, in six builds (R11 §2.2, §5 G18), so the early order is gated through the F1 delayed-render case
  and the seeding through F3's restore-before-start case (§6.F.3; main session 2026-12-14).
- It never saves `File` state (R2 §2.4, §4 item 4).
- PasswordInput is not a `FormControl` control. Its control is the author's slotted `<input type="password">`, which
  no engine saves or restores (§6.C.2 C2 Restore), while Chromium and Firefox save and restore a form-associated
  element's submission value (R2 §2.4), with no restore state too `[INFERENCE: read from source]` (§10 SD46).

*Validity (§10 SD3).*

- `required`, `pattern`, `minlength` and the other constraint attributes on a host do nothing by themselves (R2 §2.1;
  ARCHITECTURE §7 `:419`). The layer computes the flags of the constraint set the component declares, merges
  `custom-validity` as `customError` (rule C4; the Button convention, `packages/line-components/src/button/button.ts:340`),
  and calls `setValidity` once per change.
- `pattern` compiles as `^(?:…)$` with the `v` flag, as HTML compiles it (R2 §2.1, probe 3.7 for the `v` flag; R2 §4
  item 1 for the wrapping).
- The anchor is the component's focus target once it has rendered, so a blocked submission focuses the control, as a
  native one does. Every `FormControl` row names its anchor in its §6.C.2 block, for each state it has: its role
  element where that element takes focus, the first segment in locale order for C4 (§6.C.1), the preview or the input
  by edit state for C15, and the part its component spec names for a light-DOM family (C9, C11, C12); §6.C.3 gates
  it (main session 2026-12-15). Before that the layer passes none, because an
  anchor that is not a shadow-including inclusive descendant throws `NotFoundError`, as R2 found for a light-DOM, a
  foreign shadow-root and a detached anchor in all four runs. The layer sets validity again when a render replaces
  the anchor, and when the component's anchor changes, as C15's does when its edit state toggles (R2 §2.1, anchor
  table) `[INFERENCE: R2 probed a removed anchor, not a Lit re-render; the §6.C.3 flip row's anchor check covers it]`.
- No flag is raised with an empty message, which throws `TypeError` (HTML, `setValidity()`; R2 §2.1 probed an
  omitted message).
- Each message is the UA's localised text. For a flag a native input computes for a value set from script
  (`valueMissing`, `patternMismatch`, `typeMismatch` `[INFERENCE: R2 has no type row; the SD3 gate covers it]`,
  `rangeUnderflow`, `rangeOverflow`, `stepMismatch`), the layer
  reads the message from a native `<input>` in the component's shadow root that carries the same constraint and value.
  `tooShort` and `tooLong` hold only after a user edit, and an input whose value a script set never raises them
  (R2 §2.1; probe 3.1 for `tooShort`, `[INFERENCE: not probed separately]` for `tooLong`; whatwg/html#10360), so their
  message comes from the rendered inner input the user edited, otherwise from the consumer attribute the component spec
  names. A flag no native input can phrase takes that consumer attribute, and `custom-validity` overrides all (§10 SD3).
  R2 §2.1 read messages only from rendered inner inputs, so a native input that is not rendered is a gate (Acceptance)
  `[INFERENCE: the scratch-input technique, whatwg/html#10360, is unprobed]`.
- The layer reflects `data-invalid` and `:state(invalid)` from `validity.valid` on every change, as rule C4 requires
  (ARCHITECTURE §17.2 rule C4 `:1637`, §14.8 `:1282`; `button.ts:344` as the reflection precedent only, which
  reflects from the `custom-validity` message).
- The layer reflects no `valid` state: no `data-valid` and no `:state(valid)`; `:valid` still matches natively
  (ARCHITECTURE §14.8 `:1271`, `:1282`, aligned in this branch; §11.2 item 31).
- A `readonly` host is barred from constraint validation by the platform (R2 §2.1).

*The `user-invalid` state (§10 SD4).*

- The layer reflects `data-user-invalid` and `:state(user-invalid)` while the control is invalid and has been
  interacted with. Consumers never need `:user-invalid`, which Chromium and WebKit never match on a form-associated
  host and Firefox matches on an invalid host from load (R2 §2.2).

*Implicit submission (§10 SD5).* The layer runs the HTML implicit-submission algorithm for the components §10 SD5
lists. That emulation is native semantics under MANIFESTO Law 7 (`:51`; D3). A control with no form owner, such as one
the surface detaches, has no form to submit (R6 §2.4) `[INFERENCE: R6 §2.4; the G8 Enter test proves it]`.

*Field hooks.*

- The host exposes `required`, `readOnly`, `disabled` and `value` as properties with the native names, so Field reads
  native and line controls the same way. Field reads `:disabled` on both (R3 §2.6, §7 Q8).
- The host overrides `ariaLabelledByElements` and `ariaDescribedByElements`, stores both lists, and forwards them to its
  role element, again after every render that creates or replaces it (Labels below); an empty array counts as no
  forwarding, as `null` does (§6.C.2 C6; R11 §5 G13; D12; ARCHITECTURE §9
  `:513`, §17.2 rule C5 `:1638`). The component's rendering, Lit or Zag `spreadProps`, never writes
  `aria-labelledby` or `aria-describedby` on that element, and never leaves those keys in the spread props as
  `undefined`. Writing or removing the attribute clears the reflected elements, and `spreadProps` removes an `undefined`
  key on every spread after the first (R3 §2.3).
- Labels (§10 SD43, with the main session's consequences of 2026-12-03 applying R3 §3.5): the label writer, a
  `line-core` unit F1 exports from the root entry (§4.1), is the single writer of the role element's
  `ariaLabelledByElements`. The `FormControl` layer uses it, and so does C1's `shared/slotted-control.ts` (§6.C.2 C1).
  The list it writes is Field's forwarded references when present; otherwise the component's own name elements,
  registered through a hook, followed by the labels the writer resolves itself for each label target (the host, and
  for C1, C2 and C5 also the slotted control): each `<label>` in the target's root node whose `for` attribute equals
  the target's `id`, in tree order, and an ancestor `<label>` with no `for` attribute whose first labelable descendant
  is the target (HTML, a label's labeled control). It reads no `labels` NodeList (`internals.labels`,
  `control.labels`), because WebKit 27.2 keeps a `<label for>` in that list after the labelled element's `id` changes,
  while its accessibility tree drops the label for a native input (R11 §2.8, §5 G16; §10 SD43 consequence, Miguel 2026-12-09). It reads
  `for` and `id` as attributes, so §10 SD27 holds. An author name is
  an `aria-label` attribute or an `aria-labelledby` attribute with a non-empty value. An empty `aria-labelledby=""` or
  `aria-describedby=""` is the marker any non-null reflection write leaves (R3 §3.5 for `aria-labelledby`; the HTML
  reflection setter for both), so the writer
  never reads it as an author name. While the role element carries an author name, the writer writes neither the
  component's own name elements nor the labels; Field's forwarded references still win, as a native `aria-labelledby`
  wins over `aria-label` (accname 1.2 §4.3.2, steps 2B and 2C). On a shadow-root role element, the component's
  rendering of the host's `aria-label` (rule C5) is such a name, so that `aria-label` ranks before the labels, as
  natively. The writer never clears or overwrites, with the component's own name elements or the labels, an attribute
  it did not set.
  Field's forwarded references replace an author `aria-labelledby`, as Field's write does on a native control
  (ARCHITECTURE §9 `:513`); the writer keeps the author's attribute value, and when Field stops forwarding it writes
  that value back (§10 SD6 consequence of 2026-12-03). It re-reads on connect, on `slotchange`, after every render
  that creates or replaces the role element (the first render, and the fallback flip of §6.F.3), when the host also
  re-applies its stored described-by list and its forwarded `aria-description`, as the layer sets validity again when a
  render replaces the anchor (§10 SD43 consequence, main session 2026-12-09; R11 §2.4); when the host's `aria-label`
  or `aria-description` changes, after the render that applies it: for a shadow-root role element, in `updated()`
  whenever either property changed, because the component's rendering puts that `aria-label` on the role element
  only in that render, and an attribute observer's callback runs before it, so the writer would still see no author
  name and keep its list (R11 §2.2: the re-read after every render passed in Chromium, Firefox and WebKit on macOS;
  R11 §5 G1, §7.2 step 1 and §7.3 `f1-mo-reread`, six builds; §10 SD43 consequence, main session 2026-12-09); for a slotted
  control (C1, C2, C5), where the writer forwards the host's value itself, through an attribute `MutationObserver`
  on the host; and from a `MutationObserver` on the host's root node
  for `for`, `id` and child-list changes; the `id` trigger ran with the writer's own resolution in six builds (R11
  §7.2 `ad-f1-aria` (4–5)) `[INFERENCE: the `for` and child-list triggers ran only with a writer that read the
  `labels` NodeList (R11 §2.2); the F1 acceptance covers them]`. A reference from a shadow-root role element to a
  light-DOM label points into an ancestor
  tree, which element reflection allows (R3 §2.2, F2, and F12 for the hand-off; R4 §2.5 P5 for `ariaActiveDescendantElement`). A light-DOM
  family states its path in its component spec.

*Events.*

- The host fires `line-change` on commit and `line-input` on each live edit, each with a typed `detail.value`
  (ARCHITECTURE §17.2 rules C3 and C9). Both bubble and are not composed, as Button's and Chip's `line-change` are
  (`button.ts:87`; `packages/line-components/src/chip/chip.ts:71`). Field listens on itself, an ancestor in the same
  tree, so bubbling reaches it.
- Both fire only for a user-driven change, never for a property or attribute write, as Chip's does (`chip.ts:71`).
- `line-validity-change` (§10 SD7) is the one event that fires for any source.
- The component dispatches no unprefixed `input` or `change`. Trusted `input` and `beforeinput` from an inner native
  control cross the shadow boundary and pass, and each component spec documents them (D10; ARCHITECTURE §17.2 rule C3
  `:1636`; R1 §2.5; R3 §2.5 for `beforeinput`).

*Independence from the machine.* The value, the default, the dirty flag, the validity and the interaction state live
on the host. A machine is a driver of the value, never its store. In fallback the component's template wires its own
native controls to the layer, so reset, restore, disabled and validity keep working (D5; R1 §2.10, §5 item 10), and
names and descriptions too, because the label writer and the description forwarding re-apply after the flip renders
the new role element (Field hooks).

**Acceptance**

Each item runs in the Browser tier in Chromium, Firefox and WebKit, on the F1 test element unless an item names another fixture or engine, never only on happy-dom,
which fakes `attachInternals` (plan §5.3; Phase 1 spec §7.8). A WebKit claim holds once the CI run on `ubuntu-latest`
passes (`.github/workflows/checks.yml:9`, `:48-49`; R2 §6 Q11).

- The value reaches `FormData` and the request a `<form>` sends, under its `name`; the default reaches it with no
  interaction; a multi-value element submits repeated entries, and `null` without a `name`.
- `form.reset()` returns to the default, and a reset button does so after a microtask (R2 §2.3).
- Constraint validation for `required`, `pattern` (with a `v`-flag class), `minlength`, `min`, `max` and `step`, and
  for `custom-validity`: `checkValidity()`, `reportValidity()`, `:invalid` and `:valid`, a blocked submission, and focus
  on the anchor.
- `maxlength` (probe first, in F1's first commit): a value set from script longer than `maxlength` raises no `tooLong`;
  after the user then deletes one character and the value stays too long, the flag holds and its message is non-empty,
  in three engines (R2 §2.1 `[INFERENCE: tooLong not probed separately]`). If an engine never raises `tooLong`, the
  layer raises no flag there, because an empty message throws `TypeError`, and the row records the gap and returns to
  Miguel.
- `data-invalid` and `:state(invalid)` follow `validity.valid` on every change, `custom-validity` included.
- Labels (§10 SD43), on the F1 test element outside a Field, in three engines, read through Playwright's role and name
  and the role element's `ariaLabelledByElements` getter: `<label for>` with the host's `id` names the inner input and
  axe does not flag it; the element's own name element stays first in the list; changing the label's `for`, or the
  host's `id` away from it and back, updates the name, in WebKit too (R11 §2.8, §5 G16); a host `aria-label` present
  at the first render, and one set with `host.setAttribute('aria-label', …)` after it, read after
  `await host.updateComplete`, rank before the labels, and its removal, read the same way, gives the labels back (R11
  §2.2, §5 G1); in each engine the step logs the host's `updated()` call and the writer's re-read, and the re-read
  comes after it (R11 §7.2 `ad-f1-aria`, six builds); a second `<label for>` added after the first render is named, so
  the writer's own `""` marker does not stop later writes; a re-read that finds no labels removes only the writer's list. A slotted-control case runs the
  writer on a native `<input>` adopted by a test host, with both as label targets: a `<label for>` on the input and
  one on the host both name it.
- The SD3 message gate: a native `<input>` that is not rendered, carrying `required`, `pattern`, `min`, `max`, `step` or
  a `type` and a value set from script that violates it, yields the UA's non-empty `validationMessage` in three engines.
  `minlength` and `maxlength` stay out of the gate, because a script-set value never raises them (R2 §2.1; probe 3.1
  for `minlength`, `[INFERENCE]` for `tooLong`).
  Probe first: the row's first commit runs this gate; if it fails, the row returns to Miguel before code.
- The `form` attribute associates the element with a form it is not inside.
- A native `<fieldset disabled>` ancestor disables the element: `:disabled` matches, `data-disabled` and
  `:state(disabled)` are set, `focus()` is refused, the value leaves `FormData` and the request, and the element is
  barred from validation (R9 §6 Q9, §2.1, §2.7). Removing the fieldset's `disabled` makes the element `:enabled` and
  returns its value to `FormData`, with no `disabled` attribute and no `data-disabled` on the host, which fails a layer
  that writes the host's `disabled` from `formDisabledCallback`; a host with its own `disabled` inside a fieldset that
  is toggled stays disabled throughout (R9 §2.5, §6 Q4; whatwg/html#8365; main session 2026-12-15). Because the
  test element delegates focus (§4.5), the check also shows that its inner input takes no focus and no typing (R9
  §2.4, P5). Playwright's `toBeDisabled()` does not see a form-associated element's state, so the tests assert those
  facts instead (R9 §3.6). C7 adds the case of a native fieldset inside `<line-fieldset>`.
- Restore on a back navigation in three engines. The test also runs the Firefox misroute variant, two elements of two
  classes whose definitions run against tree order, so the fixture defines a second class beside the F1 test element,
  because one class cannot reproduce it: the element that received another element's state shows and submits its own
  default, and an element that received its own state restores it (R2 §2.4, §3.4, §6 Q5). Restore on reload is not
  asserted, because only Firefox restores there. C12 adds the WebKit case of a multi-value control with zero and with
  one selected value (§6.C.2 C12). A restore that arrives before the first render is applied, in three engines (the
  timing from R2 §3.4). On the back-navigated page only, keyed on
  `performance.getEntriesByType('navigation')[0].type === 'back_forward'`, the case holds the fixture's first render behind a promise (an override of Lit's
  `scheduleUpdate()`) that the test resolves only after `formStateRestoreCallback` has run, logs the callback and the
  first render in order, and asserts the restored value once the render has run. The F1 test element has no machine,
  so the seeding of a machine's start value is F3's case (§6.F.3; main session 2026-12-14). A back navigation with the
  definition in `<head>` delivered the restore after the first render in six builds (R11 §2.2) `[INFERENCE: R11 §5
  G18 did not reproduce the order with a `<head>` definition; the delayed-render method is unprobed]`.
- The `user-invalid` state follows §10 SD4: absent at load, present after a user edit and `focusout` while invalid,
  present after a blocked submission, cleared by a reset.
- Implicit submission follows §10 SD5: Enter in the inner input clicks an enabled default button and submits its
  `name=value`; a disabled default button submits nothing; with no submit button the blocking-field count decides:
  one F1 test element alone in the form submits, and one F1 test element beside a native text input, or two F1 test
  elements, submit nothing (§10 SD5).
- Enter while an IME composition is active submits nothing, in Chromium through a CDP composition
  (`Input.imeSetComposition`, R5 §2.5) `[INFERENCE: that the Enter keydown during it carries `isComposing: true` is
  unprobed]`. The test first shows that the Enter keydown carries `isComposing: true`; if it does not, that is
  a recorded method gap, not an SD5 failure. Firefox and WebKit stay recorded gaps: no method in the notes holds a
  composition open there. In Firefox Playwright's `insertText` arrives as one `insertCompositionText` `[INFERENCE: it
  opens and commits the composition in one call, so a later Enter is an ordinary Enter]`, and in WebKit as a cancelable
  `insertText` (R5 §2.5, §3.3) `[INFERENCE: R5 recorded the input type on contenteditable segments only]`; R2 §2.5
  probed no IME. A Chromium failure with `isComposing: true` returns SD5 to Miguel.
- The emulation also ignores an Enter `keydown` with `keyCode === 229`, which Safari can deliver for the IME-confirming
  Enter with `isComposing` false (WebKit bug 165004; §10 SD5 consequence) `[INFERENCE: not probed in Safari 26/27]`.
  The test first shows that the same dispatch with `keyCode` 13 submits, and that the listener sees `key` `Enter` and
  `keyCode` 229 on the 229 dispatch; otherwise it records a method gap. It then asserts that a `keydown` with `key`
  `Enter` and `keyCode` 229 submits nothing, in each engine whose automation can dispatch one `[INFERENCE: the method is
  unprobed]`.
- `line-validity-change` fires when `custom-validity` changes with no user event.
- The reflection hand-off names the inner input in three engines, through Playwright's role and name computation and
  in the Chromium CDP tree, and its description in Chromium only, through CDP (§7.3).
- An empty array counts as no forwarding (§6.F.1 Field hooks): on the F1 test element named by a `<label for>`,
  `host.ariaLabelledByElements = []` after a forwarded list gives the label's name back (Playwright role and name,
  three engines), and `host.ariaDescribedByElements = []` after a forwarded list leaves the role element's
  `ariaDescribedByElements` getter, read through the open shadow root, with no element, in Firefox on a second page
  until P4 (§7.6) (R11 §5 G13; main session 2026-12-15) `[INFERENCE: unprobed; added after R11, which ran null writes
  only (R11 §3.2, §5 G13)]`.
- The label writer on a slotted native `<input>`, the C1 case, in three engines (§10 SD48). The host sits outside any
  Field, with no `<label>`, so `aria-label` decides the input's name; each value is read as the attribute and through
  Playwright's role and name: (1) the input carries no `aria-label` and no `aria-description`; the host adopts it with
  `aria-label="H1"` and `aria-description="D1"` on the host, and the input carries `H1`; (2)
  `host.setAttribute('aria-label', 'H2')` reaches the input, so the writer did not take its own writes for an
  author's; (3) `input.setAttribute('aria-label', 'A1')`, then `host.setAttribute('aria-label', 'H3')`: the input keeps
  `A1`; (4) `input.removeAttribute('aria-label')`, then `host.setAttribute('aria-label', 'H4')`: the input carries
  `H4`; (5) release by moving the input out of the host's default slot: the input carries no `aria-label`, the value
  re-captured at the resume of (4), and no `aria-description`, absence included. The `aria-description` steps run the
  same sequence, read as the attribute and in the Chromium CDP tree.

#### 6.F.2 F2 — The controller start option (D8)

- **Owner:** webcomponents-supervisor. **Deps:** spec APPROVED. Blocks F3 and every machine C row.
- **Changes**
  - `packages/line-core/src/machine/line-machine-controller.ts`: `LineMachineControllerOptions` gains a `start` option,
    `'connected'` (the default) or `'first-update'`. Under `'first-update'` the controller calls `requestUpdate()` in
    `hostConnected` and constructs and starts the machine in the next `hostUpdated`, because Lit requests no update on
    a reconnect `[INFERENCE: read from the Lit source, not run]`; R1's probe-only controller covered a first connection
    (R1 §2.2), and the acceptance covers a reconnect.
  - The module comment (`:24-25`) and the `props` JSDoc say when scope is read for each option.
  - Controller tests under `packages/line-core/__tests__/`.
  - A `line-core` changeset, under the F1 rule: the first of F1 and F2 to merge carries the `minor` (§6.F.1; §7.1).

**Contract**

- Every Phase 2 machine component sets `start: 'first-update'`. Phase 1 components keep the default, which Z1 revisits
  at the phase exit (D8; ARCHITECTURE §6 `:389`; Phase 1 spec §10 SD29, AM-123).
- A component that opts in MUST render every part with its final `id` and `role` in its first render. R1 saw the later
  start fix the slider thumb and the checkbox press tracking only under that condition (R1 §2.2).
- Every Phase 2 props function MUST include `id` and `getRootNode` returning the machine's scope root: `this.renderRoot`,
  or `this.getRootNode()` for a light-DOM family (§6.C.1; R1 §2.9). Without `getRootNode` the checkbox loses its label
  link and the slider ignores pointer input, silently (R1 §2.2, probes P5 and P12); `id` is required because every part
  lookup goes through `getRootNode().getElementById(id)` (R1 §2.2, source reading) `[INFERENCE]`.
- A component whose machine scope is its own shadow root uses a constant `id`. A light-DOM family, whose scope is the
  host's root node, uses an `id` unique in that root, because its parts are found by id there (R1 §2.9, §5 item 1).
- A component never changes `id` or `getRootNode` after start, because Zag reads `scope` once (Phase 1 spec §6.C.7).

**Acceptance**

- A fixture machine whose start effect queries the shadow root finds its parts under `'first-update'` and finds none
  under `'connected'`, in three engines.
- A disconnected and reconnected host restarts its machine and binds its start effects again.
- Every Phase 1 test passes unchanged.

#### 6.F.3 F3 — The run-time catch (D5), behind a probe gate

- **Owner:** webcomponents-supervisor. **Deps:** F1, F2. Blocks every machine C row (plan §8, run-time catch row).
- **Probe first.** The controller catches errors only while it constructs, subscribes and starts the machine
  (`line-machine-controller.ts:30-34`, the doc comment; the `try` at `:93-97`). Zag runs actions in a microtask of
  `send`, outside that `try`, so a run-time
  action error is an uncaught page error, the controller stays out of fallback, and the form value and the visible
  state disagree (R1 §2.10, probe P6). ARCHITECTURE §6 marks the run-time catch unprobed (`:391`). The row's first
  commit records a probe in Chromium, Firefox, macOS WebKit and Linux WebKit that answers where the catch can sit.
  Candidate sites, all `[INFERENCE: not probed]`:
  - wrap each implementation function of the machine config (actions, guards, effects, computed) before the controller
    constructs `VanillaMachine`, so the wrapper runs inside the microtask;
  - wrap `send`, `updateProps` and the subscription callback, which catches only their synchronous part.
- **Gate.** The probe passes when each of three run-time cases raises no uncaught error, flips the controller to
  fallback, and leaves the form value equal to what the fallback shows: R1's P6 scenario, a `setChecked` action that
  throws at run time; a state-entry effect that throws at run time; and a props update that throws after start
  (`updateProps`, or a props function run from the host's update) (ARCHITECTURE §6 `:391`; R1 §7 Q4; main session
  2026-12-09). If no site catches one of the three without patching Zag, the row stops and returns to Miguel, because
  PRD §1.7 (`docs/PRD.md:175`) and ARCHITECTURE §6 (`:391`) promise the catch.

**Contract (after the gate passes)**

- On a caught start or run-time error the controller logs one `console.error`, stops the machine, flips `fallback`
  and requests an update. No error reaches the consumer (MANIFESTO Law 9 `:55`).
- The layer keeps the form value. The fallback template wires its native controls to the layer (§6.C.1).
- The `[INFERENCE]` mark at ARCHITECTURE `:391` and the "not yet probed" sentence at PRD `:175` leave in the document
  change that follows the gate, only after all three run-time cases pass (§11.2 item 6).

**Acceptance**

- R1's P5 start-failure case, its P6 run-time action case, the throwing state-entry effect and the throwing props
  update, on the F1 test element with a machine, in three engines and in CI.
- After a fallback flip, forced as in R1 probe P6, on the F1 test element with a machine: inside a probe Field that performs
  C6's documented writes (as R3 §3.2), because `<line-field>` merges after F3 (C6 repeats the case with
  `<line-field>`), the test first asserts that the role element after the flip is a different node; the new role
  element carries Field's name (Playwright role and name, three engines) and description
  (the Chromium CDP tree; in Firefox and WebKit a getter read-back of `ariaDescribedByElements` through the open shadow
  root, in Firefox on a second page until P4, §7.6); outside a Field, it carries the name of its `<label for>`
  (Playwright, three engines).
- Restore before start (main session 2026-12-14), in three engines: the F1 test element with a machine, under F2's
  `start: 'first-update'`, holds its first render behind a promise (an override of Lit's `scheduleUpdate()`) on the
  back-navigated page only, keyed on `performance.getEntriesByType('navigation')[0].type === 'back_forward'`; a back
  navigation delivers `formStateRestoreCallback` before that render, which the test logs in order; after the test
  resolves the promise, the machine's start value equals the restored value and a spy on the machine setter hook that
  reset calls (`setValue` or `setChecked`) records no call (§6.F.1 Restore) `[INFERENCE: unprobed]`.

### 6.C Stream C — The 15 components

#### 6.C.0 Rows

Row numbers follow the PRD §7.4 table (`docs/PRD.md:957-973`); the execution order is §6.0.

| Task | Component | Spec | Deps (beyond step gates) | `agentExposed` expected | htmx row expected |
|---|---|---|---|---|---|
| C1 | Input | `0023-input.md` | Phase 1 P17 before the spec; C6 for the Field case (whichever of C1 and C6 merges second) | `true` | harness, path (a) through the slotted control |
| C2 | PasswordInput | `0024-password-input.md` | C1 for `src/shared/slotted-control.ts` (§10 SD46); C6 for the Field case (whichever of C2 and C6 merges second) | `true` | harness, path (a) through the slotted control |
| C3 | SearchInput | `0025-search-input.md` | C6 for the Field label-click case (§6.C.2 C6; whichever of C3 and C6 merges second) (step 3; §10 SD47) | `true` | harness, path (a) |
| C4 | DateInput | `0026-date-input.md` | F1–F3, G7; C7 for the `<line-fieldset>` assertion; Miguel's iOS VoiceOver decision before it merges (plan §10.1) | `true` | harness, path (a) |
| C5 | Textarea | `0027-textarea.md` | C1, F1–F3, G2, G3, G4, G7; C7 for the `<line-fieldset>` assertion | `true` | harness, path (a) through the slotted control |
| C6 | Field | `0028-field.md` | — (step 3) | `true` | `n/a` expected: neither value-bearing nor compound |
| C7 | Fieldset | `0029-fieldset.md` | F1, G3, G4, G7 | `true` | `n/a` expected: neither value-bearing nor compound |
| C8 | Checkbox | `0030-checkbox.md` | C6 for the Field case (whichever of C6 and C8 merges second) | `true` | harness, path (a) |
| C9 | Radio Group | `0031-radio-group.md` | F1–F3, G7; the item-shape gate before the spec; C7 for the `<line-fieldset>` assertion; C9–C11 for the SD34 Select-open case (whichever merges last) | `true` | harness, path (a) |
| C10 | Switch | `0032-switch.md` | F1–F3, G7; C7 for the `<line-fieldset>` assertion; C9–C11 for the SD34 Select-open case (whichever merges last) | `true` | harness, path (a) |
| C11 | Select | `0033-select.md` | F1–F3, G7; Phase 1 P17 before the spec; C7 for the `<line-fieldset>` assertion; C6 (step 3) for the Field reset case, which lands in C11; C9–C11 for the SD34 Select-open case (whichever merges last) | `true` | harness, path (a) |
| C12 | Toggle Group | `0034-toggle-group.md` | F1–F3, G7; C7 for the `<line-fieldset>` assertion | `true` | harness, path (a) |
| C13 | Slider | `0035-slider.md` | F1–F3, G7; C7 for the `<line-fieldset>` assertion | `true` | harness, path (a) |
| C14 | Number Input | `0036-number-input.md` | F1–F3, G7; C7 for the `<line-fieldset>` assertion | `true` | harness, path (a) |
| C15 | Editable | `0037-editable.md` | F1–F3, G7; C7 for the `<line-fieldset>` assertion; C11, if the touch gate fails | `true` | harness, path (a) |

- `agentExposed` defaults to `true` (ARCHITECTURE §17.3 `:1655`). Each component spec confirms the column or sets
  `false` with a reason (Phase 1 spec §10 SD38).
- C1, C2, C5 and C7 render on the `line` catalog through the native-control map, which gives each node its native
  control (§6.G.3; §10 SD28, SD46).
- Every family part tag (`line-select-trigger`, `line-select-content`, `line-select-item`, `line-select-group`,
  `line-radio-group-item`, `line-toggle-group-item`, and any part a component spec adds) ships its own descriptor in its
  family's row, exposed or `agentExposed: false` with a reason, because the coverage test fails on any manifest tag
  without one (ARCHITECTURE §17.3 `:1659-1660`; `packages/line-genui/__tests__/cem-check.ts:140-148`). The component
  spec decides which.
- The htmx column is a drafting expectation that each component spec confirms or overturns (Phase 1 spec §10 SD34).
  Every value-bearing or compound row runs the four PRD Appendix A behaviours, path (a) included for each form
  participant (plan §7.1).

#### 6.C.1 Rules for every Phase 2 form control

These rules cover every Phase 2 control and every later control that joins the set (plan §5.3 lesson 1).

*Machine scope and start.*

- Every machine component follows §6.F.2: `start: 'first-update'`, `id` and `getRootNode` in its props, final ids and
  roles in the first render.
- Each machine row measures its host update rate on the Phase 1 signal with `measureHostUpdates` and records it in its
  PR; a row past the Phase 1 budget stops and returns to the orchestrator (Phase 1 spec §6.C.1, §10 SD18).

*Hidden machine inputs.* A machine input that is not the component's focus and accessible node and sits in the
component's shadow root (Slider's hidden text input, DateInput's hidden input) carries no `name` and no `form`
attribute, because it has no form owner (R1 §2.3; ARCHITECTURE §15.1 `:1393`). A machine input in the page tree, as in
a light-DOM family, carries `form=""` (§6.F.1 Form value). Whether the component renders it at all is the component
spec's choice, after a probe in three engines that the machine works without it.

*Autofill.* A component whose shadow input takes `reset.input.css` (ARCHITECTURE §14.7 `:1189`, `:1191`, `:1206`, §16.2 `:1542`) claims
`data-autofill` in an engine only after a gate there, by C1's method: CDP `Autofill.trigger` on the full Chromium
binary through the `channel: 'chromium'` Playwright project (§6.C.2 C1), whose `Autofill` domain on CI's Linux runner is
unprobed (§6.C.2 C1). Firefox and WebKit have no automation hook, so no component claims detection there (R2 §2.6).

*Role element and labelling.*

- A control's role sits on a native element wherever one can carry it: Zag's hidden input for Checkbox, Switch and
  Radio (D9; ARCHITECTURE §15.1 `:1392`), the inner text input for the text controls, and the author's control for
  Input, Textarea and PasswordInput (§10 SD46). No control takes its role from `ElementInternals` when a native element
  can carry it (Phase 1 spec §10 SD31; ARCHITECTURE §15.1 `:1392`; R3 §2.2 F3, F5c; §7 Q10).
- A family part that is itself the focus target, such as `line-select-trigger`, carries its role as an attribute on its
  own host, the shape whose behaviour R4 probe P7 proved in four engine builds. Its component spec states it and proves it with the §7.3
  assertions.
- A control whose name comes from its content slots its label text. Unslotted text is not rendered, no engine includes
  it in the name, and Playwright 1.65 drops it (R3 §2.4, F14; §7 Q12).
- A control with a Zag label part does not let Zag write `aria-labelledby` on the role element (D12). The component
  registers its own label part with F1's label writer through the `FormControl` layer, which writes the role element's
  list as its single writer, with Field's forwarded references and the host's labels (§6.F.1 Field hooks; §10 SD43).
  The component spec states how they combine and proves the name in three engines (R3 §7 Q2), read at mount and again
  after keyboard focus and then a value change re-spread the role element's props, because `spreadProps` removes a key
  a later spread leaves `undefined`, which clears the reflected list (R3 §2.3; `@zag-js/vanilla` 1.49.0
  `spread-props.mjs:95-99`).
- Where the role element sits in author light DOM (the Radio Group host, `line-select-trigger`), a reference into a
  shadow tree is dropped (R3 §2.1). Its own label is then a light-DOM part in the same tree, or the name comes only
  from Field's forwarded references or a consumer `aria-label`. The C9 and C11 specs prove the name before approval
  `[INFERENCE: no note probed an inward reference]`.
- Every form-associated control whose role element sits in its shadow root attaches that root with
  `delegatesFocus: true`, so a `<label for>` click and `control.focus()` reach the control's focus target: the role
  element, or for C4 the first segment in locale order, because DateInput's role element is a `role="group"` with no
  `tabIndex` (R5 §2.2; `@zag-js/date-input` 1.49.0 `date-input.connect.mjs:109-124`) `[INFERENCE: R5 ran no
  delegatesFocus host; the C6 label-click gate covers it]`. No `tabindex` goes on that group,
  which would add a tab stop a native date input does not have (R5 §2.2, §3.4). A light-DOM
  family's component spec states and proves its own label and focus path.
- Reference target is not adopted in Phase 2. It is Chromium-only and outside the PRD browser target, and it would not
  forward the host's own attributes anyway (R3 §2.2, F4b; `docs/PRD.md:167`). The trigger to revisit is Firefox bug
  1952585 and a WebKit implementation (R3 §7 Q9).

*ARIA references and the Firefox crash (§10 SD27).* Playwright 1.65.1's Firefox crashes when a page whose elements carry
ARIA element references, reflected or as IDREF attributes such as a plain `aria-labelledby`, runs axe and a role
locator, in either order, and when page code reads `ariaLabelledByElements` beside a role locator (R3 §2.8, F12; the
IDREF case from the upstream reports R3 §2.8 cites).
Until P4:

- Every row whose test page carries ARIA element references, reflected or IDREF, splits its Firefox pages: axe runs on a
  page with no role locator, and role locators run on a separate page. A role locator here is any Playwright ARIA
  computation: `getByRole`, `getByLabel`, `ariaSnapshot`, `toHaveAccessibleName`, `toHaveRole` (R3 §2.8; #44135, axe
  then `getByLabel`). The rows are C1, C2 and C5, whose label pages carry the reflected list of §10 SD6 (C2 under
  §10 SD46), every row's §10 SD43 label page, and C4, C8, C9, C10, C13, C14 and C15,
  which name their role element through reflection from a Zag label part, C11, whose parts carry `aria-controls`,
  `aria-labelledby` and `aria-activedescendant` (R4 §2.5), S1, whose showcase pages compose those components
  (§6.S.1), and the Field-related rows of §7.6 for the Firefox tests they still run. D32's axe skip stays scoped to
  the Field-related rows.
- No Phase 2 component reads an ARIA element-reflection property at run time `[INFERENCE: a component read triggers the
  crash as a page-code read does]`. A forwarding override's getter returns the list the host stored, never the role
  element's property, and Field keeps its own described-by list, which it edits and writes whole (§6.C.2 C6).
- Each row this rule names carries its gate: its Firefox tests pass with the page split, and a unit-tier test with a
  getter spy on the role element shows that the component reads no reflection property `[INFERENCE: the spy method is
  unprobed]`.

*Composition.* A line form control is never rendered inside another component's shadow root. A form-associated element
in another element's shadow root joins no outer form and is never restored (R2 §2.4, §6 Q8). Field and Fieldset slot
their controls, and the surface renders light DOM (ARCHITECTURE §17.4 `:1699`).

*Light-DOM families (Select, Radio Group, Toggle Group).*

- The family host runs the machine with its scope on the host's own root node, so Zag finds the parts the author wrote
  (R1 §2.9, probe P11; R4 §2.5, probe P7).
- Which element applies which machine props follows §10 SD12. Every write on a `line-*` child is a documented hook in
  the component spec (MANIFESTO Law 5 `:47`; ARCHITECTURE §6 `:395`).
- Root and part props (§10 SD37): the family drops the `style` and `dir` keys of every Zag prop object it spreads on
  an element in author light DOM, the host and its `line-*` parts, and moves any declaration it needs into its own CSS,
  because an inline style beats consumer CSS (MANIFESTO Law 5 `:47`). Zag 1.49.0's root props carry `style: {
  position: "relative" }` for Radio Group and `style: { outline: "none" }` for Toggle Group
  (`radio-group.connect.mjs:59-74`, `toggle-group.connect.mjs:29-39`, applied by `@zag-js/vanilla`
  `spread-props.mjs:37-43`) `[INFERENCE: read from source; unprobed]`. A spread `dir` becomes the element's own
  attribute, which fixes `:dir()` on the host and parts at its first value, so a later `<html dir>` change never reaches
  the family and an author `dir="auto"` is overwritten (for example `radio-group.connect.mjs:73`, `:94`;
  `toggle-group.connect.mjs:33`, `:76`; `select.connect.mjs:110`, `:157`, `:253`, `:310`, `:322`, `:383`;
  `packages/line-core/src/mixins/direction.ts`) `[INFERENCE: read from source; unprobed]`.
- Author ids: the family passes the host's author `id` as the machine's `ids.root`, and a part's author `id` as
  `ids.item`, `ids.itemGroup`, `ids.trigger` or `ids.content` where the machine offers one, so Zag reads it before its
  generated `<machine>:<id>` (`radio-group.dom.mjs:3`, `:5`; `toggle-group.dom.mjs:4`, `:5`; `select.dom.mjs:2-4`,
  `:8`, `:11`; read in this review). An element with no author `id` takes Zag's generated id, which the component spec
  documents as a hook (§10 SD12).
- Item content enters through slots, so a swatch or an icon can sit in an item (MANIFESTO Law 4; R10 §2.2).

*Internal parts.* An internal part that coordinates with the machine, such as a toggle, a clear button or a stepper, is
a part and not a slot (PRD §7.4 `:975`; ARCHITECTURE §13.3 `:645-646`). Its accessible name follows §10 SD10. DateInput's
segment labels come from `Intl.DisplayNames` through the machine, and its placeholders from the machine's locale table;
the consumer overrides each per segment, and the text that replaces "Empty", through string attributes (§10 SD40,
consequence of 2026-12-02). That makes them dependency locale data the consumer can override (R5 §2.5; MANIFESTO Out
of Scope `:66`; D7).

*Size.* §10 SD11 aligns the single-line controls with Button by default.

*Fallback.* Every form control has a static fallback template for a machine that fails to start or run (MANIFESTO
Law 9; D5). The template renders native controls inside the shadow root that write through the layer, because they
have no form owner of their own (R1 §2.10). Each component spec names its template and what it submits (plan §5.5).
Where the template renders a `<select>` or a range input, the component imports `reset.select.css` or
`reset.range.css`, the `fallback` sheets of ARCHITECTURE §14.7 (`:1193`, `:1195`, `:1211`; D20). Input, Textarea and
PasswordInput need none, because their author's control keeps working (R7 §2.3; §10 SD46); PasswordInput returns its
control's `type` to `password` when its controller flips `fallback` (§6.F.3; §6.C.2 C2).
Names and descriptions keep working in every template: the label writer and the description forwarding re-apply after
the flip renders the new role element (§6.F.1 Field hooks; §6.F.3 acceptance).

*RTL, touch and pointer.* Every machine takes `dir: this.direction` from `DirectionMixin` (R1 §2.11). R1 probed one
RTL arrow key each, ArrowRight for Slider and ArrowLeft for Toggle Group, and RTL pointer input for Slider (probes P11, P12), Toggle Group's on items in
the group's own shadow root, not the family shape `[INFERENCE: R1 does not name the shape]`, and touch for Slider and
Number Input (probes P13, P15), in four engine builds; R5 probed DateInput's RTL segment order and Arrow Left
(R5 §2.2, §3.3), and R4 probed Select's placement under RTL, not its arrow keys (R4 §2.3), and Select touch (tap opens,
tap on an item selects, tap outside closes) in four runs on a host whose machine ran in its own shadow root, not in
the family shape (R4 §2.6, P8). Every other combination is unprobed, so each pre-built row (C4, C8,
C9, C10, C11, C12, C13, C14, C15) proves RTL arrow behaviour and touch input in three engines for whatever its probes
above do not cover, and each custom row (C1, C2, C3, C5, C6), for which R1 had no machine to probe (R1 §2.11, §2.12),
proves RTL caret and arrow behaviour and touch input in three engines, before its claim holds. Touch claims rest on
Playwright emulation; real-device checks follow Miguel's policy (plan §10.1).

*Re-render under the pointer.* A render never replaces the text node of an element under the pointer between
`pointerdown` and `pointerup`, because WebKit then drops the click, on macOS and on Linux. In R4's Select (R4 §2.7,
probe P9) and R1's (R1 §2.12, P17), only Linux WebKit's focus on mousedown triggered such a render. Lit commits text
by setting `.data`, which keeps the node `[INFERENCE: no Lit-bound trigger was probed; R4 §2.7]`.

*DOM writes on author content.* Every write a Phase 2 component makes outside its own tree is one MANIFESTO Law 5
(`:47`) allows; §7.7 lists them.

*Zag `children` props.* A component never spreads a Zag `children` key, because `@zag-js/vanilla` `spreadProps` writes
it as `innerHTML` (`spread-props.mjs:85-87`, read in this review). Text renders through a Lit text binding, because
agent strings are untrusted (ARCHITECTURE §17.4 `:1705`).

*Focus visibility (§10 SD34).* C8, C9, C10 and C11 override their machine's `trackFocusVisible` effect, so the machine
never patches `HTMLElement.prototype.focus` or adds document listeners. Each computes `data-focus-visible` itself from
`:focus-visible` on its focusable element, which ARCHITECTURE §14.9 allows ("the machine or the component", `:1296`), as
`<line-chip>` does (ARCHITECTURE Revision Notes `:38`). Zag 1.49.0's `@zag-js/focus-visible` replaces the page's prototype `focus` on
the first start and restores it only on `beforeunload` (`dist/index.mjs:135`, `:151-155`, `:170`, `:182`; callers
`checkbox.machine.mjs:47`, `:81-83`, `radio-group.machine.mjs:53`, `:97-98`, `switch.machine.mjs:48`, `:77-79`,
`select.machine.mjs:270`, `:382-383`) `[INFERENCE: read from source; unprobed]`. Gate on each of these rows, before
approval, in three engines: the override takes effect in Zag 1.49.0, `HTMLElement.prototype.focus` stays the native
one, no `keydown`, `keyup`, `click` or `pointer*` document capture listener and no window `focus`, `blur` or
`beforeunload` listener from `setupGlobalFocusEvents` is added (`dist/index.mjs:151-170`), so C11's own outside-click
listener (§10 SD35) does not count, and `data-focus-visible` follows `:focus-visible`. If the machine does not allow
the override, the row returns to Miguel. The rows also drop Zag's `data-focus-visible` key from every prop object
they spread (consequence of 2026-12-02): with the global listeners gone, only Select's `setInteractionModality`
on open changes Zag's shared modality, which would then mark mouse focus on other components
(`dist/index.mjs:43`, `:207-210`, `:221-223`; `select.machine.mjs:453-454`; the key at `checkbox.connect.mjs:21`,
`switch.connect.mjs:19` and `radio-group.connect.mjs:29`, and the `onFocus` handlers that read the shared modality at
`checkbox.connect.mjs:113-119`, `switch.connect.mjs:113` and `radio-group.connect.mjs:186-193`) `[INFERENCE: read
from source; unprobed]`. Gate on a page where a `<line-select>` has opened, in three engines: mouse focus on a
Checkbox, a Switch and a Radio Group item sets no `data-focus-visible`. It lands in whichever of C9, C10 and C11
merges last, because C8 merges in step 3, before them (§6.0).

#### 6.C.2 Per-component contracts and gates

Each block fixes what this spec settles for the component and names the probe gates its component spec must pass
before it is APPROVED. Gates marked "before approval" block the spec; the others are acceptance items of the row.

**C1 Input** (Custom; ARCHITECTURE §13.3 `:644`)

- Anatomy: a `root` part framing a `prefix` slot, the default slot for the author's `<input>`, and a `suffix` slot.
  No `::part(input)`; consumer CSS styles the author's element directly (MANIFESTO Law 1 `:39`; ARCHITECTURE §15.1
  `:1377`). `line-tokens` `reset.css` gains no rule for the slotted control; consumer CSS styles it (ARCHITECTURE §14.10
  `:1345`).
- Form: the slotted `<input>` is the only form participant, before upgrade, after it and without JavaScript (D1;
  R7 §2.2, §2.3 "adopt" `[INFERENCE: R7's adopt shape is not form-associated; the SD6 host is, and the C1 gate covers
  it]`). The host shape follows §10 SD6. `custom-validity` (rule C4) calls `setCustomValidity()` on the
  slotted control, and the host reflects `data-invalid` and `:state(invalid)` from that control's validity
  (ARCHITECTURE §17.2 rule C4 `:1637`). `value` reads and writes the slotted control's `value` (Law 5).
- Field: the host's forwarding overrides give Field what it reads from a line control (ARCHITECTURE §9 `:510`,
  `:513`, `:522`). Field's references reach the slotted control through `ariaLabelledByElements` and
  `ariaDescribedByElements`. `validity`, `validationMessage`, `required` and `readOnly` read through to the slotted
  control. The host's `disabled` property is its own reflected attribute, the §10 SD44 source; Field reads `:disabled`
  on the slotted control (§6.C.2 C6), and the host reflects `data-disabled` and `:state(disabled)` from it. The host reflects `data-user-invalid` and
  `:state(user-invalid)` from the slotted control's `:user-invalid`, which a native `<input>` matches after interaction
  (R2 §2.2). Because `invalid` targets the slotted control and does not bubble (HTML, for a native control; R2 §2.1,
  probe 3.7 for a form-associated host; R3 §2.5), the host
  listens for it in the capture phase on itself and updates `:state(user-invalid)` synchronously, before Field's
  task-delayed re-read; it also re-reads on the slotted control's `change` and `focusout`, and in its
  `formResetCallback` (§10 SD6), which runs after the slotted control has reset (the reset-order gate below)
  `[INFERENCE: the order of user validity against `invalid` is reasoned from HTML, not probed]`. A control whose `form`
  attribute names a form the host is not in is reset by that form, which runs no `formResetCallback` on the host
  (R11 §2.5: the host's `reset` listener on `control.form` clears its state in six builds, and a host without it
  fails), so the host also listens for `reset` on `control.form`, re-resolved on adoption (§10 SD48) and
  when the control's `form` attribute changes, and re-reads in a task after it, as Field does (§6.C.2 C6; §10 SD6
  consequence of 2026-12-04). The host registers that listener in the capture phase and Field registers its own
  without capture, so the host's task is queued first and Field's re-read sees the cleared state: the `reset` event
  targets the form, at the target capture listeners run before non-capture ones (DOM, event dispatch), and timers
  with equal delay run in the order they were queued (HTML, timer initialisation steps) (§10 SD6 consequence, main
  session 2026-12-09; R11 §7.2 step 2 and §7.3 `host-reset-noncapture`, six builds). It fires
  `line-validity-change` when the slotted control's validity changes through a source the host can
  observe: the slotted control's `input` and `change`, its own `custom-validity`, its `value` setter, a
  `MutationObserver` on the slotted control's constraint attributes, and reset. A script write to the slotted control's
  `value` or a direct `setCustomValidity()` on it fires nothing the host can see. §10 SD6 stands, because the host
  itself never sets a form value or validity.
- Labels (§10 SD6, consequences of 2026-12-03): once defined, the host is labelable, so a wrapping `<label>` or a
  `<label for>` with the host's `id` targets it, not the slotted control (HTML labelable elements; R3 F5, F6).
  `shared/slotted-control.ts` runs F1's label writer on the slotted control (§6.F.1 Field hooks), with the host and the
  control as its label targets, so a `<label for>` on the input keeps naming it after upgrade; the writer resolves
  `<label for>` and the ancestor `<label>` itself and reads no `labels` NodeList (§10 SD43 consequence, Miguel
  2026-12-09; R11 §2.8), with `for` and `id` read as attributes (§10 SD27). The writer also forwards the host's own `aria-label` and
  `aria-description` to the control's `ariaLabel` and `ariaDescription`, as rule C5 requires (ARCHITECTURE §17.2
  `:1638`). The name follows native accname precedence: Field's forwarded references when present; otherwise an author
  name on the control; otherwise the host's forwarded `aria-label`; otherwise the labels. Field's described-by list
  wins over the forwarded `aria-description`, as natively, and an author `aria-description` on the control wins over
  the host's. These are ARIA reflection writes on the adopted control, which Law 5 allows, and the label and the input
  share a tree. An author name on the slotted control is an `aria-label` attribute the host did not write, or an
  `aria-labelledby` attribute with a non-empty value; the empty `aria-labelledby=""` a reflection write leaves is the
  writer's own marker (R3 §3.5). Each of these writes is an entry of the host-write table (§7.7.1), so its capture,
  its precedence over the author's value, its restore and the host's response to an author change follow the
  host-write lifecycle below (§10 SD48). The writer re-reads on connect, on `slotchange`, when the host's `aria-label`
  or `aria-description` changes (§6.F.1 Field hooks), and from a
  `MutationObserver` on its root node for `for`, `id` and child-list changes. A click on a label that targets the host
  focuses the slotted control. Before upgrade the host is not labelable, because an undefined element is not
  form-associated (R7 §2.1) and HTML's labelable elements include only form-associated custom elements, so without
  JavaScript only a wrapping `<label>`, whose first labelable descendant is then the slotted control, or a
  `<label for>` with the slotted control's own `id` names it (R7 §2.1, §2.2; R11 §2.2, `lab-nojs` and `lab-preupgrade`,
  six builds).
- Disabled (§10 SD44): the host forwards its own `disabled` to the adopted control's `disabled` property, a standard
  property Law 5 allows, as a union with the author's: it never clears an author `disabled` (§10 SD48; §7.7.1). A
  form-associated host's own `disabled` disables only itself (R9 §2.1).
- Host-write lifecycle (§10 SD48, Miguel 2026-12-04 and 2026-12-09), stated here once for C1, C2 and C5. Every
  property or attribute the host writes on an adopted control is an entry of the host-write table (§7.7.1), which gives
  the entry's source, its precedence over the author's value, and how its prior value is captured and restored.
  - Adoption is a `slotchange` that assigns the host a control it has not adopted, or a connect or reconnect of a host
    whose slotted control it has not adopted since its last release, so a first render, whose connect and initial
    `slotchange` see the same control, adopts it once (R11 §2.1, `lc-p1-noprior`). At a connect before the first
    render the default slot does not exist yet, so the host finds the control among its light-DOM children that carry
    no `slot` attribute; adoption is not delayed to the first render (R11 §5 G12; main session 2026-12-09). A host
    move, and a `moveBefore()` where the engine has it (WebKit 27.2 does not), disconnects (a release) and reconnects
    (an adoption) with no `slotchange` (R11 §2.1, §2.7). On adoption the host captures the author's
    prior value of each entry, absence included, custom validity before the `disabled` entry applies, then applies its
    own value by the entry's precedence. C2 also starts its machine at hidden (§6.C.2 C2). While no control is
    adopted, the host's forwarding setters store Field's list and write nothing; adoption applies the stored list
    after its capture (§10 SD48 consequence, main session 2026-12-09).
  - While an entry's source holds no host value, the entry holds its captured value. On release (a slot change or a
    move) and on the host's disconnect, the host restores exactly the captured value of every entry: the attribute or
    property as it was, or its absence. An empty captured `aria-labelledby=""` or `aria-describedby=""` is restored
    with `removeAttribute` and then `setAttribute(…, '')`, because in WebKit a bare `setAttribute(…, '')` after a
    reflection write keeps the reflected list, for both attributes (R3 §3.5; R11 §2.1, §2.7). On fallback (§6.F.3) the host restores the
    entries the stopped machine sources, which is C2's `type`. Release and disconnect also remove the host's `reset`
    listener on `control.form` and its `MutationObserver` and event listeners on the control, and disconnect C5's
    `ResizeObserver`; no C5 height write lands on the control after release or disconnect, whether the host cancels
    its pending frame (`cancelAnimationFrame`) or the frame callback first checks that the host still holds the
    control (§10 SD32 consequence, main session 2026-12-09; R11 §7.4 G20). The host dispatches nothing for a control
    it no longer holds (§10 SD48 consequence, main session 2026-12-09).
  - An author change to an entry while the control is adopted, which the host observes through a `MutationObserver`
    on the control's attributes, stops the host writing that entry and drops its capture, so the author's value stands
    (R11 §2.1). The host tells its own writes from an author's with `takeRecords()`: before each write it hands the
    observer's pending records to the author path, then writes, then takes and discards the records its write
    produced. A flag set around the write cannot mark them, because the records arrive after the write's call stack
    has unwound; every engine queues a record for a same-value `setAttribute`, and none for a `null` reflection write
    on an absent attribute (R11 §2.1, §2.7, §5 G11; main session 2026-12-09). An element-reflection list an author
    sets with no attribute value leaves only the `aria-labelledby=""` or `aria-describedby=""` marker, and every
    engine queues a record for that write even when the marker is already there, so the observer sees it (R11 §2.7; §4.1 `lc-p3-names-refl`);
    the list itself cannot be captured or restored, because the host never reads a reflection property back (§10
    SD27).
  - The name list resumes when the author's value is removed (§10 SD6), except that an author removal of the captured
    `aria-labelledby` while the host writes a list, itself an author change, stops the name list until the next
    adoption (R11 §5 G15; main session 2026-12-09). Every other entry resumes when the host's own
    source for that entry next changes (a new host value, a new Field list, a toggle press, a content or layout width change
    for C5), or on the next adoption (§10 SD48 fork 1 (b), Miguel 2026-12-09). On every resume the host first captures
    the entry's current value as the author's, as on adoption, then applies its own by the entry's precedence; release, disconnect and fallback
    restore that capture (§10 SD48 consequence, main session 2026-12-09).
  - Custom validity (§10 SD48 consequence, Miguel 2026-12-09): an author's custom error wins, as an author
    `aria-label` does. The capture is only whether the author had one, `validity.customError` read at adoption before
    the host's `disabled` entry applies. The host writes its non-empty `custom-validity` message only while the control
    has no author custom error; an empty host value is no override, and the entry returns to its capture. Before each
    write the host checks for an author change: where `willValidate` is true it compares the control's
    `validationMessage` with its last non-empty write; where it is false it compares `validity.customError` with
    whether its last write was non-empty, because a disabled, fieldset-disabled or `readonly` control is barred from
    constraint validation and its `validationMessage` is then `""` (HTML, the `validationMessage` getter). A custom
    error the host's last write did not cause is the author's: the host does not write, and resumes at the next source
    change at which no author error is present, re-capturing then. Release and disconnect run the same check and call
    `setCustomValidity('')` only if the host's last write was non-empty and is still the control's custom error. On
    release, on disconnect and when the host's `disabled` is removed, the host restores its `disabled` entry first and
    only then compares or restores custom validity (§10 SD48 consequence, Miguel 2026-12-09; R11 §2.1, §5 G4). When
    one host update carries both a `disabled` change and a `custom-validity` change, the host applies the `disabled`
    restore before it compares or writes custom validity (§10 SD48 consequence, main session 2026-12-09; R11 §7.4
    G19). While
    the host's own `disabled` entry is applied, the host writes no custom validity, whatever else also bars the
    control: it keeps the latest source value as pending. When it removes its `disabled`, it restores that entry
    first, then compares against the control's message, readable again where `willValidate` is true, so an author
    error wins as usual, and only then applies the pending value, if any; an author error drops the pending value, and
    the host resumes at the next source change with no author error present (§10 SD48 consequence, Miguel 2026-12-09,
    option (b); R11 §4.1 `lc-p8-limit` (3)). The known limit: while the control is barred by a `<fieldset disabled>`,
    by `readonly` or by an author `disabled`, the host cannot tell an author message that replaced its own from its
    own, so that author message is overwritten at a host source change and lost at a release that happens while the
    control is still barred (R11 §4.1 `lc-p8-limit`, §5 G3; §10 SD48 consequence, Miguel 2026-12-09) `[INFERENCE: R11
    observed the overwrite only on a disabled host, lc-p8-limit (3), and ran no author-disabled case]`. Until then the form
    stays invalid, because the author's error also blocks submission. `validity.customError` does not depend on
    barring, and `validationMessage` returns the custom message verbatim where `willValidate` is true and `""` while
    the control is barred, in three engines (R11 §2.7).
- Events: `line-input` and `line-change` from the slotted control's `input` and `change`. The native `input` and
  `change` bubble from the light-DOM control as they always do; the component dispatches neither (rule C3).
- Implicit submission, autofill and IME are the native control's own (ARCHITECTURE §15.1 `:1373`) `[INFERENCE: R7 §2.2
  did not probe autofill, password managers or IME; the C1 autofill gate covers autofill]`, and so is restore,
  which the first gate below proves (R7 §7 Q12).
- Shared code: the adopted-control logic lives in `packages/line-components/src/shared/slotted-control.ts`, which C2
  and C5 reuse and which runs F1's label writer from `@websublime/line-core` (§6.F.1), as Button's machine lives in
  `src/shared/` (Phase 1 spec AM-002).
- Gates:
  - R2's restore probe (restore on back navigation) and R7 §2.2's probes (reset, the `form` attribute, fieldset
    disabling and implicit submission) run on the slotted-native anatomy, before and after upgrade, in three engines;
    R1's static-fallback probe does not apply, because the author's control is the fallback (R7 §2.3, §7 Q12; plan
    §7.1).
  - The §10 SD6 host shape: the fixture host carries a `name`, and `FormData` has no entry under it; the host matches
    `:valid` while the slotted control is `:invalid`; a spy on `ElementInternals.prototype.setFormValue` and
    `setValidity` records no call from the host (main session 2026-12-15); under §10 SD6, its `formResetCallback`
    runs after the slotted control has reset `[INFERENCE: not probed]`. The host's `data-invalid` and
    `:state(invalid)` follow the slotted control's validity after each source the host observes (the control's
    `input`, the host's `custom-validity`, the host's `value` setter, a `required` toggle on the control, and a reset),
    and `line-validity-change` fires once per validity change for each of them and not for a script write to
    `control.value` (ARCHITECTURE §17.2 rule C4 `:1637`; §10 SD7; main session 2026-12-15).
  - The reflection-read gate of §6.C.1 (§10 SD27).
  - Autofill detection, by this mechanism: the host reflects `data-autofill` and `:state(autofill)` from the slotted
    `<input>`'s `:autofill`. The gate runs CDP `Autofill.trigger` on the full Chromium binary through a dedicated
    `channel: 'chromium'` Playwright project, because the headless shell lacks the `Autofill` domain (R2 §3.6); that
    project is an infra-supervisor edit of `playwright.config.ts` (§5; §4.0). Whether the full binary exposes the
    domain on CI's `ubuntu-latest` x86_64 runner is unprobed `[INFERENCE: R2 §3.6 ran on macOS arm64 only]`; if it does
    not, C1 claims no Chromium detection and records the gap. Firefox and WebKit have no automation hook, so the
    component claims no detection there (R2 §2.6; `docs/PRD.md:280`; ARCHITECTURE §15.3 `:1435`). The shadow
    `reset.input.css` trick does not reach a slotted input.
  - Field around `<line-input>` shows `data-error` after interaction with an invalid slotted control, `data-required`
    for a `required` slotted control, and `data-disabled` for a `disabled` slotted control and for one inside a disabled
    ancestor `<fieldset>`, in three engines, so G7's TextField path holds (§6.G.7). This cross-test lands in whichever
    of C1 and C6 merges second.
  - `line` catalog node (§6.C.3; §10 SD28): on both protocol versions, an Input node renders `<line-input>` with a
    surface-created `<input>` in its slot that carries `form=""`, and a bound value writes back on `line-input` and
    `line-change`, in three engines.
  - Labelling and focus (before approval; §10 SD6), in three engines. Before upgrade and without JavaScript, a wrapping
    `<label>` and a `<label for>` with the slotted control's own `id` name the slotted control and focus it on click.
    After upgrade:
    - `<label for>` with the host's `id` names the slotted control and focuses it on click;
    - `<line-input>.focus()` and Field's label click focus the slotted control;
    - changing a label's `for`, or moving the host into or out of a `<label>`, updates the name, and a re-read that
      finds no labels leaves the control with its native name;
    - an author `aria-labelledby`, and separately an author `aria-label`, on the slotted control inside a wrapping
      `<label>` keeps the native name;
    - a `<label for>` with the slotted control's own `id` keeps naming it after upgrade, composed with the host's
      labels;
    - changing the host's `id` away from a `<label for>` and back updates the name, in WebKit too (R11 §2.8, §5 G16;
      the writer's own resolution ran on the F1 element only, R11 §7.2, so C1's case is unprobed); a change of the
      control's own `id` is read through the writer's list, in Firefox on a second page until P4 (§7.6), because
      Playwright's name fallback reads WebKit's stale `labels` (`playwright-core` 1.65.1 `coreBundle.js`, whose
      accessible-name computation reads `element.labels`);
    - a host `aria-label` names the slotted control over the labels, an author `aria-label` on the control wins over
      the host's, and a host `aria-description` becomes the control's description in the Chromium CDP tree;
    - a host `aria-description` does not replace an author `aria-description` on the control.

    The Field cases run before approval with a probe Field that performs C6's documented writes (as R3 §3.2), and
    with `<line-field>` in whichever of C1 and C6 merges second. If the gate fails, the row returns to Miguel. C2 and
    C5 run the same gate (§6.C.2 C2, C5).
  - Disabled (§10 SD44), in three engines: `<line-input disabled>` makes the slotted input `:disabled`, absent from
    `FormData` and unfocusable; the host's `data-disabled` and `:state(disabled)` follow the slotted control's
    `:disabled` for the control's own `disabled`, the host's `disabled` and an ancestor `<fieldset disabled>`
    (ARCHITECTURE §14.8 `:1264`; main session 2026-12-15); the `disabled` entry's union, capture and restore run in the
    lifecycle gate below.
  - Blocked submission, in three engines: after a trusted click on the submit button of a form whose untouched
    `<line-input>` holds an invalid control, the host has `:state(user-invalid)` when Field re-reads, and Field shows
    `data-error` (R2 §3.2). This check lands in whichever of C1 and C6 merges second.
  - Host-write lifecycle (before approval; §10 SD48), in three engines where the entry is observable: for every entry
    of the host-write table (§7.7.1) the host makes, the gate runs these phases and asserts the entry after each:
    (1) adoption with no prior author value and with one, including a control appended to a host that is already
    disabled, a control that already carries `aria-labelledby=""` and `aria-describedby=""` from a prior reflection
    write, and a first render, which adopts once, so the host's own writes are never captured as the author's;
    (2) the host's override by the entry's precedence (Field forwarding for the two lists, a host `aria-label`,
    `aria-description`, `disabled` and `custom-validity`), and its end, when the host value goes, when the control
    leaves Field, and when a `slotchange` empties Field's `label` and `hint` slots (`label.remove()`, `hint.remove()`),
    each of which makes Field write `null` (§6.C.2 C6), and a direct `host.ariaLabelledByElements = []` and
    `host.ariaDescribedByElements = []`, which count as no forwarding, so both lists return to their capture and the
    control's labels name it (§6.F.1 Field hooks; R11 §5 G13) `[INFERENCE: unprobed; added after R11, which ran null
    writes only (R11 §3.2, §5 G13)]`; (3) an author change while adopted (an attribute
    write; for the two lists also a reflection write), after which the author's value stands, and then a change of
    the entry's host source (a new host value, a new Field list, a toggle press), after which the host re-captures and
    applies its own by the entry's precedence. For `ariaLabel` and `ariaDescription` the phase runs a set and a
    removal, read as the attribute: `control.setAttribute('aria-label', 'A1')`, then `host.setAttribute('aria-label',
    'H2')`, after which the control's attribute still reads `A1`, because an author value that is set wins; then
    `control.removeAttribute('aria-label')` and `host.setAttribute('aria-label', 'H3')`, after which it reads `H3`; `aria-description` runs the same
    steps. For the name list, the host writes again only once the author's value is removed (§10 SD48
    fork 1 (b); §10 SD6), and a second run removes the captured value: a control adopted inside a Field with an author
    `aria-labelledby="auth"`, then `control.removeAttribute('aria-labelledby')`, then a change of Field's label, after
    which the attribute stays absent and Playwright's name is `""`; after the next adoption (the control moved to the
    `prefix` slot and back) Field's list names it again (R11 §5 G15) `[INFERENCE: unprobed; added after R11]`; for
    custom validity, the author calls
    `setCustomValidity()`, host source change 1 leaves the
    author's message, the author clears it, and host source change 2 writes the host's message; (4) release by a slot
    change; (5) a host move (`b.append(host)`, and `a.moveBefore(host, null)` where the engine has it, which WebKit
    27.2 does not, R11 §2.7), and a move of the control into a second host with its own values, disabled, with a
    `custom-validity` it keeps pending while it is disabled (§6.C.2 C1 Custom validity), inside a Field showing its
    hint, which checks capture and apply; then, as a separate step, a
    move of a control into an enabled second host inside a `<form>` with no `custom-validity`, with a listener for
    every `line-*` event on the first host and one fresh run per source, each starting from a control whose validity at
    release differs from what its step leaves: a `required` control empty at its default, then a Playwright `fill`
    (valid); a `required` control the user filled in the first host before the move, then `control.form.reset()`
    (invalid); a `required` control empty at its default, then `control.removeAttribute('required')` (valid). In each
    run the first host dispatches nothing, read after a task, so a kept `input` or `change` listener, a kept `reset`
    listener and a kept `MutationObserver` each fail their run (R11 §4.1 `lc-p5-ctlmove-enabled` (1), any `line-*`;
    main session 2026-12-15) `[INFERENCE: R11 ran only an all-listeners mutant]`; with the disabled second host
    `fill` cannot run and validity never changes, so that check could not fail
    (R11 §2.1, §5 G5; main session 2026-12-09); (6) the host's disconnect (`host.remove()`), read while detached
    through attributes, properties and getters and, for names, after the control is appended to `document.body`
    outside any host, because Playwright computes no name on a detached element (R11 §2.9); for an entry a machine
    sources, (7) fallback; and, for custom validity, (8) a control under a disabled `<fieldset>`, a `readonly` control
    and a disabled host whose `custom-validity` changes, each adopted with and without an author custom error; the
    disabled host writes no custom validity while it is disabled (`validity.customError` false on a control with no
    author error) and writes its pending message once its `disabled` is removed `[INFERENCE: unprobed; added after
    R11]`. Then, for the fieldset-disabled and
    `readonly` controls adopted without an author error, which carry the host's message,
    `control.setCustomValidity('A1')` while barred, followed in one run by a release by slot
    change and in another by a change of the host's `custom-validity`, both while barred, and then the barring
    removed: after the release `A1` is lost (`validity.customError` false) and after the source change the control
    carries the host's message, as the known limit states (R11 §4.1 `lc-p8-limit`) `[INFERENCE: R11 ran the
    source-change overwrite only on a disabled host]`. For the disabled host:
    `control.setCustomValidity('A1')`, then `host.setAttribute('custom-validity', 'H2')`, then
    `host.removeAttribute('disabled')`, after which the control keeps `A1`, read as `validationMessage` once unbarred,
    because the author's error wins at the comparison; then `control.setCustomValidity('')` and
    `host.setAttribute('custom-validity', 'H3')`, after which the control carries `H3`; and in a run with a release by
    slot change while the host is disabled, the control keeps `A1`. The order run, which only a host that wrote before
    it was disabled can fail: (1) adopt with the host enabled and `custom-validity="H1"`, so it writes `H1`; (2)
    `host.setAttribute('disabled', '')`; (3) `control.setCustomValidity('A1')`; then either (i) a release by slot change
    while the host is disabled, after which the control keeps `A1`, or (ii) `host.setAttribute('custom-validity',
    'H2')`, then `await host.updateComplete`, then `host.removeAttribute('disabled')`, after which the control keeps
    `A1`; a host that compares before restoring `disabled` reads `A1` as its own `H1` while the control is barred, so
    it clears `A1` in (i) and applies `H2` in (ii) (§6.C.2 C1 Custom validity; §10 SD48 consequences, Miguel
    2026-12-09; R11 §7.2 `ad-p8-order` (3) and (4), §7.3 `cv-compare-before-restore`, six builds). Case (ii) runs a
    second time with both host writes in the same task and no `await` between them, after which the control keeps
    `A1`; this run checks the rule that one host update applies the `disabled` restore before it compares or writes
    custom validity, and it cannot catch a compare-before-restore host (R11 §7.2 `ad-p8-order` (5), §7.4 G19; §10
    SD48 consequence, main session 2026-12-09) `[INFERENCE: no mutant of the within-update order ran]`. After (4),
    (6) and (7) the control holds exactly the captured value, absence included, which after (3) is the value
    re-captured at the resume; for an empty captured list the attribute reads `""` and no element is still referenced.
    After (5) it holds the second host's values, with `validity.customError` false `[INFERENCE: unprobed; added after
    R11]`, because the second host keeps its
    custom validity pending while it is disabled, and the second host reads none of the first host's writes as an
    author value; after (8) capture and release behave as §7.7.1 states. The method per entry: attribute and property
    reads for every entry; Playwright role and name for the name list and `aria-label`, in three engines;
    `validity.customError` for custom validity, and its message read only after the control leaves the barred state,
    where `willValidate` is true; for the described-by list and `aria-description`, the Chromium CDP tree, and in
    Firefox and WebKit a getter read-back of the control's `ariaDescribedByElements`, which in Firefox runs on a
    second page until P4 (§7.3, §7.6; R3 §3.3). The empty-capture assertions after (4) and (6), and phase (3)'s
    reflection-write case, use the same methods: the name list through Playwright's name computation in three
    engines, the described-by list through the getter read-back in Firefox and WebKit and CDP in Chromium. Each
    phase asserts a value the entry would not hold if its rule were broken, so the gate can fail for each entry; R11
    §3.5 killed a mutant of each entry's rule with it, and the empty-capture restore can fail only in WebKit, because
    Chromium and Firefox clear the list on a bare `setAttribute(…, '')` too (R11 §2.1). The
    Field cases run before approval with a probe Field that performs C6's documented writes (as R3 §3.2), and with
    `<line-field>` in whichever of C1 and C6 merges second. C2 and C5 run it over their extra entries (§6.C.2 C2,
    C5). If it fails, the row returns to Miguel.
  - Reset through the `form` attribute (§10 SD6 consequence of 2026-12-04), in three engines: for a `<line-input>`
    outside form `f` whose slotted control carries `form="f"`, after a user edit leaves it `:user-invalid`, `f.reset()`
    and a click on `f`'s reset button clear the host's `:state(user-invalid)`, read after a task, and its Field's
    `data-error`; after the control's `form` attribute changes to `g`, a user edit and `g.reset()` clear both. Field
    learns of the reset through its own `reset` listener on the slotted control's `control.form` (§6.C.2 C6; §10 SD6
    consequence, Miguel 2026-12-09; R11 §2.5, §5 G2). The gate runs twice, with `<line-input>` defined before
    `<line-field>` and with `<line-field>` defined before `<line-input>`, so that in the second run Field's listener is
    registered before the host adopts; in both runs Field's `data-error` clears, because the host's capture-phase
    listener queues its task first (§10 SD6 consequence, main session 2026-12-09; R11 §7.2 step 2 and §7.3
    `host-reset-noncapture`, six builds). The Field assertion lands in whichever of C1 and C6 merges second.

**C2 PasswordInput** (Custom, settled 2026-11-27; shape per §10 SD46; `docs/PRD.md:281`; ARCHITECTURE §8 `:442`)

- Anatomy (§10 SD46): a `root` part framing a `prefix` slot, the default slot for the author's
  `<input type="password">`, a `suffix` slot, and a `toggle` part (ARCHITECTURE §13.3 `:645`); the toggle is an inner
  native `<button>`, so C2 takes `common` and `button` (ARCHITECTURE §14.7 `:1188`; Phase 1 spec SD84 precedent). As
  in C1, there is no `::part(input)`; consumer CSS styles the author's element directly (MANIFESTO Law 1 `:39`). The
  custom machine holds
  only the visibility, as `@zag-js/password-input`'s does (R1 §2.3).
- Form (§10 SD46): the slotted `<input type="password">` is the only form participant, before upgrade, after it and
  without JavaScript, where it is a working native password input (MANIFESTO Law 8 `:53`). The host shape follows
  §10 SD6: form-associated for its callbacks only, with no form value. Constraints, `name`, `autocomplete` and implicit
  submission are the native control's own; the author sets them on the `<input>`, so a password manager finds a
  password field in light DOM (ARCHITECTURE §16.2 `:1550`; §10 SD46; R2 §4 item 6 for the native `autocomplete`
  control only, which R2 put in an open shadow root).
- Restore (§10 SD46; §11.1 Q2): no engine saves or restores a native password input's value, so native parity holds
  by construction. Chromium's `PasswordInputType::ShouldSaveAndRestoreFormControlState()` returns `false` (159.0.8154.6
  `password_input_type.cc:60-62`), as WebKit's does (`PasswordInputType.cpp:50-53`), and Firefox saves no value for an
  input that has ever had `type=password` (`HTMLInputElement.cpp:6393`, `mHasBeenTypePassword`) `[INFERENCE: the
  Chromium, WebKit and Firefox locators are source reads, not in R2; WebKit and Firefox read on main]`. Chromium and
  Firefox save and restore a form-associated element's submission value (R2
  §2.4; WebKit does not), with no restore state too (Chromium `element_internals.cc`; Firefox `HTMLElement.cpp:93-123`,
  `ElementInternals.cpp:512-525`) `[INFERENCE: read from source]`, which is why C2 sets no form value.
- Visibility (§10 SD46): the `toggle` part switches the adopted control's `type` between `password` and `text`, a
  standard property Law 5 allows (MANIFESTO `:47`; §7.7). While it is `text`, Chromium and WebKit may save the value
  under the control's name and its current `type`, as for any native text input and as on native sites with a reveal
  toggle (Blink `form_controller.cc` `AppendControlState` and `TakeControlState`; WebKit `FormController.cpp:313`)
  `[INFERENCE: read on main; the gate below checks it]`. Firefox never saves it, because the input has had
  `type=password` (`HTMLInputElement.cpp:4774-4775`, `:6393`) `[INFERENCE: read on main]`. The visibility returns to
  hidden, with `type` back to `password`, on three events that are not lifecycle: the host's `formResetCallback` and
  its `reset` listener on `control.form` (§6.C.2 C1), a `submit` of the control's form owner, and `pagehide` (the
  `pagehide` rule is a main-session proposal of 2026-12-04 under §10 SD46). `type` is an entry of the host-write table
  (§7.7.1), so release, the host's disconnect and fallback restore its captured value, the author's `password`, and a
  host that adopts a control starts its machine at hidden (§10 SD48). The host listens for `submit` on the form owner
  `[INFERENCE: not probed]`. §10 SD10's `toggle-label` names the toggle, which renders only when labelled.
- The C1 contract, through `src/shared/slotted-control.ts`: Field, labels, `disabled` (§10 SD44), `custom-validity`
  (rule C4, after upgrade only), the `invalid` capture and the reset re-read of `user-invalid`, the host-write
  lifecycle (§10 SD48), events and the
  before- and after-upgrade split apply to C2 as C1 states them (§6.C.2 C1; §10 SD6, SD46). C2 claims no autofill
  detection in any engine: the notes' only method, CDP `Autofill.trigger`, filled an address, and Chrome's password
  manager was not probed (R2 §2.6, §3.6) `[INFERENCE: Autofill.trigger is a card and address API]`.
- Gates:
  - C1's gates on the slotted-native anatomy (with no restore, below), the §10 SD6 host shape, the reflection-read gate, labelling and focus, `disabled`, blocked
    submission, the host-write lifecycle and the reset through the `form` attribute run on a `<line-password-input>`,
    in three engines; before upgrade and without JavaScript the control is a working native password input (MANIFESTO
    Law 8). The Field-dependent cases run with C1's probe Field before approval, and with `<line-field>` in whichever
    of C2 and C6 merges second. The host-shape gate is SD46's security premise: a password stored as the host's
    submission value would enter the engine's saved form state `[INFERENCE: R2 §2.4]`.
  - No restore (before approval; §10 SD46): after a back navigation and after a reload, in three engines, the adopted
    control and its `FormData` entry hold no earlier password, as for a bare native `<input type="password">` on the
    same page; a native restore is recorded as drift (PROCESS §3).
  - Visible value (before approval; §10 SD46), in three engines: with the toggle at `text`, a `submit` and a `pagehide`
    each return `type` to `password` before the request leaves or the page is hidden. The page is then left and
    reached again by a back navigation, on which an inline parser script renders the control as `type="text"`, with
    the same `name` and position, when `performance.getEntriesByType('navigation')[0].type` is `back_forward`; a value
    Chromium or WebKit saved under the text key would restore into it, so the gate passes only when that control holds
    no earlier password `[INFERENCE: the key rule read on main]`. A control case on the same page shape runs first, in
    Chromium and WebKit: a bare native `<input type="password">` with no host, switched to `text` by the test, must
    restore its value into the script-rendered `type="text"` control after the back navigation; only then does the
    host case's "no earlier password" count, and if the control case does not restore, the gate records a method gap
    and the row returns to Miguel. Firefox saves nothing for this control (above). If an engine restores the host
    case, the row returns to Miguel. With the toggle at `text`, `form.reset()` and a reset-button click
    (read after a microtask), and a reset of the form an outside control's `form` attribute names (read after a task),
    return `type` to `password`, in three engines (R1 §7 Q10; §10 SD6 consequence of 2026-12-04).
  - The host-write lifecycle gate of C1 (§10 SD48) over `type`, in three engines: the toggle at `text` is the host's
    override; release by a slot change, a move, the host's disconnect and fallback (after F3's gate, §6.F.3) leave the
    captured `type="password"`. Starting at hidden: before the move, the receiving `<line-password-input>` has its
    toggle put at `text` with a control of its own, which a slot change then releases; the first control moves in, and
    the receiving host's toggle is at hidden and the control is `type="password"`. A re-adoption run releases a control
    by a slot change while the toggle is at `text`, returns it to the default slot, and asserts hidden and `password`.
    The receiving host's step can fail only because its toggle is visible before adoption: on a move the first host's
    slot is signalled first, so it restores `password` before the second host adopts `[INFERENCE: DOM slot-signal
    order on a move, reasoned from the DOM spec, not run]`.
  - The submit listener hides the password before the request leaves, in three engines.
  - `line` catalog node (§6.C.3; §10 SD28, SD46): on both protocol versions, a PasswordInput node renders
    `<line-password-input>` with a surface-created `<input type="password">` in its slot that carries `form=""`; the
    descriptor fixes `type="password"` in the native-control map's fixed attributes and never binds it (§10 SD45).
  - Password managers and Safari AutoFill stay best effort with no automated claim (ARCHITECTURE §16.3; R2 §6 Q12). A
    manual check per release is Miguel's decision (plan §10.1).
  - Security review (before merge; §10 SD20, SD45): `security-reviewer` reviews the row's descriptor and decides the
    agent password field's `autocomplete` token, which the descriptor then fixes and never binds, and how passwords
    reach `sendDataModel`, and keeps `pattern` only under the G3 `pattern` criterion (§6.G.3); G7 applies the outcome.

**C3 SearchInput** (Custom; ARCHITECTURE §13.3 `:646`)

- Anatomy: an inner `<input>` and a `clear` part that sends `CLEAR` to the machine; `reset.input.css` neutralises the
  WebKit search decorations (ARCHITECTURE §14.4 `:800-801`, §14.7 `:1189`).
  The C3 component spec picks the `clear` part's element; a native `<button>` takes `reset.button.css` too, as C2's
  toggle does, and adds `button` to the ARCHITECTURE §14.7 SearchInput row (`:1189`) through §11.2 item 48.
- Form: `FormControl`; implicit submission runs (§10 SD5).
- Anchor: the inner `<input>`, its role element (§6.F.1 Validity).
- Gate: the clear part's keyboard path and name follow §10 SD10.
- Gate: the reflection-read gate of §6.C.1 (§10 SD27).
- First wave (§10 SD47): C3 is the validating set's text `FormControl` control. Gates, in three engines, through the
  layer: the text value in `FormData` and the request, `minlength` after a user edit (§10 SD3) and `pattern` with a
  `v`-flag class, implicit submission under §10 SD5, reset, and restore on a back navigation (§6.F.1; §6.C.3 row 3).
  Its `<line-fieldset>` case runs in C7's acceptance, because C3 merges before G7 and C7 after it (§6.0 steps 4 and 5;
  §6.C.2 C7).

**C4 DateInput** (Pre-built, `@zag-js/date-input` 1.49.0; D15; ARCHITECTURE §13.3 `:647`)

- Anatomy: a `role="group"` of `<span contenteditable role="spinbutton">` segments in the shadow root (R5 §2.2;
  ARCHITECTURE §16.2 `:1486`).
- Dependencies (main session 2026-12-14, P2 folded into C4): C4 declares `@internationalized/date` at `^3.12.4` in its
  own PR, as it declares `@zag-js/live-region` (§4.2; D22), because it imports the package directly to convert its
  value strings (`YYYY-MM-DD`, `HH:MM`, `YYYY-MM-DDTHH:MM`) to and from the `DateValue` Zag takes `[INFERENCE: the
  direct import is the expected design, not yet written]`. If the C4 component spec finds no direct import, it routes
  an AM to Phase 1 spec §4.2 `:314` exempting a package declared to satisfy a dependency's peer (D22; §11.2 item 47).
- Form: `FormControl`. The value is the HTML normalized string of §6.F.1, empty while any segment is incomplete, as a
  native date input is, instead of Zag's last committed value (R5 §2.3 `staleClear`, §4 item 2). The host seeds its
  default at connect.
- Anchor: the first segment in locale order, because the `role="group"` takes no focus (§6.F.1 Validity; §6.C.1).
- Validity: `min` and `max` stay out of the machine, so Zag's silent clamp on blur never rewrites a value; the layer
  computes `rangeUnderflow` and `rangeOverflow`, and `badInput` for a partial entry (R5 §2.3, §4 item 2). Zag compares
  dates only, so the component compares a time bound itself (R5 §2.6 `[INFERENCE: read from source; R5 probed a date
  bound only]`). The segments carry `aria-required`, which
  `spinbutton` allows and `group` does not (WAI-ARIA), as R5 §4 item 2 offers; WAI-ARIA rules out the group.
- Time-only mode (D18): `granularity` and a custom `formatter` give hour and minute segments, plus a day-period segment
  in 12-hour locales `[INFERENCE: probed for en-US only]`, on 1.49.0 (R5 §2.5); the
  machine commits today's date, so the component drops it and the value carries no date (D18).
- Digits and IME: a `beforeinput` handler ahead of Zag's normalises full-width and locale digits to ASCII, and the
  component restores the segment text after `insertCompositionText` (R5 §2.5, §4 item 3).
- `createCalendar` stays opt-in, so the Gregorian default bundle does not carry the 3,876 B of non-Gregorian calendars
  (R5 §2.4, §4 item 9). The opt-in mechanism is the component spec's.
- Strings (§10 SD40, consequences of 2026-12-02 and 2026-12-03): the host exposes per-segment string attributes, so
  they fit ARCHITECTURE §17.2 rule C1 (`:1634`) and §17.3 as they stand, and the descriptor schema carries them:
  `<segment>-placeholder` and `<segment>-label` for each segment C4 renders, `year`, `month`, `day`, `hour`, `minute`
  and `day-period` (Zag's `dayPeriod`; D18's time-only mode uses `hour`, `minute` and `day-period`), and `era` when
  the formatter emits an era segment, as the Gregorian calendar does for a BC value (`date-input.machine.mjs:153-156`;
  `@internationalized/date` `dist/private/calendars/GregorianCalendar.mjs:118-122`). Zag's editable types are its
  `EDITABLE_SEGMENTS` (`date-input/dist/utils/segments.mjs:30-44`, read in this review). C4 renders no `second` (minute
  granularity).
  `empty-label`, after the §10 SD10 `<part>-label` pattern, is the consumer text that replaces "Empty" in the §10 SD39
  announcement; when it is absent, the announcement omits the word (MANIFESTO Out of Scope `:66`).
- Wiring (consequence of 2026-12-03): C4 passes no `translations.placeholder`, so Zag's merged default serves every
  segment (`date-input.machine.mjs:144`). Zag's default table is private to the package
  (`dist/utils/placeholders.mjs:407-427`; `package.json` `exports` holds only `.` and `./package.json`; read in this
  review), and C4 never copies it, because a copy would be line's own bundled i18n (MANIFESTO Out of Scope `:66`).
  For a segment whose `<segment>-placeholder` is set, C4 renders that text in place of `segment.text` and replaces the
  segment props' `aria-valuetext` while `segment.isPlaceholder` is true; this also covers `day-period` and `era`,
  whose placeholder Zag takes from the formatted value (`segments.mjs:131`). C4's `translations.segmentLabel` returns
  the attribute when set and otherwise `Intl.DisplayNames(locale, { type: "dateTimeField" })` of the type,
  capitalised, which C4 computes itself, because Zag's `segmentLabel` has no fallback once set (`segments.mjs:69-73`).
- Gates:
  - Live region and "Empty" (before approval; §10 SD39): C4 overrides the machine's `setupLiveRegion` effect, so the
    region is created in C4's shadow root from the start (`createLiveRegion({ level: "assertive", document, root })`,
    the level and document Zag passes, `date-input.machine.mjs:241-243`; the default `polite` level would give
    `role="status"`, `dist/index.mjs:25`, `:46`), and its `announceSegmentValue` action, so the announcement carries
    consumer text in place of "Empty" (R5 §2.5; MANIFESTO Law 5 `:47`, Out of Scope `:66`). No node reaches
    `document.body`, which supersedes the move of the Z29 round 1 DateInput ruling. Sources:
    `date-input.machine.mjs:67`, `:240-246`, `:415-426` (read in this review); `@zag-js/live-region` 1.49.0
    `dist/index.mjs:27`, whose `getParent` falls back to `doc.body` without a `root` or when a `root` function returns
    null, so C4 passes its shadow root itself; `@zag-js/vanilla` `machine.mjs:78`, `:94`, which resolve both through
    `machine.implementations`
    `[INFERENCE: read from source; unprobed]`. The gate, in three engines: the
    overrides take effect; no node is appended to `document.body`; the region keeps `role="alert"`,
    `aria-live="assertive"` and `aria-atomic="true"`; a `MutationObserver` record shows the region's text never holds
    Zag's "Empty"; in Chromium the CDP tree shows the region's `live`, `atomic` and `relevant` properties and its text.
    R5 tested no screen-reader announcement in any engine (R5 §2.2). If the override does not take
    effect, C4 falls back to moving the region into its shadow root right after the machine starts and to §11.1 Q1's
    fallback (a), and the row returns to Miguel. A desktop screen-reader pass is Miguel's decision (plan §10.1
    `:733-734`).
  - Strings (§10 SD40), in three engines, with a partial set of attributes: a `<segment>-placeholder` override shows in
    place of that segment's text and replaces its `aria-valuetext` while the placeholder shows, `day-period` included;
    a `<segment>-label` override replaces that segment's `aria-label` and its label in the announcement; a segment
    with no attribute keeps Zag's default placeholder and the `Intl.DisplayNames` label; with no `empty-label` the
    announcement holds no "Empty" `[INFERENCE: unprobed]`.
  - Segment values, in the Chromium CDP tree: each segment's `value` is `0` while its placeholder shows and equals the
    segment's number once set (R5 §2.2). `valuetext` is recorded as the observed `""` and is not asserted against
    `aria-valuetext`; what a screen reader then reads is the recorded gap of the §10.2 R5 Q7 row, pending the desktop
    screen-reader pass that is Miguel's decision (plan §10.1 `:733-734`; R5 §6 Q7).
  - The time-only value has no date in `FormData` or in `line-change`, in three engines; the R5 probe committed today's
    date through `onValueChange` (R5 §2.5).
  - Incomplete entry (R5 §2.3 `staleClear`, §3.5), in three engines: after a full date is typed, one segment cleared
    and the control blurred, `FormData` holds `""` under the name and `validity.badInput` is `true`.
  - Blocked submission, in three engines: a blocked submission focuses the first segment in locale order, C4's anchor
    (§6.F.1 Validity) `[INFERENCE: R2 probed no anchor that cannot take focus]`.
  - Required segments (R5 §2.2 recorded `required: false` on stock Zag; §3.8): in the Chromium CDP tree each segment
    of a `required` DateInput reports `required: true`; axe does not check the attribute (R5 §3.8).
  - The digit normaliser in three engines through `insertText`, with full-width `１２` and, under ar-EG, Arabic-Indic
    `٥`, which the machine ignores unnormalised (R5 §2.5); and the composition restore in Chromium (CDP composition),
    where the case also records the segment value, because `imeSetComposition` with `１２` left the machine state empty
    (R5 §2.5), and in Firefox, where `insertText` arrives as `insertCompositionText`; WebKit composition cannot be
    driven and stays a recorded gap (R5 §2.5, §3.3).
  - The static fallback (R5 §6 Q13): a native `<input type="date">` would bring back the picker icon and popup that
    ARCHITECTURE §16.2 rules out (`:1484-1494`). The component spec proposes a template; a template that needs a native
    date input returns to Miguel.
  - An iOS VoiceOver pass is Miguel's decision, before DateInput ships; C4 does not merge until Miguel has decided
    (plan §10.1).
  - Hidden input (before approval; §6.C.1 Hidden machine inputs): if C4 does not render Zag's hidden input, a probe
    shows in three engines that the machine works without it; if it renders it, the input carries no `name` and no
    `form`.
  - The reflection-read gate of §6.C.1 (§10 SD27).

**C5 Textarea** (Custom; ARCHITECTURE §13.3 `:648`)

- Anatomy, form, Field and events as C1, through `src/shared/slotted-control.ts`. Native resize stays on by default
  (ARCHITECTURE §16.2 `:1574`). Enter inserts a newline, as a native textarea does.
- Auto-resize (§10 SD32) is opt-in through the `auto-resize` prop (`docs/PRD.md:284`; ARCHITECTURE §16.2 `:1574`).
  When set, C5 implements its own height-only resize and does not use `@zag-js/auto-resize`, whose 1.49.0
  helper also sets `style.overflowY` and defines an own `value` accessor that its cleanup never removes
  (`dist/autoresize-textarea.mjs`). The resize recomputes on `input`, on a `value` write the component makes, in the
  host's `formResetCallback` and its `reset` listener on `control.form` (§10 SD6; §6.C.2 C1), and on a
  `ResizeObserver` of the control, observing its content box (the default). Every recompute, whatever its trigger,
  is deferred to the next animation frame (`requestAnimationFrame`) and coalesced, so the triggers before one frame
  make one height write in it (§10 SD32 consequence, main session 2026-12-09; R11 §7.4 G21). A write inside the
  `ResizeObserver` callback raised `ResizeObserver loop completed with undelivered notifications` as an `ErrorEvent`
  on `window` in all three engines, an error MANIFESTO Law 9 (`:55`) keeps from the consumer, and the deferred write
  raised none (R11 §2.6, §5 G6, §7.2 `ad-c5-raf`; §10 SD32 consequence, main session 2026-12-09). C5 first measures after
  the host's first update, because at the first connect the slotted textarea is not yet in the flat tree and has no
  box (R11 §2.6, §5 G12). C5 writes only `style.height` on the
  adopted `<textarea>`, an entry of the host-write table whose captured inline height release restores (§7.7.1;
  §10 SD48); it defines no accessor and writes no other inline style, so its one write is the height Law 5 allows
  (MANIFESTO `:47`; ARCHITECTURE §6 `:393`).
- Native resizer (§10 SD48 consequences, Miguel 2026-12-09): an inline `style` height the host did not write, a user's
  drag of the native resizer included, is an author change. A size change that arrives together with an inline
  `style.width` or `style.height` write the host did not make, as a diagonal drag of the resizer brings, is part of
  that author change, not a source change. In observer terms (main session 2026-12-09; R11 §3.2, §5 G7), a
  `ResizeObserver` callback is part of the author change when the control's inline `width`, or an inline `height` the
  host did not write, differs from the value the host saw at the previous callback, because the `MutationObserver`
  record of the inline write and the `ResizeObserver` callback arrive separately. A height-only callback with no such
  difference is not a source change. The dragged height stands until the next change of the control's content or of
  its layout width, which means a container or viewport change with no accompanying inline write the host did not
  make; at that change the host resumes, re-capturing (§6.C.2 C1). Native `resize` stays on both axes (ARCHITECTURE
  §16.2 `:1574`). After a diagonal drag in default CSS only a content change or the next adoption resumes the host,
  because each engine writes an inline px `width` on that drag, which beats responsive author CSS, so a container
  resize changes no layout width: 366 px against a 300 px container in five builds (R11 §2.6; the source reads agree:
  Chromium `paint_layer_scrollable_area.cc` `Resize()`, WebKit `RenderLayer.cpp:3298`, Firefox
  `XULResizerElement.cpp:307-311`). The engines' drag writes differ: macOS Firefox also writes an inline `width` on a
  vertical-only drag of a textarea with an intrinsic width, which the gate's `width: 100%` fixture avoids, and WebKit
  writes inline margins on both drag kinds (R11 §2.6). The WebKit margins, and the empty `style=""` attribute every
  engine leaves after `style.removeProperty('height')`, are engine effects, not host writes, so release leaves them
  (R11 §2.6, §5 G9; main session 2026-12-09).
- Gate: as C1, the §10 SD6 host shape, the reset through the control's `form` attribute and the `line` catalog node with a surface-created
  `<textarea>` included (§6.C.3).
- Gate: the host-write lifecycle gate of C1 (§10 SD48) over C1's entries and `style.height`, in three engines: after
  release, a move and the host's disconnect, the `<textarea>` holds no own property and exactly its captured inline
  `style.height`, absence included (§10 SD32); other inline declarations an engine wrote, and an empty `style`
  attribute, are not host writes and are not checked (R11 §5 G9). Its phase (3) for `style.height` runs three cases in
  a fixture whose textarea has `width: 100%` of its container and `box-sizing: border-box` from the start
  `[INFERENCE: R11's drag fixture had no box-sizing: border-box]`, each with
  a `ResizeObserver` on the textarea observing
  its content box, the box C5 observes, an `error`
  listener on `window` and the inline `style` read after each step. (a) `textarea.style.height = '200px'`, then the
  height-only resize it causes: the height stays `200px`; then a stylesheet class that changes only `padding-block`,
  a height-only resize of the content box with no inline write, for which the test's
  observer records a callback: the height stays `200px`, so a host that takes
  a height-only callback as a source change fails (R11 §5 G8) `[INFERENCE: a `rows` change does not resize a textarea
  whose inline height is set, so the step changes the content box through CSS; unprobed]`; then the container's width
  changes: the textarea's layout width changes and the host resumes, re-capturing `200px`, so `style.height` again
  holds the host's content-fit height (§10 SD32). (b) A vertical-only drag of the resizer (`mouse.move` to the
  resizer, `down`, a move with the same x, `up`): the dragged height stands and `style.width` stays empty; then the
  container's width changes and the host resumes, as in (a). (c) A diagonal drag the same way, with a move that
  changes x and y: `style.width` holds a px value, the dragged height stands through a container width change, and
  the next content change (a Playwright `fill`) resumes the host. In each case release restores the height
  re-captured at the resume, and no `ResizeObserver` loop `ErrorEvent` reaches `window` and no Playwright `pageerror`
  fires (MANIFESTO Law 9 `:55`; §10 SD32 consequence, main session 2026-12-09; R11 §2.6, §5 G6). Cases (b) and (c)
  drag with the Playwright mouse in Chromium, Firefox and macOS WebKit, the last on a recorded macOS run (§7.6),
  because the Playwright mouse does not operate the native resizer in Linux WebKit; there they run their scripted
  equivalent, the inline writes a drag makes: for (b) `textarea.style.height` set to a new px value, for (c)
  `textarea.style.width` and `textarea.style.height` set together (R11 §2.6, §2.9, §5 G9; main session 2026-12-09).
- Gate (§10 SD32 consequences, main session 2026-12-09), in three engines: no height write lands on the textarea
  after its release. Each run uses a freshly adopted textarea, with the test's listener or observer added after the
  host's, so the host's runs first, and a `requestAnimationFrame` spy installed before adoption. Each case starts a
  recompute and releases the textarea before its frame: (a) a container width change, released from a second
  `ResizeObserver` created after the host's, whose callback runs after the host's in the same rendering update and
  disconnects itself before it releases; (b) a Playwright `fill`, an `input`, released from an `input` listener the
  test adds after the host's. At the release the spy shows a height frame requested and not yet run, the order R11
  logged (frame scheduled, then release). Each case releases twice, each on a fresh adoption: by a slot change
  (`textarea.slot = 'prefix'`), and by a move of the textarea out of the host into a rendered container
  `[INFERENCE: unprobed; R11 ran slot-change and disconnect releases]`. After two animation frames `style.height`,
  read as the inline style, equals the restored capture, and no `error` reaches `window`. The gate accepts either
  means, `cancelAnimationFrame` or a frame callback that checks it still holds the control (R11 §7.2
  `ad-c5-cancel-slot`, §7.3 `c5-no-cancel-raf` and `c5-no-cancel-raf-guarded`, §7.4 G20, G21). A release by
  `host.remove()` is a step too, in two runs: `host.remove()` runs between the trigger and its frame, and after two
  animation frames `style.height`, read while the textarea is still detached, equals the restored capture; in the
  second run the test appends the textarea to a rendered container right after `host.remove()` and reads it again,
  with the same expectation `[INFERENCE: unprobed for other fits]`. R11's `NaNpx` result, where the stale frame's fit
  on the detached textarea was no valid length and its write was dropped, held only for R11's own fit (R11 §7.3
  `c5-no-cancel-raf`). Case (b) is `[INFERENCE: unprobed; R11 deferred only observer-caused writes]`.
- Gate (§10 SD32): after `form.reset()`, and after a reset through the control's `form` attribute, the height matches
  the reset content after the next animation frame, in three engines.

**C6 Field** (Custom; ARCHITECTURE §9 `:500-524`; D11–D13)

- Anatomy: slots `label`, default, `hint` and `error`; parts `root` and `indicator` for the required indicator
  (ARCHITECTURE §9 `:504`, `:515`). Not form-associated.
- State: explicit props first, then native events and a re-read of `control.validity` for any control, then
  `line-validity-change` from a line control (ARCHITECTURE §9 `:508-511`). It reflects `data-focused`, `data-filled`,
  `data-error`, `data-disabled`, `data-readonly` and `data-required`.
- `data-error` is the shown error, which is the explicit `error` (§10 SD8) or the control's interaction state. Field reads
  `:state(user-invalid)` on a line control and `:user-invalid` on a native control. It never reads `:user-invalid` on a
  custom element, which Firefox matches from load (R2 §2.2; §10 SD4).
- Re-reads after `invalid` and `reset`: Field captures `invalid` before the control's own listener sets `user-invalid`
  (ARCHITECTURE §9 `:510`; R3 §2.5), and a reset fires no event on the controls, while `line-validity-change` stays
  silent for a control that stays invalid at its default (§10 SD4, SD7). So Field re-reads the control's interaction
  state in a task (`setTimeout(0)`) after each `invalid` it captures and after the form owner fires `reset`, through
  a `reset` listener registered without capture. For an SD6 host Field resolves that form owner through the slotted
  control its lookup finds (Disabled below), as that control's `form`, not through the host, whose form owner is
  `null` when only the slotted control names the form; it re-resolves it on connect, on each `slotchange`, when its
  lookup re-runs (Moving controls below) and when that control's `form` attribute changes, as C1 does (§10 SD6
  consequence, Miguel 2026-12-09; R11 §2.5, §5 G2). The
  SD6 host's own listener on that form runs in the capture phase, so its re-read task is queued before Field's and
  Field reads the cleared state (§6.C.2 C1; §10 SD6 consequence, main session 2026-12-09; R11 §7.2 step 2, six
  builds). A task, because
  a microtask queued in Field's listener would run before the host's `invalid` listener and before the elements reset
  `[INFERENCE: from HTML event-loop ordering; not probed]`.
- A slotted element without `validity`, such as the `<line-fieldset>` of a `multipleSelection` × `checkbox` ChoicePicker
  (§10 SD29): Field reads no validity from it, takes `data-error` from its explicit `error` only, and writes no ARIA
  reflection property on it, because a reflection write on a host with no forwarding override names and describes that
  host itself (R3 §2.2, F2c, which observed the name in three engines and the description in Chromium and Firefox,
  WebKit's being unreadable `[INFERENCE: R3 probed form-associated hosts]`; §10 SD29 consequence of 2026-12-03). Such a
  host matches neither `:disabled` nor `:enabled` (R9 §2.6), so Field reads `data-disabled` from it. The target of
  Field's §10 SD9 `MutationObserver` for `data-disabled` is any slotted element that matches neither `:disabled` nor
  `:enabled`, SD9's criterion (SD9 consequence of 2026-12-03), not the `validity` classification below, so an element
  still undefined when Field collects its targets is watched too. C7 carries the gate, because it merges after C6
  (§6.C.2 C7).
- Disabled: §10 SD9, as is. For a slotted-native host (C1, C2, C5), Field applies SD9 to the slotted control: it re-reads
  `:disabled` on the slotted control, and the `MutationObserver` watches that control's `disabled` attribute and the
  `<fieldset>` elements above it. This applies SD9's mechanism to another element; it adds none. Field finds that
  control without importing C1, C2 or C5 (MANIFESTO Law 4 `:45`), and only for a slotted element whose tag name,
  compared as a string, is `line-input`, `line-password-input` or `line-textarea` (§4.2 `:212`, `:213`, `:216`): the
  first light-DOM child `<input>`, `<textarea>` or `<select>` that carries no `slot` attribute, a lookup that needs no
  definition, so it works before the host upgrades (R11 §3.2, §5 G14; main session 2026-12-09). Field treats any other
  custom element as a `FormControl` host and reads the host itself, so a family's own light-DOM machine input, such as
  Select's hidden `<select>`, is never taken for its control (§6.F.1 Form value; main session 2026-12-09). C6 adds
  the `./field` row of `ALLOWED_TAG_REFERENCES` for these three tags (§4.2; Phase 1 spec AM-090).
- Moving controls (main session 2026-12-15): a control that enters or leaves an SD6 host already in Field's default
  slot fires `slotchange` only in the host's shadow root, so Field also observes each such host's child list with a
  `MutationObserver` and, on a change, re-runs the lookup, re-resolves the form owner and re-collects the §10 SD9
  targets `[INFERENCE: R11 ran the lookup and the form-owner reset only with the control present when Field connected,
  §2.5, §5 G2, G14]`.
- Labelling: Field sets `control.ariaLabelledByElements` to the slotted label and `control.ariaDescribedByElements` to
  the hint and, while the error is shown, the error. It removes the error from the list when hidden, because a hidden
  element that stays referenced is still read in Chromium and Firefox, WebKit not observed (R3 §2.3, F15; §5 item 3). Field keeps the list it set and edits that
  copy; it never reads the control's property back (§10 SD27). For a list with no element, as when a `slotchange`
  empties its `label` slot, or its `hint` slot while no error is shown, Field writes `null`, not an empty array, and a
  host's forwarding override reads an empty array as no forwarding too (R11 §3.2, §5 G13; main session 2026-12-09).
- Definition order, forwarding end and reconnect (main session 2026-12-09): Field writes these properties on a slotted
  element with a custom-element name only once it is `:defined`, awaiting `customElements.whenDefined(localName)`; the
  continuation writes only if the element is still Field's slotted control and Field is still connected. A write on an
  undefined element lands on the native `Element.prototype` accessor, which the upgrade's override never sees, and no
  `slotchange` fires on upgrade, so a Field that writes at once leaves the defined control unnamed (R11 §3.5
  `field-no-defined-wait`). In the same continuation Field re-reads the control's full state (`required`, `readOnly`,
  `:disabled`, its value and so `data-filled`, its validity and `user-invalid`), so its state does not wait for a
  first `line-validity-change` the control may never fire (R11 §3.5 `field-no-reread`). It re-collects no §10 SD9
  observer targets there: its lookup for an SD6 host's slotted control (Disabled above) works before definition, so
  the targets collected on connect and at `slotchange` are already right, and a re-collection in the continuation
  changed no outcome in four builds (R11 §3.5 `field-no-recollect`, §5 G14; main session 2026-12-09). Field
  classifies an element by `validity` only after `whenDefined`, and writes `null` only on elements it wrote to, so a
  `<line-fieldset>` stays untouched (§10 SD29). On a `slotchange` that removes a slotted control Field wrote to from the default slot,
  and on Field's own disconnect, Field writes `null` to that control's `ariaLabelledByElements` and
  `ariaDescribedByElements`, an orchestrator's reflection write (MANIFESTO Law 5 `:47`); for an SD6 host the `null`
  goes through the forwarding setter, which ends forwarding, so the host restores its capture (§10 SD48). On its own
  connect Field writes both lists again on its slotted controls, under the same `:defined` rule, because a move of the
  Field with its control fires no `slotchange`; a removal and re-insertion, and a `moveBefore()` where the engine has
  it, run `disconnectedCallback` and then `connectedCallback` on a Lit element (R11 §2.1, §2.3).
- Label activation: Field never writes `for` on the author's `<label>`, because MANIFESTO Law 5 gives an orchestrator
  ARIA reflection properties only (`:47`; ARCHITECTURE §6 `:394`). An author `<label for>` activates natively, because
  it focuses a form-associated host's inner input through `delegatesFocus`, or for C1, C2 and C5 through the §10 SD6
  host (R3 §2.2; §6.C.1; §6.C.2 C1); inside a Field, Field's
  references name the control, and outside one §10 SD43 does. Whether it also toggles a `<line-checkbox>` is a C8
  gate. It also names the `generic` host in Chromium and Firefox (R3 F13), a cost the author accepts with it
  `[INFERENCE: R3 §7 Q3 asks for a screen-reader pass, which no note ran]`; the forms guide states the cost (§6.D.2).
  Field forwards a click on any other label content to `control.focus()` (ARCHITECTURE §9 `:513`).
- The floating label is not built in; `data-focused` and `data-filled` enable it in CSS, and row D1 documents it
  (ARCHITECTURE §9 `:517`).
- Gates, in three engines unless stated:
  - Field around a native `<input>`, a native `<select>` and the F1 test element (`@websublime/line-testing/form-control`,
    §4.5) proves the state priorities and the label hand-off (R3 §2.6).
  - Hidden-error removal: through the description in the Chromium CDP tree, and in Firefox and WebKit through a read-back
    of the role element's `ariaDescribedByElements`, which in Firefox runs on a second page until P4 (§7.3, §7.6; R3
    §2.4, §3.3). For a line control, such as the F1 test element, the read-back goes through the open shadow root to the
    role element, because the host's getter returns the list Field stored (§6.C.1); for a native control it reads the
    control itself.
  - After a trusted Playwright click on the submit button of a form with invalid controls, a native one, a
    `<line-input>` (§6.C.2 C1) and a `<line-password-input>` (§6.C.2 C2), each control's Field shows `data-error`;
    after a trusted click on a reset button, a control that is invalid at its default clears its Field's `data-error`;
    in three engines. The `<line-input>` case lands in whichever of C1 and C6 merges second, and the
    `<line-password-input>` case in whichever of C2 and C6 merges second.
  - Field around `<line-input>` and around `<line-password-input>` (§6.C.2 C1, C2): each cross-test lands in whichever
    of C6 and that row merges second.
  - Forwarding ends, in three engines: a native control, the F1 test element and a `<line-input>` moved out of a
    Field lose Field's name and description, and an SD43 control then takes its name from its `<label for>` again
    (§10 SD43). For a Field that is disconnected with its control, the test reads back while the control is still
    detached inside the Field: the native control carries no `aria-labelledby` and no `aria-describedby`, and the F1
    test element's role element, read through its open shadow root with the `ariaLabelledByElements` and
    `ariaDescribedByElements` getters, no longer references Field's label or hint (its own name element may stay,
    §6.F.1 Field hooks); in Firefox that read runs on a second page until P4 (§7.6). The `<line-input>` cases land in
    whichever of C1 and C6 merges second.
  - Field moved with its control, in three engines: after a removal and re-insertion, and after `moveBefore()` in the
    engines that have it (WebKit 27.2 does not, R11 §2.7), a native control, the F1 test element and a `<line-input>` carry Field's name and
    description again. For the `<line-input>`, which carried no `aria-labelledby` or `aria-describedby` at its first
    adoption, the test then removes the Field and releases the control, which then carries neither (§10 SD48). The
    `<line-input>` cases land in whichever of C1 and C6 merges second.
  - Definition order, in three engines: with `<line-field>` defined before the F1 test element and before
    `<line-input>`, each control is parsed inside the Field, then `customElements.define` runs for it. After the
    definition its role element carries Field's name (Playwright role and name) and description (the Chromium CDP
    tree; in Firefox and WebKit a getter read-back of `ariaDescribedByElements`, in Firefox on a second page until P4,
    §7.6), the host carries no `aria-labelledby`, and Field carries `data-required`, `data-disabled` and `data-filled`
    for a `required`, a disabled and a filled control. Before `customElements.define` runs, the test registers on
    `window` a capture-phase `line-validity-change` listener that calls `stopImmediatePropagation`; `window` is first
    on the capture path, so no Field listener, in either phase, receives the event, and Field's `data-*` still hold
    after the definition, which proves the `whenDefined` re-read whatever F1 dispatches (§10 SD7; main session
    2026-12-14). For
    `<line-input>`, `input.toggleAttribute('disabled')` on the slotted `<input>` and then
    `fieldset.toggleAttribute('disabled')` on an ancestor `<fieldset>` each update Field's `data-disabled`, read after
    a task (§10 SD9); these steps check that Field's SD9 observer watches the control its lookup finds, not the host
    `[INFERENCE: R11 ran no mutant that observes the host; with the light-child lookup, which works before definition,
    a re-collection mutant passes them, and a lookup that needs definition kills it, R11 §3.5]`. The same assertions hold when an already-defined control and its Field are inserted together,
    with one `appendChild` of a Field that holds the control. The `<line-input>` cases land in whichever of C1 and C6
    merges second.
  - Removal before definition, in three engines: a `<line-input>` and the F1 test element, each undefined inside a
    Field that holds a label and a hint, are moved out of the Field into `document.body`, and in a second run the Field
    is removed with them inside; then `customElements.define` runs. The control's `aria-labelledby` and
    `aria-describedby` attributes are absent, and the `ariaLabelledByElements` and `ariaDescribedByElements` getters
    of the host and, for the connected F1 test element, of its role element through the open shadow root return no
    Field element, in Firefox on a second page until P4 (§7.6). The `<line-input>` case lands in whichever of C1 and
    C6 merges second.
  - A disabled outer `<fieldset>` around an enabled inner one: Field's `data-disabled` follows the effective state;
    toggling the inner fieldset changes it only while the outer one is enabled (§10 SD9; R9 §2.5, P3).
  - Read-only and focus, in three engines: around a native `<input readonly>`, the F1 test element with `readonly` and a
    `<line-input>` whose slotted control is `readonly`, Field reflects `data-readonly`; around a line control without
    `readonly` it does not, which fails a Field that reads `:read-only`, because a form-associated host always matches
    it (R3 §2.6); focus entering the control sets `data-focused`, and focus leaving it clears it (plan §2.2;
    ARCHITECTURE §9 `:506`). The `<line-input>` case lands in whichever of C1 and C6 merges second.
  - Moving control (main session 2026-12-15), in three engines: a `<line-input>` in a Field, emptied, then given a
    `disabled` control moved in from elsewhere, makes Field reflect `data-disabled`; toggling that control's
    `disabled` and an ancestor `<fieldset>`'s `disabled` updates it, read after a task; after the control is enabled
    and a user edit leaves it `:user-invalid`, Field shows `data-error`, and `control.form.reset()` clears it, read
    after a task; once the control moves out, Field shows neither. The case lands in whichever of C1 and C6 merges
    second.
  - Label click focus, per control: a click on Field's label focuses the focus target of each Field-compatible control
    merged so far, its role element, or for C4 the first segment in locale order (R5 §2.2) `[INFERENCE: R5 ran no delegatesFocus host]`, with no `tabindex` on C4's
    group; each later C row adds its own case in its acceptance (§6.C.1 `delegatesFocus` rule; §6.C.3 Field row).
  - Fallback flip with `<line-field>`, in three engines: the F3 flip case (§6.F.3), forced as in R1 probe P6 on the F1 test
    element with a machine inside `<line-field>`, after which the test first asserts that the role element is a
    different node, and the new role element carries Field's name (Playwright
    role and name) and description (the Chromium CDP tree; in Firefox and WebKit a getter read-back of
    `ariaDescribedByElements` through the open shadow root, in Firefox on a second page until P4, §7.6) (§10 SD43).
  - The reflection-read gate of §6.C.1 (§10 SD27). The Firefox axe scan is skipped until P4 (§7.6).

**C7 Fieldset** (Static; D19; ARCHITECTURE §15.1 `:1375`)

- Anatomy: a `root` frame around a default slot that holds the author's `<fieldset>` and its `<legend>`.
  `<line-fieldset>` reads the fieldset and never writes it; it reflects `data-disabled` from the slotted fieldset's
  `matches(':disabled')`, re-read through the §10 SD9 `MutationObserver` on the fieldset's and its ancestors'
  `disabled` attributes, because a fieldset toggle fires no event and calls back only form-associated elements, and a
  non-form-associated host matches neither `:disabled` nor `:enabled` (R9 §4, §2.6). Not form-associated.
- Agent contract, rule C5: the group's role element is the author's slotted `<fieldset>`, which `<line-fieldset>`
  never writes (D19), so the host forwards no `aria-label` or `aria-description`; the group's name is the author's
  `<legend>` or an attribute on the `<fieldset>` itself, and on the agent paths the `nativeControl` naming kind applies
  the node's name and description there (§6.G.3; ARCHITECTURE §17.2 rule C5 `:1638`, §17.3 `:1650`; §11.2 item 39).
- The native fieldset disables every descendant native control and form-associated element, nested fieldsets and the
  first-legend exemption included (R9 §2.3, §2.5). Non-form-associated line components stay enabled, as under any
  native fieldset (R9 §6 Q3; Phase 1 spec §10 SD36 records that IconButton is not form-associated).
- Reset sheet: C7 restates the `fieldset` rule of `reset.fieldset.css` as `::slotted(fieldset)` in its own styles,
  because the published sheet's bare `fieldset {}` and `legend {}` selectors reach nothing slotted. The `legend` rule
  cannot reach a slotted legend, which takes consumer CSS (ARCHITECTURE §14.4 `:1008`, §14.7 `:1211`; R9 §6 Q2).
- Gates: `::slotted(fieldset)` neutralises the fieldset in three engines `[INFERENCE: not probed]`. The §6.F.1 disabled
  assertions pass for a native fieldset inside `<line-fieldset>` on every form control merged before C7: C1 and C2,
  through the slotted control before the host's upgrade and after it, C3, C6's control set (a native `<input>`, a
  native `<select>` and the F1 test
  element) and C8 (plan §7.1; §10 SD47). Each
  form-associated row merged after it (C4, C5, C9–C15) runs the same assertion in its own acceptance, with C7 as its
  Dep for it.
- Gate: Field around `<line-fieldset>` does not throw, reads no validity, and takes `data-error` only from the explicit
  `error` (§6.C.2 C6; §10 SD29), in three engines.
- Gate, in three engines, with Field's writes read on the `<line-fieldset>` host, the element Field writes on (R11 §5
  G10; main session 2026-12-09): a `<line-fieldset>` host with no ARIA attributes carries no `aria-labelledby` and no
  `aria-describedby` inside a Field that holds a label and a hint, which fails a Field that writes reflection on an element without `validity`; a
  second host carrying an author `aria-labelledby="ga"` and `aria-describedby="gd"`, moved out of a Field into
  `document.body`, and in a second run left in a Field that is then removed, keeps both values, which fails a Field
  that writes `null` on elements it did not write to. Both read with `getAttribute` on the host (§6.C.2 C6; R11 §3.5
  `field-null-all`, `field-write-no-validity`).
- Gate, in three engines, run twice, with `<line-fieldset>` defined before `<line-field>` and with `<line-field>`
  defined first: toggling `disabled` on the slotted fieldset, and on an ancestor `<fieldset>`, updates
  `<line-fieldset>`'s `data-disabled`, and Field around it reflects `data-disabled` (§6.C.2 C6; §10 SD9).
- `line` catalog node (§6.C.3; §10 SD28): on both protocol versions, a Fieldset node renders `<line-fieldset>` around a
  surface-created `<fieldset>` and `<legend>`, the node's children sit inside the `<fieldset>` after the `<legend>`, the
  `<fieldset>` carries `form=""`, a bound `disabled` disables the children, and a legend text that contains markup,
  such as `<img src=x onerror=alert(1)>`, renders as text in the `<legend>` and creates no element, in three engines.
- Gate: the group takes its accessible name from the node's `accessibility.label`, which the surface writes on the
  native `<fieldset>`, in the Chromium CDP tree and in Playwright in three engines, and its description from the
  node's `accessibility.description`, written there too, in the Chromium CDP tree (§7.3) `[INFERENCE: the effect on
  the name and the description is unprobed]`.
- Gate: the reflection-read gate of §6.C.1 (§10 SD27).

**C8 Checkbox** (Pre-built, `@zag-js/checkbox` 1.49.0)

- Zag's visually hidden `<input type="checkbox">` is the focus, keyboard and accessible node; `ElementInternals`
  carries the form; the inner input never joins the form (D9; R1 §2.3, probe P5).
- Form: `FormControl`. Checked submits the `value` attribute, `"on"` by default, as a native checkbox does; unchecked
  submits nothing. `checked` is the default (§10 SD2). `indeterminate` is a state (PRD §4.2 `:287`).
- Label: the default slot holds the label text (R3 F14).
- Anchor: the hidden input, its role element (§6.F.1 Validity).
- Safari focus (§10 SD41): in Safari, C8 focuses its hidden input on a pointer click, as Zag's switch does
  (`switch.connect.mjs:69`), and as Radio Group (`radio-group.connect.mjs:132`) and Toggle Group
  (`toggle-group.connect.mjs:92`) do; Zag's checkbox root props lack it (`checkbox.connect.mjs:49-72`; read in this
  review). macOS WebKit does not focus a native radio on click (R1 §3.2 P3), so without it no `focusout` follows
  a mouse toggle and `user-invalid` is never set (§10 SD4) `[INFERENCE: R1 probed a radio, not a checkbox; the SD41
  gate proves it]`.
- Gates: the press tracking binds (`data-active` while pressed) under the later start, in three engines (R1 §2.2,
  probe P5); the label rule of §6.C.1 names the hidden input inside a Field, read at mount and again after keyboard
  focus and a toggle re-spread the hidden input's props (R3 §2.3; `spread-props.mjs:95-99`), a case that lands in whichever of C6 and
  C8 merges second; an author `<label for>` on
  `<line-checkbox>` toggles it and focuses the hidden input, in three engines. R3 F5b toggled a host-role checkbox, not
  Zag's hidden-input anatomy, so this is unprobed (R3 §2.2, §5 item 4).
- Gate: the reflection-read gate of §6.C.1 (§10 SD27).
- Gate (before approval): the focus-visible override of §6.C.1 (§10 SD34).
- Gate (§10 SD41), in the macOS WebKit build (§7.6, the §10 SD41 exception; the test runs only where `process.platform ===
  'darwin'`): toggling an invalid `required` checkbox on and off again with the mouse, so it ends unchecked and
  invalid, then clicking outside, sets `user-invalid`. CI's Linux WebKit focuses a clicked radio (P3), and a button
  and a trigger on mousedown (P17) (R1 §2.12), and Zag's `isSafari()` is false there (`@zag-js/dom-query` `platform.mjs:25-29`), so CI cannot
  show it `[INFERENCE: R1 observed it in the aarch64 container; CI's x86_64 runner ran no probe]`; §7.6 records the
  exception.

**C9 Radio Group** (Pre-built, `@zag-js/radio-group` 1.49.0; family `./radio-group`)

- The group host is form-associated and value-bearing; its commit event is `line-change`, and arrow keys commit
  (ARCHITECTURE §17.2 rule C9; R1 §2.5, probe P8).
- Anchor: the item part the C9 component spec names, the checked radio or else the first (§6.F.1 Validity); the
  §6.C.3 blocked-submission row gates it `[INFERENCE: unprobed for a light-DOM family]`.
- The item shape gate (before approval; D6; ARCHITECTURE §12 `:614`): a radio in an item's own shadow root does not
  join its group, so arrow keys do nothing and two radios stay checked (R1 §2.9, probe P3). The spec proposes an item
  shape and proves in four engine builds that arrow keys move and check, one radio stays checked, and Zag's item
  queries find the items. R1 §2.9 gives the candidate shapes; R8 §2.2 option (a) fixes the entry and tags (§10 SD13).
  A shape that fails returns to Miguel. The same gate shows, in three engines, after start and again after a pick, a
  property write and a reset, that the radios carry `form=""` (through the machine's `form` prop, §6.F.1) and add
  no `FormData` entry beside the host's value, that grouping still works, and that Zag's `trackFormControlState` effect
  (`trackFormControl` on the root) is overridden, its form-reset hook and the R9 §2.8 fieldset defects included,
  because on a light-DOM root the tracking cannot stay inert `[INFERENCE: unprobed, R1 §7]`; if the override does not
  take effect, the row returns to Miguel (§6.F.1; R1 §2.4). In that page-tree shape C9 also overrides the radio
  machine's `dispatchChangeEvent` through `machine.implementations`, as C11 may for Select, because Zag dispatches an
  untrusted, unprefixed, bubbling `click` on a property write or reset (`radio-group.machine.mjs:66-68`, `:156-162`;
  `@zag-js/dom-query` `form.mjs:40-48`), which rule C3 rules out ("every event … its machine's included",
  ARCHITECTURE §17.2 `:1636`); the gate asserts that no untrusted, unprefixed event reaches a listener outside the
  family on a pick, a property write or a reset, in three engines. A trusted native `change`, if the shape lets a user
  gesture reach a page-tree radio, is the browser's, which the component spec documents under rule C3; C11 meets no
  such case, because its hidden `<select>` takes no user gesture `[INFERENCE: from DOM bubbling; not probed]`. If
  `form=""` cannot hold, the row returns to Miguel.
- Gate (before approval): the family does not pass its form `name` to the machine, so the radios group by the machine
  `id` (§6.F.1 Form value); two groups with the same `name` in two forms stay independent, in three engines (HTML radio
  group rule; R6 §2.3 reports only the upstream renderer's document-unique `name`).
- Gate, in three engines: with the family inside a consumer shadow root, arrow keys move and check within the group
  and Zag's item queries find the items, which fails a family that omits `getRootNode`, because Zag then scopes to
  `document` (`@zag-js/core` 1.49.0 `dist/scope.mjs:4`; §6.F.2; main session 2026-12-15).
- Gate (§10 SD37), after start and after interaction, in three engines: no inline style and no `dir` the author did not
  write on the host or any part; an author `id` and an author `dir="auto"` unchanged; toggling `<html dir>` after start
  flips the arrow keys.
- Gate (before approval; §10 SD30): if the item shape this gate picks writes a node into author light DOM, outside the
  four kinds of MANIFESTO Law 5 (`:47`), the row returns to Miguel before approval with the probe result.
- zag#3239: the hidden radio takes `position: fixed` with zero insets, and the component's own focus calls pass
  `preventScroll: true`. On a plain light-DOM radio without Zag, `position: fixed` gave 0 px of scroll in a sticky
  header in four builds where `visuallyHiddenStyle` gave −360 px, and `preventScroll` on Zag's calls would fix `api.focus()`
  but not a real click (R1 §2.7, probes P9 and P10; R1 §5 item 7). Gate: Zag's hidden radio with `position: fixed`, zero
  insets and `preventScroll`, inside a stuck sticky header, with and without `scroll-padding-top: 128px` (R1 §2.7 P9),
  gives 0 px on a real click and on `api.focus()` in four
  builds (before approval; §7.6). The upstream report of the probe is Miguel's (plan §10.1).
- The whole group can be disabled, the orientation can be horizontal, and each item can take slotted content such as a
  swatch (R10 §2.2, §6 Q11).
- Gate: the reflection-read gate of §6.C.1 (§10 SD27).
- Gate (before approval): the focus-visible override of §6.C.1 (§10 SD34).

**C10 Switch** (Pre-built, `@zag-js/switch` 1.49.0)

- As C8, the anchor included. The value is present only while on, as a native checkbox (R10 §2.2).
- Zag 1.49.0 sets no `role="switch"`, so the switch is announced as a checkbox (R1 §2.3, probe P7). The hidden input
  carries `role="switch"`, which ARIA in HTML lists among the roles allowed on `input type=checkbox` `[INFERENCE: no
  note checked it]` (R1 §7 Q6). Gate: the role is `switch` in the Chromium CDP tree and in Playwright's role computation
  in three engines; Playwright reads only the `role` attribute in every engine (R3 §2.4, `:106`).
- Gate: the reflection-read gate of §6.C.1 (§10 SD27).
- Gate (before approval): the focus-visible override of §6.C.1 (§10 SD34).

**C11 Select** (Pre-built, `@zag-js/select` 1.49.0; family `./select`; D2, D14)

- Anatomy: the light-DOM family of §4.2; no native `<select>` participates in the form (ARCHITECTURE §16.2 `:1510`).
  The value reaches the form only through the host (R4 §2.1, §6 Q9). Zag's composed `change` must not reach consumers
  (D10), and the gate decides the mechanism: no unprefixed `change` reaches a listener in the capture phase on `window`
  and `document`, or in either phase on the host, on a pick, a property write or a form reset, in three engines (R1
  §2.5). R1 §5 item 5's `stopPropagation` listener on a shadow root does not apply, because the family is light DOM;
  the mechanisms that pass are not rendering the hidden `<select>` or overriding the machine's `dispatchChangeEvent`
  (`select.machine.mjs:669-679`).
- Anchor: the family's focus target, which the C11 component spec names, such as `line-select-trigger` (§6.C.1;
  §6.F.1 Validity); the §6.C.3 blocked-submission row gates it `[INFERENCE: unprobed for a light-DOM family]`.
- Hidden `<select>` probe (before approval): if the family renders Zag's hidden `<select>`, it sits in the page tree and
  carries `form=""` through the machine's `form` prop (§6.F.1); the probe shows in three engines, after start and again
  after a pick, a property write and a reset, that it adds no `FormData` entry and that Zag's
  `trackFormControlState` effect (`trackFormControl` on the hidden `<select>`, `select.machine.mjs:385-395`) is
  overridden, its form-reset hook and the R9 §2.8 fieldset defects included, because in the page tree its
  `closest('fieldset')` tracking cannot stay inert `[INFERENCE: unprobed, R1 §7]`; if the override does not take
  effect, the row returns to Miguel (§6.F.1; R1 §2.3, §2.4). If `form=""` cannot hold, the row returns to Miguel.
- Gate (before approval; §10 SD30): if the shape the probe picks writes a node into author light DOM, outside the four
  kinds of MANIFESTO Law 5 (`:47`), the row returns to Miguel before approval with the probe result.
- Listbox layer: `line-select-content` carries `popover="manual"` and is shown and hidden from machine state, as Portal
  settled, with no Phase 3 component (R4 §2.3; `docs/specs/0013-portal.md` F1). Placement follows §10 SD14. C11 passes
  no `ids.positioner`, so no element matches Zag's positioner id and the popper finds no element to write on
  (`select.machine.mjs:421-426`, and the dismissable layer's style target, `:403`; `select.dom.mjs:10`) `[INFERENCE: read from source]`. The layer stack still
  writes on the content (`layer-stack.mjs:102`), and §10 SD35 removes those writes.
- Dismissal (§10 SD35): C11 overrides the machine's `trackDismissableElement` effect and handles Escape and outside
  click itself, with the §10 SD15 `focus-outside` remedy. Zag 1.49.0's dismissable layer would otherwise write
  `--layer-index`, `--nested-layer-count`, `data-nested`, `data-has-nested` and `style.pointerEvents` on
  `line-select-content` on every open, and leave the two custom properties after close (`select.machine.mjs:268-272`,
  `:396-405`; `@zag-js/dismissable` 1.49.0 `dismissable-layer.mjs:24-25`, `layer-stack.mjs:135-143`,
  `pointer-event-outside.mjs:9-12`, `:27-32`) `[INFERENCE: read from source; unprobed]`.
- Gate (before approval; §10 SD35), in three engines: the override takes effect; no inline style or `data-*` from the
  layer stack reaches `line-select-content`; Escape and outside click close the listbox; a click on the trigger or the
  clear trigger while the listbox is open is not an outside click and closes it once, as Zag's `exclude` list did
  (`select.machine.mjs:404`); an outside click on a focusable element, or a right-click (`contextmenu`), leaves focus
  there, and any other close returns focus to the trigger, as Zag's `restoreFocus` rule did (`select.machine.mjs:409`,
  `:683-686`); inside a modal `<dialog>`, the C11 cases below still pass. If the machine does not allow the override,
  C11 returns to Miguel.
- Focus outside: the remedy of §10 SD15 closes the listbox on every focus move outside the family, in the document,
  inside a consumer's shadow root and on touch devices, where Zag registers no `focusin` (R4 §2.4, probes P3, P4, P7,
  P8; PRD §1.7 `:174`) `[INFERENCE: R4 ran the remedy only on a shadow-root host (P3, P4, P8), never in the family
  shape; R4 §4 item 5 cites P7, but its §2.4 table runs the remedy only on the shadow-root Select; P7 shows the family
  in a consumer shadow root staying open without it; the C11 focus gate covers it]`. The
  upstream re-report of zag#3088 is Miguel's (plan §10.1).
- Keyboard: §10 SD16.
- Search (D14): Select keeps "with search", and the search field carries combobox semantics (`docs/PRD.md:290`;
  ARCHITECTURE §16.2 `:1510`). `@zag-js/select` 1.49.0 has typeahead and no search; a filter input inside the content
  works mechanically but has no combobox role, no active descendant, and sits inside `role="listbox"` (R4 §2.2, probe
  P6). Gate (before approval): the spec designs the search field with `role="combobox"`, `aria-controls` the listbox,
  `aria-activedescendant` the highlighted item (element reflection where the reference points from a shadow tree into
  an ancestor tree, R4 §2.5 P5), `aria-autocomplete="list"` and `aria-expanded`, within the `./select` family. It proves reflected
  references in the Chromium CDP tree, and in Firefox and WebKit through a getter read-back on a separate page (§7.6);
  attribute references through Playwright's `toHaveAttribute` in three engines (§10 SD31). Any added machine, such as
  `@zag-js/listbox` or `@zag-js/combobox`, enters the per-machine table (R4 §2.8), and C11 applies the §10 SD34 and SD35
  overrides to every Zag machine it runs (`combobox.machine.mjs:355-360`, `:604-610`; `listbox.machine.mjs:124`,
  `:162-163`) `[INFERENCE: read from source]`. In combobox the dismissable effect is `trackDismissableLayer`, which its
  `disableLayer` prop also turns off (`combobox.machine.mjs:607-608`). A design that needs a separate component
  returns to Miguel, because D14 (b) keeps search inside Select. Rule C3, read broadly ("every event … its machine's
  included", ARCHITECTURE §17.2 `:1636`), covers every machine C11 adds: C11 stops each added machine's synthetic
  events from leaving the family (§10 SD42 consequence, main session 2026-12-09). For `@zag-js/listbox` it drops or
  wraps the search input's `onKeyDown` forward, which re-dispatches an untrusted, unprefixed `keydown` that copies the
  trusted event's `bubbles` and `composed` onto the content (`listbox.connect.mjs:146-172`), and drives navigation
  through `send`. Gate, if C11 uses `@zag-js/listbox`: ArrowUp, ArrowDown, Home and End in the search field deliver
  no untrusted, unprefixed event to a capture listener on `document` or `window`, in three engines.
- Added machines' regions and strings (§10 SD42): if C11 adds `@zag-js/combobox`, or any machine with live regions or
  English translations, it overrides `trackLiveRegion`, so any region is created in C11's own shadow root or none is,
  as §10 SD39 does for DateInput (`combobox.machine.mjs:355-360`, `:640-651`); and it routes consumer text through
  `translations` for `triggerLabel`, `clearTriggerLabel`, `resultsCount`, `noResults`, `loading` and
  `highlightedItem`, dropping each English default without a consumer value, as §10 SD38 does
  (`combobox.translations.mjs`). Select's own `clearTriggerLabel` ("Clear value", `select.connect.mjs:8`) takes the
  same treatment if C11 renders a clear trigger `[INFERENCE: read from source]`.
- Gate (§10 SD42), in three engines: no node is appended outside C11's tree, and no Zag English string appears in the
  CDP tree or in the region text. If the machine refuses the override, the row returns to Miguel.
- Showcase needs: item groups, slotted item content, a non-deselectable single selection, `line-change` with
  `detail.value` (R10 §2.2).
- Gates (R4 §4 item 7; the Pixel 7 cases R4 §2.6, P8): click-to-open in CI's Linux WebKit; focus exits from the open listbox, per placement, for the
  focus moves of R4 §2.4 (P4) that can start from it (with the family in the document, to a light-DOM button and into a
  shadow root; with the family inside a shadow root, to another element of that root and out to light DOM); the focus cases
  in the document under the Chromium Pixel 7 descriptor (`maxTouchPoints` 1; R4 §2.6, P8); Escape and outside click
  inside a modal `<dialog>`; flip at the viewport edge and RTL; the form round trip through `ElementInternals`. Mobile
  claims rest on emulation until Miguel sets the real-device policy (plan §10.1).
- Gate (§10 SD14; R4 §6 Q6): a dialog opened with `showModal()` over an open listbox takes focus and the §10 SD15
  `focusout` remedy closes the listbox, in three engines; with the remedy disabled in the test, so the listbox stays
  open, no part of it paints above the dialog, in three engines (R4 §2.3 `[INFERENCE: not probed for Select]`).
- Gate: the reflection-read gate of §6.C.1 (§10 SD27).
- Gate, in C11, because C6 merges in step 3 before it, in three engines: `<line-field>` around a `required` `<line-select>`
  with no value inside form `f`, whose Field shows `data-error` after a trusted click on `f`'s submit button, clears
  it after `f.reset()`, read after a task, because Field treats `<line-select>` as a `FormControl` host and listens
  on the host's form owner, never on a family input (§6.C.2 C6; main session 2026-12-09).
- Gate (before approval): the focus-visible override of §6.C.1 (§10 SD34). Under the override, a mouse move over an
  item highlights it and updates `aria-activedescendant`, in three engines, because Zag's item `onPointerMove` and
  `onPointerLeave` act only when the interaction modality is `"pointer"`, which only the overridden global listeners set
  (`select.connect.mjs:260-268`, `:278-284`; `@zag-js/focus-visible` `dist/index.mjs:43`, `:67-79`, `:151-169`;
  `select.machine.mjs:438`, `:454`) `[INFERENCE: read from source; unprobed]`. Hovering an item partly out of view does
  not scroll the listbox, in three engines, because `scrollToHighlightedItem` skips the scroll only under the
  `"pointer"` modality. The C11 spec picks the mechanism; if it imports `@zag-js/focus-visible`, the package is declared
  at `^1.49.0` (§4.2; §5). If neither route holds, the row returns to Miguel.
- Gate (§10 SD37), after start and after interaction, in three engines: no inline style and no `dir` the author did not
  write on the host or any part; an author `id` and an author `dir="auto"` unchanged; toggling `<html dir>` after start
  flips the arrow keys. Select's root and content props carry no `style`; the hidden `<select>` and the positioner do
  (`select.connect.mjs:361`, `:377`), and C11 renders no positioner (§10 SD14) `[INFERENCE: read from source]`.

**C12 Toggle Group** (Pre-built, `@zag-js/toggle-group` 1.49.0; family `./toggle-group`)

- No native input (R1 §2.9). Form: `FormControl`, a multi-value control under §6.F.1 in both modes.
- Its `string[]` value needs the frontend-tool walker's array kind, which a Phase 1 spec AM adds in the first commit
  of the first row that ships an array prop (§11.2 item 32).
- `required`: HTML has no toggle group, so no native counterpart honours `required`; C12 declares no `valueMissing`,
  and the component spec confirms (§6.C.3).
- Anchor: the item part the C12 component spec names, the focused toggle item or else the first (§6.F.1 Validity);
  the §6.C.3 blocked-submission row gates it `[INFERENCE: unprobed for a light-DOM family]`.
- Gate: the reflection-read gate of §6.C.1 (§10 SD27).
- `deselectable: false` is available, because Zag defaults it to `true` and a theme scheme must not be cleared (R10
  §2.2).
- Gates: the item shape passes R1 probe P11 (roving focus and value with slotted items, scope on the host's tree) in
  four builds before approval, with RTL arrow keys in the family shape; the `line-change` detail shape (`string` or
  `string[]` in single mode) is the spec's, consistent with the G8 adapter (R10 §6 Q11).
- Gate, in three engines: with the family inside a consumer shadow root, arrow keys move focus and toggle items within
  the group, which fails a family that omits `getRootNode`, because Zag then scopes to `document` (`@zag-js/core`
  1.49.0 `dist/scope.mjs:4`; §6.F.2; main session 2026-12-15).
- Gate: WebKit restores the group with zero and with one selected value, each state as a `FormData` (§6.F.1 Restore;
  WebKit `5b391e6` `FormAssociatedCustomElement.cpp:236-303`, `FormController.cpp:351-353`, read from source; R2 §2.4
  infers the opposite for a one-item list).
- Gate (§10 SD37), after start and after interaction, in three engines: no inline style and no `dir` the author did not
  write on the host or any part; an author `id` and an author `dir="auto"` unchanged; toggling `<html dir>` after start
  flips the arrow keys.

**C13 Slider** (Pre-built, `@zag-js/slider` 1.49.0)

- The thumb is the `role="slider"` node. Under the later start the thumb is visible and focusable and arrows step,
  which the default start broke (R1 §2.2, probe P12).
- Anchor: the thumb, its role element (§6.F.1 Validity).
- Events: `line-input` from `onValueChange` during drag and keys, `line-change` from `onValueChangeEnd` (R1 §2.5).
- A value-text template attribute gives `aria-valuetext`, such as "20 percent", from consumer text, as for
  AvatarGroup's `overflow-label` (R10 §2.2; §10 SD10); no function-valued input: rule C1 (`:1634`) lists no function
  kind, and this spec takes the JSON-serialisable alternative.
- Gate (§10 SD10), in three engines: with the value-text template set, the thumb's `aria-valuetext` attribute carries
  the consumer text with the current value, after a key step and after a drag.
- `required`: `<input type="range">` does not honour `required`, so C13 declares no `valueMissing`, and the component
  spec confirms (§6.C.3).
- Gate (before approval; §6.C.1 Hidden machine inputs): if C13 does not render Zag's hidden input, a probe shows in
  three engines that the machine works without it; if it renders it, the input carries no `name` and no `form`.
- Gate: Zag commits the value G8's step rule expects for decimal and fractional steps, within its tolerance; for 0–10
  in 3 steps the stops are 0, 3.333…, 6.666… and 10 (R6 §2.3; §6.G.8).
- Gate: the reflection-read gate of §6.C.1 (§10 SD27).
- Gate (before approval; §10 SD33): under the WebKit iPhone descriptor, a probe records Zag 1.49.0's
  `document.documentElement.style.webkitUserSelect` write during a drag and its restore (`@zag-js/dom-query`
  `text-selection.mjs`, through `trackPointerMove`) `[INFERENCE: read from source; unprobed]`. The probe first records
  `navigator.platform`, `maxTouchPoints` and whether Zag's `isIos()` branch runs. `getPlatform()` reads
  `navigator.userAgentData?.platform ?? navigator.platform`, and `isIos()` is `/^iPhone/` or `/^iPad/` or `/^Mac/` with
  `maxTouchPoints > 1` (`platform.mjs`); R4 §2.6 (P8) found `maxTouchPoints` 0 under that descriptor
  `[INFERENCE: navigator.platform is not emulated]`. If the branch does not run, the row records a method gap, or
  forces the branch with `addInitScript` by overriding the platform string, and says so. The row returns to Miguel
  before approval with the result, as for DateInput's `document.body` case.

**C14 Number Input** (Pre-built, `@zag-js/number-input` 1.49.0)

- Anatomy: the visible `<input type="text" role="spinbutton">` with the machine's `inputmode` and no `pattern`;
  `increment` and `decrement` are parts (ARCHITECTURE §16.2 `:1502`). C14 renders no `scrubber` part (§10 SD36),
  because Zag's `scrubbing` state appends a cursor to `document.body` and writes inline styles on `<body>` and `<html>`
  (`number-input.machine.mjs:125`, `:151`, `:246-252`; `number-input.dom.mjs:33-35`, `:86`) `[INFERENCE: read from
  source]`. A design that needs one returns to Miguel. The input's spread props sit in C14's own shadow root, and C14
  drops their `aria-roledescription`, which Zag 1.49.0 hard-codes as the English "numberfield" with no `translations`
  key (`number-input.connect.mjs:129`) `[INFERENCE: read from source]` (§10 SD38; MANIFESTO Out of Scope `:66`).
- Anchor: the visible `<input>`, its role element (§6.F.1 Validity).
- The `value` attribute is machine-readable (`.` as the decimal separator), and the host formats it for the locale
  before it hands it to the machine, once `[INFERENCE: R1 §2.8; the misparse is observed, the conversion is not]`;
  Zag parses a default with the locale, so `"1234.5"` under `de-DE` reads as 12 345 (R1 §2.8, probe P14; R1 §5 item 8).
  Re-applying the value on every render reformats each keystroke, so the binding applies it once and then passes the
  input's own value back, because `spreadProps` resets a key that leaves a later spread to `""` (R1 §2.8).
- Validity: the `FormControl` layer computes `rangeUnderflow`, `rangeOverflow`, `stepMismatch` and `badInput` (§10 SD3);
  the machine drives stepping (R1 probe P15; ARCHITECTURE §16.2 `:1502`).
- Events: `line-change` from `onValueCommit` and `line-input` from `onValueChange`, each with the machine-readable
  value and each fired only after a user edit, because `onValueChange` also fires on a reformat with no user edit
  (R1 §2.5, probe P14).
- Empty: an empty field submits `""`, because `valueAsNumber` is `NaN` (`number-input.utils.mjs` `parseValue`), as a
  native number input submits an empty string; its `detail.value` is `""`, a JSON-serialisable string (rule C1).
- `formatOptions` is no public input: rule C1 (`:1634`) lists no object kind, and this spec takes the JSON-serialisable
  alternative: the C14 component spec flattens the
  options it supports into string and number attributes, as §10 SD40 did for DateInput (main session 2026-12-14).
- Gates:
  - The `inputmode` the machine sets, confirmed in three engines (ARCHITECTURE §16.2 `:1502`).
  - Out-of-range entry (before approval): the row records what Zag 1.49.0 does to an out-of-range typed value on blur
    and on Enter, in three engines, and when the layer's `rangeUnderflow` and `rangeOverflow` are reachable. No note
    probed it; the date machine silently rewrites an out-of-range value on blur (R5 §2.3), which is why C4 keeps `min`
    and `max` out of its machine. If the number machine clamps or rewrites the value, the row returns to Miguel before
    it chooses a design.
  - Locale default: a `de-DE` host with `value="1234.5"` and the fixture's `minimumFractionDigits` and
    `maximumFractionDigits` of 2, set through those attributes, shows `1.234,50` (R1 P14's setting), submits `1234.5`, and is
    not reformatted on each keystroke, in three engines.
  - Empty, in three engines: an empty `<line-number-input name="n">` submits `n=` at connect and after a clear, and its
    `detail.value` is `""`.
  - Events, in three engines: a `value` write and the reformat it causes fire neither event; typing fires
    `line-input`; a commit fires `line-change` with the machine-readable value.
  - The reflection-read gate of §6.C.1 (§10 SD27).
  - Role description (§10 SD38): the spinbutton has no role description in the Chromium CDP tree.
  - No `pattern` on the input, in three engines (ARCHITECTURE §16.2 `:1502`). Zag 1.49.0 sets its default
    `pattern: "-?[0-9]*(.[0-9]+)?"` (`number-input.machine.mjs:21`) whenever the machine's `formatOptions` prop, built
    from the flattened attributes, is absent
    (`number-input.connect.mjs:117`), so C14 drops the key `[INFERENCE: read from source]`.
  - Steppers (§10 SD10), in three engines: `increment-label` and `decrement-label` name the steppers; without them the
    steppers render pointer-only and `aria-hidden`, and Zag's English "increment value" and "decrease value"
    (`number-input.translations.mjs`; `number-input.connect.mjs:209`, `:248`) reach no element `[INFERENCE: read from
    source]`.

**C15 Editable** (Pre-built, `@zag-js/editable` 1.49.0; ARCHITECTURE §13.6 `:661-666`)

- Internal parts; preview and edit states; Escape reverts; Enter commits the edit and submits no form (§10 SD5).
- Gate, in three engines: Enter in edit mode, inside a `<form>` with a submit button, commits the edit and submits no
  form (§10 SD5).
- Form: `FormControl`; the committed value is the form value.
- Anchor (main session 2026-12-15): the preview while not editing, because Zag hides the input then
  (`editable.connect.mjs:103`) and gives the preview `tabIndex` 0 (`:175`), and the input while editing; the
  component sets validity again whenever the edit state toggles (§6.F.1 Validity) `[INFERENCE: read from source]`.
  Zag's default `activationMode: "focus"` (`editable.machine.mjs:9`) turns focus on the preview into `EDIT` and moves
  focus to the input a frame later (`editable.connect.mjs:184-190`; `editable.machine.mjs:160-161`). C15 keeps the
  activation mode, and the §6.C.3 blocked-submission check reads at a fixed point instead: a `focus` listener on the
  preview records that the blocked submission focused it, and after the next animation frame the input holds focus
  in edit state (main session 2026-12-15).
- Preview: C15 drops the `children` key from the preview props and renders `valueText` as a Lit text binding, because
  Zag sets `children: valueText` (`editable.connect.mjs:29`, `:173`), which `spreadProps` writes as `innerHTML`
  (§6.C.1 Zag `children` props) `[INFERENCE: read from source]`.
- Gate, in three engines: a value with markup, such as `<img src=x onerror=…>`, renders as text and creates no element.
- Strings (§10 SD38): C15 passes consumer text through Zag's `translations` from SD10's `<part>-label` attributes,
  `input-label`, `edit-label`, `submit-label` and `cancel-label` to the `input`, `edit`, `submit` and `cancel` keys, and
  drops from the spread props each `aria-label` whose key has no consumer label, so no English default reaches
  assistive technology. Zag's `mergeWithDefault` ignores an `undefined` override (`@zag-js/utils` `object.mjs:40-48`),
  so an unset key keeps its English default, the focusable preview's `aria-label` included. Zag 1.49.0's defaults are
  "editable input", "edit", "submit" and "cancel" (`editable.connect.mjs:6-11`, read in this review; `:98`, `:171`,
  `:215`, `:241`, `:259`).
- Triggers: the C15 component spec picks the trigger elements; a native `<button>` trigger takes `reset.button.css`, as
  C2's toggle does, and adds `button` to the ARCHITECTURE §14.7 Editable row (`:1206`) through §11.2 item 50.
- Gate (§10 SD38): with no consumer labels, the role elements carry no Zag English string, in the Chromium CDP tree.
- Gate: the reflection-read gate of §6.C.1 (§10 SD27).
- Gate: Tab out of edit mode commits the edit, on desktop in three engines, and under the Pixel 7 descriptor in
  Chromium, the one engine whose emulation sets `maxTouchPoints` 1 (R4 §2.6, probe P8). Zag commits on blur only
  through its interact-outside tracking, which registers no
  `focusin` listener on a touch device (R4 §2.4) `[INFERENCE: Editable's path read from the Zag 1.49.0 source, not
  probed]`. If the gate fails, C15 applies the `focus-outside` helper of §10 SD15, which then serves Select and Editable,
  as SD15 foresees its reuse.

#### 6.C.3 Obligations of every C row

Per-row gate detail is completed and made failable in each component spec (§6.C.3 row 1), against these obligations
(Miguel 2026-12-15).

| Obligation | Source |
|---|---|
| Component spec APPROVED before code, with the Agent contract section filled and a `Pinned sources` row naming the PRD and ARCHITECTURE versions it cites (v0.8.40 and v0.8.32 when this spec is approved) and this spec through its last AM | PRD §8.1–§8.3; PROCESS §3; plan §7.1 |
| Pass the PRD §5.2 8-point checklist; keyboard in the Playwright Browser tier | PRD §5.2; Phase 1 spec §10 SD99 |
| Prove plan §2.3 in the Browser tier in three engines, for the constraints and behaviours the component declares: the value in `FormData` and the request, the default with no interaction and no entry beside the host's (a hidden machine input adds none, §6.C.1), the §10 SD2 value model (while the control is not dirty an attribute change moves the value, after a user edit it does not, and a reset returns to the attribute), reset, constraint validation for its declared constraints (`checkValidity()`, `reportValidity()`, `:invalid` and `:valid`), with `required` (`valueMissing`) wherever the native counterpart honours it (each C block names a control with no such counterpart, such as Slider and Toggle Group, and the component spec confirms), `custom-validity`, the `form` attribute, disabled from the host's own `disabled` and from a native fieldset, restore (C2 asserts none, §6.C.2 C2), and implicit submission for the §10 SD5 controls only. The SD3 message gate, the IME method probe and the `maxlength` item stay F1's (§6.F.1). For C1, C2 and C5, the same through the slotted control before and after upgrade, with rule C4 `custom-validity` and the host's own `disabled` after upgrade only; before upgrade the slotted control's native validity and its own `disabled` stand for them | plan §2.3, §7.1; §6.F.1 Value and default, Form value, Disabled; §6.D.2; §10 SD2, SD44, SD46 |
| Each `FormControl` row forces a fallback flip, as F3 does (R1 probe P6): the value, reset, `disabled` and validity keep working through the fallback template; a blocked submission focuses the fallback's anchor; the new role element carries the name of its `<label for>` outside a Field and, inside `<line-field>`, Field's name and description (the Field case in whichever of the row and C6 merges second); the names through Playwright role and name, the description through the Chromium CDP tree and elsewhere a getter read-back (§7.6); in three engines. In C1, C2 and C5 the author's control stays the role element through fallback, and C2's `type` restore is its lifecycle gate's (§6.C.2 C2) | §6.C.1 Fallback; §6.F.1 Field hooks, Independence from the machine; §6.F.3; R11 §2.4; the Phase 1 precedent (`button.test.ts:459`, `chip.test.ts:408`); main session 2026-12-15 |
| Each `FormControl` row, and C1, C2 and C5 under §10 SD6 and SD46: outside a Field, `<label for>` with the host's `id` and a wrapping `<label>` name the role element and axe does not flag it, in three engines (§10 SD43), the name read at mount and again after keyboard focus and then a value change re-spread the role element's props; for a wrapping label only the name assertion can fail (R3 §2.4, F6); a light-DOM family proves the path its component spec states | §10 SD43; R3 §2.2 (F5, F13), §2.3, §2.4 (the axe `label` rule); `@zag-js/vanilla` 1.49.0 `spread-props.mjs:95-99` |
| Each `FormControl` row, on the part that carries the role for a light-DOM family: a host `aria-label` names its role element (Playwright role and name, three engines); a host `aria-description` describes it (the Chromium CDP tree); a host `aria-label` set after the first render, read after `await host.updateComplete`, outranks a `<label for>`, and removing it gives the label back; each read at mount and again after keyboard focus and then a value change re-spread the role element's props | ARCHITECTURE §17.2 rule C5 `:1638`; §6.F.1 Field hooks; R11 §2.2, §5 G1; R3 §2.3; `spread-props.mjs:95-99`; the Phase 1 precedent (`button.test.ts`, `chip.test.ts`); main session 2026-12-15 |
| Each row with a Zag label part (§6.C.1 Role element and labelling): outside a Field and with no host `aria-label`, its own label part names the role element (Playwright role and name, three engines), read at mount and again after keyboard focus and then a value change re-spread the role element's props | §6.C.1 Role element and labelling; D12; R3 §2.3, §7 Q2; `spread-props.mjs:95-99`; main session 2026-12-15 |
| Each `FormControl` row: a blocked submission focuses the anchor its §6.C.2 block names, in every state the row has (C15: preview and edit), and the host then matches `:state(user-invalid)`, in three engines | §6.F.1 Validity; §10 SD4; R2 §2.1 (anchor table); main session 2026-12-15 |
| Each Field-compatible row, a row whose control has validity (so not C7, §10 SD29), in whichever of it and C6 merges second (C6's gates cover the native controls and the F1 test element): inside `<line-field>`, its role element carries Field's name (Playwright role and name) and description (the Chromium CDP tree; elsewhere a getter read-back, §7.6), read at mount and again after keyboard focus and then a value change re-spread the role element's props; a click on Field's label focuses its focus target; Field reflects `data-required`, `data-disabled` (its own and from an ancestor `<fieldset disabled>`), `data-filled`, `data-readonly` where the control supports `readonly`, and `data-focused` while focus is in the control; Field shows `data-error` after a blocked submission and clears it after a reset, read after a task; a `user-invalid` control made valid by a `custom-validity` or constraint-attribute change with no user event clears Field's `data-error` on its `line-validity-change` alone; in three engines | §6.C.2 C6; §6.F.1 Field hooks, Events; §6.C.1 `delegatesFocus` rule; R3 §2.3, §2.6; `spread-props.mjs:95-99`; plan §2.2; ARCHITECTURE §9 `:506`, `:511`; main session 2026-12-15 |
| Each value-bearing row: a user edit fires `line-input` and its commit `line-change`, each with a typed `detail.value`; a property write, an attribute write and a reset fire neither; no unprefixed `input` or `change` the component dispatches reaches a listener on the host or `document`; when `custom-validity` or a declared constraint attribute changes with no user event, the host fires `line-validity-change` with `detail.valid` and `detail.message`; in three engines | §6.F.1 Events; §10 SD7; plan §2.2; ARCHITECTURE §9 `:511`, §17.2 rules C3 (`:1636`) and C9 (`:1642`); main session 2026-12-15 |
| Each interactive row: the host carries `data-focus-visible` after keyboard focus on its focus target and not after a mouse click on it, in three engines; C8–C11 do so under their §10 SD34 override | ARCHITECTURE §14.9 `:1296`; §6.C.1 Focus visibility; main session 2026-12-15 |
| Each row that declares `valueMissing`: while `required`, its role element, or each segment or item its component spec names, reports `required: true` in the Chromium CDP tree, through a native `required` or an `aria-required` its role allows, as C4's segments do | §6.C.2 C4 (R5 §2.2, §3.8); WAI-ARIA `aria-required`; main session 2026-12-15 |
| Each row proves, in three engines, the RTL and touch behaviour that §6.C.1 *RTL, touch and pointer* requires of it, for whatever the notes' probes do not cover, before its claim holds | §6.C.1 RTL, touch and pointer; R1 §2.11, §2.12; main session 2026-12-15 |
| Each machine row: with no consumer string attribute set, no fixed English string of its machine, one not drawn from locale data (D7), reaches the role elements in the Chromium CDP tree or any live-region text | MANIFESTO Out of Scope `:66`; §6.C.1 Internal parts; §10 SD10, SD38, SD40, SD42; main session 2026-12-15 |
| Each machine row: its controller starts with `start: 'first-update'`, and its props pass `id` and `getRootNode` returning its scope root, asserted in the unit tier on the options and props the component passes; on the host's first `updateComplete`, every part carries its final `id` and `role`, in three engines | §6.F.2 Contract; R1 §2.2; `@zag-js/core` 1.49.0 `dist/scope.mjs:4`; main session 2026-12-15 |
| Each light-DOM family (C9, C11, C12): two instances with no author ids in one document each drive only their own parts: keyboard and click on the second change only its own value and focus; its `aria-controls` and `aria-activedescendant` (C11) or its roving `tabindex` (C9, C12) point at its own parts; every generated id appears once in the root; in three engines | §6.F.2 Contract (an `id` unique in the root); `@zag-js/core` 1.49.0 `dist/scope.mjs:8`; `select.dom.mjs:2-4`; `toggle-group.dom.mjs:4-5`; main session 2026-12-15 |
| Each single-line control: its frame's default block size, padding and font size equal Button's defaults in computed style, in three engines | §10 SD11; §6.C.1 Size; main session 2026-12-15 |
| Each row with a pointer-activated part whose render can change on focus, such as C2's toggle, C3's `clear` part, C11's trigger, C14's steppers and C15's triggers: a mouse click activates it in CI's Linux WebKit, where focus on mousedown triggers the render | §6.C.1 Re-render under the pointer; R4 §2.7; R1 §2.12 (P17); coherence review round 53 |
| A descriptor or doc states an agent-facing claim about layout, sizing or behaviour only after a three-engine probe | plan §5.3 (lesson 2) |
| Stories titled `Components/Forms — Essential/<Name>`, autodocs from the shipped manifest, and committed Chromium baselines for every story | plan §2.5; component spec template; Phase 1 spec §10 SD98 |
| Zero axe violations in three engines, with the Firefox skip of §7.6 for Field-related rows and the §10 SD27 page split | PRD §5.2; plan §5.3; D32; §10 SD27 |
| CEM JSDoc complete, `@fires` with a typed `detail` | ARCHITECTURE §17.2 rules C3, C7 |
| Descriptor in the same PR, exposed or `agentExposed: false` with a reason, and one for every family part tag (§6.C.0); the surface render fixture and the surface axe test extended on both protocol versions | plan §2.4, §7.2; §6.G.2; ARCHITECTURE §17.3 `:1659-1660` |
| C1, C2 and C5: `security-reviewer` joins Verify for the row's descriptor, which extends PROCESS §5 `:140` to these rows; C2's review is §10 SD20's and runs before C2 merges, and an attribute the native-control map needs beyond the §10 SD45 allowlist joins that row's review; C1's and C2's reviews apply the G3 `pattern` criterion (§6.G.3) | §10 SD20, SD45; PROCESS §5 `:140`; Phase 1 spec AM-081 |
| A form-associated row, and C7 for its native fieldset, asserts on both protocol versions that its `line` catalog node's form participant, the host or its native control, carries `form=""` and adds no field, value or blocking validity to a host `<form>`, in three engines | plan §7.2; §10 SD17, SD28; §6.G.4 |
| The row's subpath joins `SUBPATHS` in `packages/line-components/__tests__/cdn.e2e.ts` (today `['.', 'button', 'icon']`, `:42`), and the CDN page asserts its tags define on both the jsDelivr and the unpkg path | plan §7.1; Phase 1 spec §7.7 |
| A form-associated row merged after C7 runs the §6.F.1 disabled assertions for a native fieldset inside `<line-fieldset>`; C7's acceptance covers the rows merged before it | plan §2.3, §7.1; §6.C.2 C7 |
| htmx Tests row filled; harness run for each value-bearing or compound row, path (a) for each form participant | plan §7.1; PRD Appendix A |
| Row in `docs/COMPETITIVE-COMPONENT-ANALYSIS.md` §4.2 | plan §7.1 |
| Size row in the report; a pre-built row also in the per-machine table (§7.4) | plan §2.6, §7.1; D21 |
| `EXPECTED_TAGS` row; machine dependency at `^1.49.0` (an infra-supervisor edit) | §4.2; D23 |
| Import no other component; compose through slots | MANIFESTO Law 4; Phase 1 spec §10 SD4 |
| Machine rows measure the host update rate | Phase 1 spec §10 SD18 |
| Changeset entry, `minor` or `patch` under PROCESS §6; the first `minor` for `line-components` carries the SD76 widening (§7.1) | PROCESS §6; Phase 1 spec §10 SD76 |

### 6.G Stream G — Agent-driven UI (`@websublime/line-genui`)

Owner of every G row: webcomponents-supervisor (plan §4.0). File classes follow §4.0; the pin and the peer ranges are
infra-supervisor edits. Every G row goes through security review, because agent values can reach a host page
(plan §8; this extends PROCESS §5 `:140`, which lists no agent-value trigger).

#### 6.G.1 G1 — `@a2ui/web_core` 0.18.0

- The row targets 0.18.0, the npm `latest` on 2026-12-16, by Miguel's decision of that day (§12 AM-001; R6 round 2
  §2.1). Before any code, the row lands AM-001 and then a Phase 1 spec AM, AM-129, that moves §10 SD6 from exactly
  `0.14.0` to exactly `0.18.0`. 0.14.0's v1.0 is pre-final and cannot serve final v1.0 (R6 §2.5, P1). Phase 1 spec
  SD6 reads in full: "Exactly `0.14.0`; a newer version only through an AM after the R1 and R2 probes run again", where
  R1 and R2 are the Phase 1 research notes `docs/research/01-research-a2ui-web-core.md` and
  `docs/research/01-research-projection-technique.md`. The AM keeps that condition.
- AM-001 settles the five items of R6 §4 item 12 for 0.18.0, and the row proves each:
  1. Each rejected message raises exactly one `line-a2ui-error`. 0.15.0 and later report every processing error and
     then rethrow it (R6 §2.6 class 1; R6 round 2 §2.2). The session pairs `MessageProcessorOptions.errorHandler` with
     one subscription to `MessageProcessor.model.onError`, without `reportErrorsOnly` (Miguel, 2026-12-16, refining
     AM-001 decisions 1 and 2):
     - it emits each processing error from the wire message the `errorHandler` receives, whose `code` and `path` are
       what `web_core` would send an agent;
     - it recognises the `onError` copy of the same processing error and drops it;
     - it emits an error raised while nodes resolve, which reaches only `onError`, from that subscription;
     - the `catch` in `Session.#apply` emits nothing and only keeps the applied count.

     The group model re-emits every surface error and also hears the errors of a surface that does not exist
     (`@a2ui/web_core` 0.18.0 `src/state/surface-group-model.js:66-67`, `src/processing/message-processor.js:505-532`).
     The `onError` payload carries no `path`; only the `errorHandler` and `outboundListener` copies hold it (`:505-520`;
     `src/processing/message-error-mapper.js:213-229`; R6 round 2 §2.2 erratum). Every path that keeps the `catch`
     emitting, drops the subscription or sets `reportErrorsOnly` loses errors or miscounts applied messages (R6 round 2
     §2.2, §5 item 1). The 14 tests of class 1 pass.
  2. A component's own `catalogId` no longer routes on a v0.9 surface, so the Storybook Alert fixture and the tests use
     one catalog per surface (R6 §2.6 class 2; `@a2ui/web_core` 0.18.0 `src/processing/message-processor.js:1034-1036`).
  3. The session reads the data model per protocol version, because `getRendererDataModel()` throws once surfaces mix
     versions, a `v0.9` and a `v0.9.1` surface included (R6 §2.6, P5; R6 round 2 §2.3, P5). It reads through
     `Session.dataModel(fallbackSurfaceId, version)`, which canonicalises `version` to `v0.9.1` or `1.0` and calls
     `getRendererDataModel(version)`. `web_core` reads `v0.9` and `v0.9.1` as one family and echoes its argument
     verbatim as `version`, so the session passes the canonical one (R6 round 2 §2.3, shape (i)).
  4. The v0.9 basic catalog registers `V09_SPEC_FUNCTIONS`, the specification's 14 functions, not `BASIC_FUNCTIONS`'
     25 (R6 §2.6; R6 round 2 §2.4, P6).
  5. The exact-pin assertion (`packages/line-genui/__tests__/a2ui-session.test.ts:54-58`) reads 0.18.0.
- `line-a2ui-error` carries the `code` of the wire message `web_core` hands the `errorHandler`, and its `path` for
  `VALIDATION_FAILED`, exactly as `web_core` would send them to an agent. A validation rejection carries
  `VALIDATION_FAILED` with `web_core`'s own JSON Pointer `path`, such as `/components/0/variant`, in place of
  `VALIDATION_ERROR`. The session computes no path, so Phase 1 spec SD55's rejection of a surface-computed path stands.
  `RECURSION_LIMIT_EXCEEDED` and `CATALOG_NOT_FOUND` replace the 0.14.0 thrown codes `RECURSION_ERROR` and
  `CATALOG_ERROR` (R6 round 2 §2.2, P2, P3; `@a2ui/web_core` 0.18.0 `src/processing/message-error-mapper.js:148-169`,
  `:213-229`). An error raised while nodes resolve carries the code of its `onError` payload, such as
  `UNKNOWN_COMPONENT_TYPE` or `EXPRESSION_ERROR`. Phase 1 spec AM-129 restates Phase 1 spec `:1486`, `:1497` and
  `:1498` to match.
- Gate (Miguel, 2026-12-16): the row's first code commit carries a probe that proves the pairing reliable on the ten
  R6 round 2 P2 cases, with one `line-a2ui-error` for each, no case lost and the `process()` count of R6 round 2's
  (b′) column unchanged. The resolution-time expression error keeps the two reports `web_core` itself makes, which
  AM-001 accepts (next bullet; R6 round 2 P4). If the probe fails, the row returns to Miguel.
- When a node first resolves, `web_core`'s `NodeResolver` reports an expression error in it twice, on 0.14.0 and on
  0.18.0, so the surface raises two `line-a2ui-error`s for it (R6 round 2 §2.2, P4, §5 item 4). AM-001 accepts this as
  upstream behaviour and records it. No message is rejected, so item 1 does not cover it.
- The row adapts `packages/line-genui/src/a2ui/limits.ts` so its candidate model matches what 0.18.0 leaves (R6 round 2
  §2.6, P9, §4 item 5, §5 item 3):
  - a v0.9 `updateDataModel` that writes `null` keeps the key, as 0.18.0 does for a pre-1.0 surface
    (`src/processing/message-processor.js:1350-1352`), so each kept entry counts toward `max-data-model-size`;
  - a v0.9 component's own `catalogId` is ignored, and the walk resolves the component in its surface's catalog, as
    0.18.0 does below 1.0 (`:1034-1036`).
- AM-001 records 0.18.0 behaviour that later rows inherit as upstream behaviour (R6 round 2 §2.5, §2.6, P7, P9, §4
  item 6):
  - `checks` pass only when a result's `valid` is `true` (`src/resolution/generic-binder.js:1024`), which G5 and G7
    read through `isValid`;
  - a basic numeric function reads numeric strings, and an invalid one, such as `"abc"`, renders empty with no
    `line-a2ui-error` (G8);
  - nested function calls are bounded only by the payload depth of 50, because 0.17.0 removed the limit of five.
- The nested `openUrl` test of class 3 asserts the validation rejection instead (R6 §2.6 class 3; `@a2ui/web_core`
  0.18.0 `src/validation/payload-validator.js:622`).
- Acceptance: `bun test packages/line-genui` passes with 0.18.0; the row re-runs R6 P8's measurement (`Bun.build` and
  `zlib` level 9, not the repo build or GNU gzip) on its merge commit and records the deltas beside R6's +8,000 B
  gzipped (R6 §2.6, §3 P8) and beside R6 round 2's +2,005 B over 0.16.1 and +9,998 B over 0.14.0 on the surface entry
  (R6 round 2 §2.8, P8).
- Acceptance, for items 1 and 2 and the codes: each rejected message raises exactly one `line-a2ui-error`, from the
  `errorHandler`'s wire message, with its wire `code` and, for `VALIDATION_FAILED`, its `path`; the `onError` copy of
  that error raises none; `process()` still counts the message as not applied; no error kind R6 round 2 P2 measured is
  lost, unknown component types, errors of a surface that does not exist, errors raised while nodes resolve and
  post-apply function errors included; the Storybook Alert fixture and the tests use one catalog per v0.9 surface.
- Acceptance, for items 3 and 4: in one session with `v0.9` and `v0.9.1` surfaces that send `sendDataModel`,
  `dataModel(…, version)` returns the v0.9 family's model and raises no `line-a2ui-error` (R6 round 2 §2.3, P5); the
  v0.9 basic catalog's function names equal the 14 of `V09_SPEC_FUNCTIONS`. The v1.0 part of this acceptance is G2's
  (§6.G.2), because the session rejects `"1.0"` envelopes until G2 (R6 round 2 §5 item 6).
- Acceptance, for `limits.ts`: a v0.9 `null` write keeps its key in the candidate model and counts toward
  `max-data-model-size`, and a v0.9 component's own `catalogId` does not route the walk, as 0.18.0 does.
- Acceptance: AM-129 records a re-run of each Phase 1 R1 and R2 probe against 0.18.0, which keeps Phase 1 SD6's
  condition (`docs/context/01-z34.md`, main-session default); a probe not re-run blocks the AM. R6 round 2 §2.9 is
  that re-run, P12 for R1 §2.4.2 and §3 and P13 for R2 §3. R2 §2.8's VoiceOver pass is a manual check outside R2 §3,
  and AM-129 records that it was not re-run.

#### 6.G.2 G2 — The v1.0 catalogs and the session (D25)

- Each descriptor declares its props once, and its Zod schema per protocol version derives from that declaration on
  the `@a2ui/web_core/v0_9` or `@a2ui/web_core/v1_0` common types (ARCHITECTURE §17.3 `:1656`; R6 §2.5, P1 setup for
  the exports, P3 for the `@path` rejection).
- The v1.0 `line` catalog takes its own id and file (§10 SD24). Its emitted JSON validates (Ajv 2020) against
  `@a2ui/web_core` 0.18.0 `src/v1_0/schemas/catalog_definition.json` with `common_types.json` registered, as R6 P3
  did, and run-time validation MUST accept `@path`; R6 §2.5 P3 found
  today's v0.9-based schemas reject it. Gate: a v1.0 node bound with `{"@path": …}` binds and writes back; a v1.0 node
  with a v0.9 `{path: …}` validates under the 0.18.0 v1_0 common types but does not bind, and the row records what it
  renders (`@a2ui/web_core` 0.18.0 `src/v1_0/schema/common-types.js:27-35`, `src/resolution/data-context.js:410-420`;
  R6 round 2 §2.10)
  `[INFERENCE: read from source; R6 §3 P1's {path} wording is ambiguous; the source shows that v1.0 binds only @path]`.
- The v1.0 basic implementation registers under `https://a2ui.org/specification/v1_0/catalogs/basic/catalog.json`
  beside the v0_9 id (ARCHITECTURE §17.3 `:1665`). A session still advertises a basic id only on consumer opt-in,
  because basic coverage stays incomplete (Tabs, Modal and Card are later phases; Phase 1 spec §10 SD44). It registers
  the v1.0 specification's set, the 14 functions of `V10_SPEC_FUNCTION_APIS` (`@a2ui/web_core` 0.18.0
  `src/catalogs/basic/v1/functions/basic_functions_api.js:266`, exported from `./catalogs/basic/v1`), not the 15 of
  `BASIC_FUNCTIONS`, which adds `@index` (R6 §4 item 12; R6 round 2 §2.10, P6, §5 item 5; §12 AM-001), and a test
  asserts that its function names equal that list.
- One session serves both protocol versions. It accepts `"version": "1.0"` envelopes beside v0.9 ones, answers each
  surface in its own version, and reads the data model per version (D25; R6 §2.5, §2.6).
- The row lands a Phase 1 spec AM for Phase 1 spec §10 SD43 (the basic ids), SD45 (the versions advertised, accepted
  and emitted), SD51 (only v0.9 envelopes accepted) and SD55 (`UNSUPPORTED_MESSAGE` for an element that is not a v0.9
  envelope) in its first commit (§11.2).
- Acceptance (main session 2026-12-15): Phase 1 spec AM-065's Bun and esbuild probes re-run on `@a2ui/web_core/v1_0`
  at 0.18.0, because its barrel re-exports `A2uiLitElement` from `../universal/index.js`, which imports `lit`
  (`src/v1_0/index.js:33`, `src/universal/a2ui-lit-element.js:22`), and the package has no `./v1_0/schema` export. The
  row passes when the bundle holds zero Lit bytes and importing `./catalog` defines no element; otherwise it returns
  to Miguel (ARCHITECTURE §17.4 `:1711`, which marks the v1_0 bundler drop `[INFERENCE]`; §11.2 item 3).
- Gate: the v1.0 `line-a2ui-action` and `line-a2ui-error` payloads match `@a2ui/web_core` 0.18.0 `src/v1_0/schemas/renderer_to_agent.json` for the action and
  error messages `[INFERENCE: R6 probed the catalogs, checks and envelopes, not the v1.0 action message]`.
- Acceptance: a v1.0 `createSurface` renders Phase 1 types on the v1.0 `line` and basic ids; a v0.9.1 surface keeps
  working in the same session; the drift and coverage tests of Phase 1 spec §6.G.5 pass for both versions; a v1.0
  `line` node bound with `{"@path": …}` validates and renders.
- Acceptance (moved from §6.G.1 by §12 AM-001): in one session with `v0.9`, `v0.9.1` and `1.0` surfaces that send
  `sendDataModel`, `dataModel(…, version)` returns each family's model, the v0.9 family's for `v0.9` and `v0.9.1` and
  the v1.0 surface's for `1.0`, and raises no `line-a2ui-error` (R6 round 2 §2.3, P5).

#### 6.G.3 G3 — Live write-back and value adapters (D24)

- The descriptor binding map gains a live-event member: `line-input` for a value-bearing component that emits it. The member is absent for Button, IconButton and Chip, whose press is the commit and which fire no `line-input` (`packages/line-genui/src/catalog/descriptors/button.ts:40`, `icon-button.ts:40`, `chip.ts:28`; `packages/line-components/src/button/button.ts:199`, `chip/chip.ts:167`), so the drift test passes them. The surface writes
  the value back through the node's `WritableBinding` on the live event and on the rule C9 commit event; rule C9 is unchanged
  (ARCHITECTURE §17.3 `:1651`; R6 §2.1, §4 item 4).
- A literal value is a read-only binding, and the surface writes nothing back for it (R6 §2.1).
- The basic map carries one value adapter per form type (§10 SD19): CheckBox, boolean ↔ `checked`; TextField, every
  variant, string ↔ `value`, with `number` writing C14's machine-readable string, `""` when empty; Slider, number ↔
  `value`; DateTimeInput, the §10 SD25 strings; ChoicePicker, the §6.G.8 table. `web_core` stores whatever it is given,
  so an adapter error corrupts the model silently, and a raw write breaks CheckBox and ChoicePicker `[INFERENCE: R6
  §2.1; P1 shows only that `web_core` stores what it is given]`.
- The descriptor gains the native-control map (ARCHITECTURE §17.3 `:1650`; §10 SD28), a `nativeControl` field beside
  `slots` and `bindings` (`packages/line-genui/src/catalog/descriptor.ts:211-215`). It holds the native element's tag
  (`input`, `textarea` or `fieldset`), the slot it enters (`''` for the default slot), the props bound to that element,
  the attributes fixed on it, and for Fieldset the prop that gives the `<legend>` its text, which the surface writes as
  text content, never as markup (ARCHITECTURE §17.4 `:1705`). The fixed attributes hold
  only PasswordInput's `type="password"` and at most one `autocomplete` token the C2 security review sets (§10 SD20, SD45,
  SD46). For Fieldset the node's child list goes inside the native
  `<fieldset>`, after its `<legend>`, not into the host, so the fieldset groups and disables the children (R9 §2.3), and
  the surface writes the node's `accessibility.label` and `accessibility.description` on that `<fieldset>`, which the surface creates, so it is not
  author DOM (ARCHITECTURE §17.3 `:1650`, §17.4 `:1701`). The Fieldset descriptor routes the name there through a new
  `HostNaming` kind, `nativeControl`, which sets `accessibility.label` and `.description` on the native element in place
  of the host (`packages/line-genui/src/catalog/descriptor.ts:170-174`). Every descriptor other than Input,
  PasswordInput, Textarea and Fieldset leaves the map absent.
  The Fieldset tool keeps `accessibilityLabel` and `accessibilityDescription`, and the controlled tier applies them to the native `<fieldset>` through
  the same kind; the walker's `takesAccessibility` gains the `nativeControl` case
  (`packages/line-genui/src/catalog/tools.ts:145-153`; Phase 1 spec §6.G.3; §11.2 item 21).
- The app, not line, renders a frontend-tool call (Phase 1 spec §6.G.3), so the G3 tool docs state that a parameter
  of `line_input`, `line_password_input` or `line_textarea` that the native-control map binds, and the `disabled`,
  `<legend>` text, `accessibilityLabel` and `accessibilityDescription` of `line_fieldset`, go on the native element the app creates in the host's slot, not on the host,
  and that the app writes the map's fixed attributes on that element at creation: `type="password"` and the
  `autocomplete` token the C2 security review sets, if any (§10 SD45, SD46; §11.2 item 21).
- The surface creates that element with the host, writes its fixed attributes and its bound props, and slots it before
  it appends the host, so the host upgrades with its control in place `[INFERENCE: the order is unprobed]`; G4 adds
  `form=""` at creation. The surface writes the fixed attributes once, at creation, and never again, so a surface
  update never undoes the `type` C2's toggle writes (§10 SD45, SD46).
- Schema rule: a prop bound through the native-control map is an ordinary prop of the descriptor's schema, declared
  once (§6.G.2). The drift test checks it against a fixed list of the native element's attributes and properties, as
  it checks a native action event (Phase 1 spec AM-067, AM-070), because the manifest does not list them.
- Allowlist (§10 SD45, SD46): the map binds only the native attributes and properties Input, PasswordInput, Textarea
  and Fieldset need, `value` always as the IDL property, which a dirty control still shows (HTML; `<textarea>` has no
  `value` attribute). On `<input>` these are `value`, `placeholder`, `required`, `minlength`, `maxlength`, `disabled`,
  and `pattern` only if the C1 descriptor keeps it; on PasswordInput's `<input type="password">`, the same list, with
  `pattern` only if the C2 descriptor keeps it and `value` only as the C2 security review decides; on `<textarea>`,
  `value`, `placeholder`, `required`, `minlength`, `maxlength`, `rows` and `disabled`; on `<fieldset>`, `disabled`
  and the `<legend>` text. It never binds `type`, `name`, `autocomplete`, `form`, which the surface sets to `""`
  (§6.G.4), or any `on*` handler, as Phase 1 spec AM-081 dropped `type`, `name` and `value` from the agent Button.
  PasswordInput's descriptor fixes `type="password"`, and any `autocomplete` token the C2 security review sets, in the
  fixed attributes, and binds neither (§10 SD20, SD45, SD46). An attribute a component spec needs beyond
  the list joins it through that row's security review (§6.C.3).
- `pattern` (main session 2026-12-15): the surface writes an agent-bound `pattern` only when `analyzeRegex(pattern)`
  returns `ok` (`@a2ui/web_core` 0.18.0 `src/common/regex_subset.js:726`, which applies the 256-code-point cap
  `MAX_REGEX_PATTERN_CODE_POINTS` (`:17`), the subset parse (`parseRegexSubset`, `:523`) and then
  `checkRegexSafety` (`:707`)), imported from the package's root entry (`src/index.js:33`), not from the Lit-loading
  `v1_0` barrel (ARCHITECTURE §17.4 `:1711`) `[INFERENCE: the root entry's freedom from lit is checked by an
  import-graph grep, not by a bundle]`, and otherwise drops it, because the engine compiles a bound `pattern` and
  runs it on every value change, which a hostile agent could use to stall the page (ARCHITECTURE §17.4 `:1707`)
  `[INFERENCE: no note probed catastrophic backtracking through pattern]`. The C1 and C2 security reviews apply this
  criterion (§6.C.3). Gate, in three engines: an agent `pattern` that fails `checkRegexSafety`, one longer than 256
  code points, and one the subset parser rejects are not written on the surface-created `<input>`; a safe one is.
- Gate (§10 SD45): a fixture descriptor whose map binds an attribute outside the list, with `type`, `name`,
  `autocomplete`, `form` and an `on*` name each tried, fails the drift and schema test; a fixed `type="password"` or
  `autocomplete` token passes it, and a fixed attribute of any other name fails it, as does a fixed `type` whose value
  is not `"password"` or any fixed attribute on a descriptor other than PasswordInput's, which the test recognises by
  its tag, `line-password-input`. The bound-prop allowlist check runs against a fixed list, not the manifest, as
  ARCHITECTURE §17.3 places it (`:1658`), and the fixed-attribute check enforces `:1650`; neither looks up the manifest
  element, so G3's fixture passes before C2's descriptor exists.
- Acceptance, on a fixture descriptor on both protocol versions: its `nativeControl` creates an `<input>`, an
  `<input>` with a fixed `type="password"`, a `<textarea>`, and a `<fieldset>` with its `<legend>`; each lands in the
  host's slot; the fixed `type` is in place before the host is appended, and a `type` written after creation survives
  a surface update; the `<fieldset>` holds the node's children after its `<legend>`, and a bound `disabled` disables
  them; a bound value on the `<input>` and the `<textarea>` writes back on `line-input` and `line-change`. Write-back
  applies to Input and Textarea, and to PasswordInput when the C2 security review lets `value` bind (§10 SD20, SD28).
  The `form=""` check is G4's (§6.G.4), and C1, C2, C5 and C7 prove their real `line` catalog nodes (§6.C.3).

#### 6.G.4 G4 — The surface form rule (§10 SD17)

- The surface sets `form=""` on every form participant it creates, when it creates it and before it appends it: every
  form-associated line element, Button included, and every native form control it creates, from either catalog
  (§10 SD17, SD28). The rule covers a control a basic-map row creates, such as TextField's `<input>` or ChoicePicker's
  `<fieldset>`, a control a `line` catalog descriptor's native-control map creates (§6.G.3), and every later one
  (R6 §2.4, §4 item 1; Phase 1 spec AM-081).
- `form=""` is the native `form` attribute, so every surface-created control keeps its native form contract and the
  rule adds no bespoke form integration (MANIFESTO Law 7 `:51`; R6 §5 item 8).
- With no form owner, a host `<form>` gets no agent field, no agent value, no blocked submission from a failed agent
  check, and no reset of agent controls. The control keeps its own validity (`willValidate`, `:invalid`,
  `validationMessage`) (R6 §2.4, probe P6). Implicit submission then has no form to submit `[INFERENCE: R6 §2.4 marks
  it open; P6 never pressed Enter; the G7 and G8 Enter tests prove it]`.
- A host `<fieldset disabled>` still disables agent controls, and host CSS such as `form :invalid` still matches them;
  both are accepted and documented (R6 §2.4).
- Agent data leaves only through the A2UI data model and actions (R6 §2.1).
- G4 lands the rule and proves it on what exists when it merges: the agent Button and the G3 fixture descriptor, whose
  native-control map creates an `<input>`, a `<textarea>` and a `<fieldset>` (§6.G.3). Gate: `form=""` on each fixture
  control leaves it with no form owner in three engines `[INFERENCE: R6 probed form-associated custom elements; the
  HTML form-owner rule is the same]`.
- Acceptance: a surface inside a host `<form>` adds no field, no value and no blocking validity to it from the agent
  Button or the fixture, in three engines. Each later form type proves the same in the row that creates it: every
  `line` catalog node in its C row (§6.C.3), TextField `shortText` and `obscured` and CheckBox in G7, and ChoicePicker,
  Slider, DateTimeInput and TextField `longText` and `number` in G8.

#### 6.G.5 G5 — The agent Button and its checks (D27)

- The surface sets `disabled` on an agent `<line-button>` while its node's `isValid` is false, on both protocol
  versions, as A2UI requires (R6 §2.2; P6 shows today's Button ignores it); a v1.0 `warning` or `info` result leaves `isValid` true (R6 §2.2, P1; `info`
  `[INFERENCE: from the generic-binder source]`).
- Acceptance, on both protocol versions in three engines: a Button carrying a failing `required` check renders
  disabled and enables when the check passes; on v1.0, a Button whose only failing check has `severity: "warning"`
  stays enabled (R6 §2.2, P1).

#### 6.G.6 G6 — v1.0 Text headings (D28)

- On v1.0, a Text whose text starts with one to five `#` and a space renders as `<h1>`–`<h5>` with the rest as its
  plain text, without a Markdown renderer. Any other text is plain text. When the consumer sets `markdownRenderer`,
  the renderer receives the text as on v0.9 (ARCHITECTURE §17.3 `:1673`, §17.4 `:1705`; R6 §2.5).
- Acceptance, on v1.0 in three engines: a Text whose text is `#`, `##`, `###`, `####` or `#####` followed by a space
  and words renders `<h1>`–`<h5>` holding the words as plain text; `###### x`, `#a` and plain text render as plain
  text; with `markdownRenderer` set, the renderer receives the raw text, `#` included; on v0.9 the same texts render as
  before G6 (D28; R6 §2.5).

#### 6.G.7 G7 — TextField and CheckBox on both versions (D26)

- The surface wraps each form type in `<line-field>`, so rule C4's error slot exists; Field labels each type except
  CheckBox, which its slotted text names (ARCHITECTURE §17.3 `:1691`).
- TextField: `shortText` → `<line-input>` with a surface-created `<input>`; `obscured` → `<line-password-input>` with
  a surface-created `<input type="password">` (§10 SD46) (ARCHITECTURE §17.3 `:1680`; R6 §2.3). `longText` and
  `number` map in G8, which runs after C5 and C14 (§6.G.8); until then each takes the unmapped path, an inert
  placeholder and `line-a2ui-error` (ARCHITECTURE §17.3 `:1669`). v1.0
  `placeholder` maps to the native placeholder. v0.9.1 `validationRegexp` follows §10 SD20.
- `obscured`: the `autocomplete` token, autofill into agent password fields and passwords in `sendDataModel` follow
  the outcome of C2's security review, which runs before C2 merges; G7 applies it (§10 SD20, SD45; R6 §6 Q8).
- CheckBox → `<line-checkbox>`. Its A2UI `label` is the checkbox's slotted text, and the Field label slot stays empty,
  so the name is not announced twice. Gate: the name in the Chromium CDP tree and in Playwright in three engines, and
  the Field description in the Chromium CDP tree only, because Playwright does not compute reflected descriptions
  (R3 F14, §2.4; §7.3).
- Checks reach the control through rule C4 (§10 SD18). The control is invalid from the first render when a check fails,
  and Field shows the error after interaction through the control's `user-invalid` state (D13; §10 SD4). This departs
  from the upstream reference renderer, which shows errors at once, and the guide documents it (R6 §2.2).
- A form type with neither a visible `label` nor an accessible name renders a placeholder and raises
  `line-a2ui-error` with `MISSING_ACCESSIBLE_NAME`, as Phase 1 named components do (Phase 1 spec §10 SD82, SD55; R6
  §6 Q9).
- Agent text: the surface writes a form type's `label`, its check messages, a ChoicePicker `label` in the `<legend>`
  and each option label as text content, never as markup, because agent strings are untrusted (ARCHITECTURE §17.4
  `:1705`; Phase 1 spec `:2254`; `packages/line-genui/src/a2ui/projection.ts:167`); G8 applies the same rule to its
  types.
- Acceptance, on both protocol versions in three engines: each type renders in a Field, a bound Text updates on each keystroke, a bound
  value writes back on `line-input` where the descriptor names it (§6.G.3), and on `line-change`, through the row's adapter for TextField and CheckBox (for
  `obscured`, as the C2 security review decides; §10 SD20, SD45), a
  failing check sets the control invalid and fills the Field error slot, and the surface axe test passes, with the
  Firefox axe scan skipped until P4 (§7.6; D32).
- Acceptance, in three engines: a `label` and a check message that contain markup, such as
  `<img src=x onerror=alert(1)>`, render as text and create no element.
- Acceptance (§10 SD41), in the macOS WebKit build (§7.6, the §10 SD41 exception; only where `process.platform === 'darwin'`): a
  CheckBox whose check fails while unchecked, toggled on and off with the mouse and then left by a click outside, has
  `user-invalid`, and the Field shows the error.
- Acceptance, the surface form rule for these types (§6.G.4), in three engines: `form=""` on the surface-created
  `<input>` leaves it with no form owner `[INFERENCE: R6 probed form-associated custom elements]`; a surface inside a
  host `<form>` adds no field, value or blocking validity from TextField or CheckBox. The host `<form>` for the Enter
  steps holds one enabled native submit button and a `submit` listener that records each submission: Enter in the
  `<input form="">` of a surface-created `<line-input>` and in a surface-created `<line-password-input>` submits
  nothing; a control case, the same `<line-input>` built with no `form=""` on its `<input>`, submits once.

#### 6.G.8 G8 — ChoicePicker, Slider, DateTimeInput and TextField `longText` and `number`

- ChoicePicker (O7 (a), D14, D19; R6 §2.3 matrix):

| `variant` × `displayStyle` | Target | Adapter |
|---|---|---|
| `mutuallyExclusive` × `checkbox` (defaults) | `<line-radio-group>` | `[v]` ↔ `v` |
| `multipleSelection` × `checkbox` | `<line-fieldset>` around a surface-created `<fieldset>` and `<legend>` that carries the ChoicePicker `label`, holding one `<line-checkbox>` per option (§10 SD29) | the list composed from the checked boxes |
| `mutuallyExclusive` × `chips` | `<line-toggle-group>`, single, `deselectable: false` | `[v]` ↔ the group value |
| `multipleSelection` × `chips` | `<line-toggle-group>`, multiple | `string[]` |
| `mutuallyExclusive`, `filterable: true` | `<line-select>` with its search (D14) | `[v]` ↔ `v` |
| `multipleSelection`, `filterable: true` | the non-filterable target of its `displayStyle`, without a filter, until the Phase 4 Combobox (`docs/ARCHITECTURE.md:1687`) | as that target |

- ChoicePicker `multipleSelection` × `checkbox` (§10 SD29): the ChoicePicker `label` goes into the surface-created
  `<legend>`, and the Field label slot stays empty, as for CheckBox (ARCHITECTURE §17.3 `:1691`). The checks' error
  reaches the Field's explicit `error`, which is presentation only (§10 SD8), and `custom-validity`, the first check
  message (§10 SD18), goes to the first `<line-checkbox>`, so that checkbox is `:invalid` and its `validationMessage`
  is that message. No submission is blocked and focus does not move, because the checkboxes have no form owner
  (§10 SD17) and the agent Button is disabled while checks fail (§6.G.5).
- Field around `<line-fieldset>` (§10 SD29, Miguel 2026-12-02): the surface sets `ariaDescribedByElements` on the native
  `<fieldset>` it creates. The list holds the Field's hint element, and its error element only while the Field shows
  the error, as C6 does for a control (§6.C.2 C6; ARCHITECTURE §9 `:513`; R3 §2.3, F15). It sets the Field's `error`
  after the first interaction with any checkbox in the group, a `line-change` on any of them or a `focusout` that
  leaves the group, as for the other agent types (D13). The native `change` stays in each checkbox's shadow root, so
  the surface listens for `line-change` (R1 §2.5; R2 §2.2; R3 §2.5; rule C3). The first checkbox's `user-invalid` is
  not the trigger, because only it carries `custom-validity` (SD4). Field writes no reflection property on the
  `<line-fieldset>` host (§6.C.2 C6).
- Slider: v1.0 `steps` gives `step = (max − min) / steps`; without `steps`, v0.9.1 included, `step` is 1
  `[INFERENCE: the upstream reference sets no step, so a native range takes its default of 1; R6 did not probe it]`
  (R6 §2.3, §4 item 8). The k-th stop the data model receives is
  `min + k·(max − min)/steps`, clamped to `max`, compared within 1e-9 × (max − min), so 0–10 in 3 steps writes
  multiples of 3.333…; C13 proves that Zag commits it (R6 §2.3; §6.C.2 C13).
- DateTimeInput (R5 §2.6; D18; §10 SD21). The surface reads `date = enableDate ?? !enableTime` and
  `time = enableTime ?? false`, as the reference renderer does (R5 §2.6):

| `date`, `time` | Target | Value written |
|---|---|---|
| `true`, `false` (`enableDate` only, both absent, or `enableDate` absent with `enableTime: false`) | `<line-date-input>`, day granularity | `YYYY-MM-DD` |
| `true`, `true` | `<line-date-input>`, minute granularity | `YYYY-MM-DDTHH:MM` |
| `false`, `true` (`enableTime` only) | `<line-date-input>` in its time-only mode | `HH:MM`, no date |
| `false`, `false` (both explicitly `false`, or `enableDate: false` with `enableTime` absent) | §10 SD21 | none |

- The value strings are the HTML normalized strings of §6.F.1 (§10 SD25), which are reduced-precision ISO 8601; `min`
  and `max` arrive as ISO date, time or date-time strings. Time zones are not kept, because the machine's values carry
  none (R5 §2.5, §2.6 `[INFERENCE: the probed values were CalendarDate and CalendarDateTime]`). The read path follows
  the reference renderer (R6 `:109`; `@a2ui/web_core` 0.18.0 `src/universal/basic_catalog/components/DateTimeInput.js:30-76`): for `value`, `min` and `max`, the surface takes the date part and `HH:MM`, and
  drops seconds and any `Z` or offset without shifting the time `[INFERENCE: whether an offset should shift the time is
  open]`.
- ARCHITECTURE §17.3 records the A2UI guide's native-picker advice as a documented departure (`:1684`).
- TextField `longText` → `<line-textarea>` with a surface-created `<textarea>`, and `number` → `<line-number-input>`
  (ARCHITECTURE §17.3 `:1680`; R6 §2.3). G8 runs after C5 and C14 (§6.0).
- Gate (§10 SD21): `web_core` 0.18.0 tells an absent `enableDate` or `enableTime` from an explicit `false` on the node,
  so both flags explicitly `false` render the Field with its label and no control, and both absent render a date field.
- Acceptance, on both protocol versions in three engines:
  - a ChoicePicker `label` and an option label that contain markup render as text, in the `<legend>` and in the
    option, and create no element (§6.G.7 Agent text);
  - each row of the two matrices above, Slider with and without `steps`, and TextField `longText` and `number` render
    their target in a Field;
  - a bound value writes back on `line-input` where the descriptor names it (§6.G.3), and on `line-change`, through the row's
    adapter;
  - a DateTimeInput with `enableDate` and `enableTime` both `true`, bound to `2026-03-01T14:30:00Z`, and to
    `2026-03-01T14:30:00+02:00`, has the value `2026-03-01T14:30` (segments 2026, 03, 01, 14, 30), and
    after a user edit that changes a segment and restores it, writes back `2026-03-01T14:30`;
  - a failing check sets the control invalid and fills the Field error slot; for the `multipleSelection` × `checkbox`
    row, the `<legend>` names the group, the first `<line-checkbox>` matches `:invalid` and its `validationMessage` is
    the first check message (§10 SD29);
  - for that row, the Chromium CDP tree shows the Field's hint as the native `<fieldset>`'s description, with no error
    in it before any interaction and the error after a `line-change` on a checkbox other than the first; with Playwright,
    the Field's `error` stays empty until then and shows after it, and also after a `focusout` that leaves the group;
    the `<line-fieldset>` host carries no name or description from the Field in the CDP tree, because Field writes no
    reflection property on it (§10 SD29, SD31);
  - a surface inside a host `<form>` adds no field, value or blocking validity from these types, and `form=""` on the
    surface-created `<textarea>` and `<fieldset>` leaves each with no form owner `[INFERENCE: R6 probed form-associated
    custom elements]`;
  - Enter, in a host `<form>` that holds one enabled native submit button and a `submit` listener, in the role
    element of a surface-created `<line-number-input>` and in a segment of a surface-created `<line-date-input>`,
    submits nothing, because each has `form=""` and so no form owner (§10 SD5; §6.F.1 Implicit submission); a control
    case, the same element created with no `form=""`, submits once through the layer's emulation;
  - a Slider with `min` 0, `max` 10, `steps` 3 and a bound start value of 5, moved from `Home` with `ArrowRight` to
    `End`, writes 0, 3.333…, 6.666… and 10 to the data model, each within 1e-9 × (max − min) of
    `min + k·(max − min)/steps`, and never a value
    above `max`;
  - the surface axe test passes, with the Firefox axe scan skipped until P4 (§7.6; D32).

#### 6.G.9 G9 — Preview exit

- At the phase exit `@websublime/line-genui/a2ui` and `@websublime/line-icons/a2ui` leave preview (PRD §7.4 `:977`,
  `:988`). The row updates the package READMEs, the JSDoc and the Storybook agent guide. The PRD, ARCHITECTURE and
  MANIFESTO statements change in a main-session revision (§11.2).
- Acceptance: the `line-genui` and `line-icons` READMEs, the JSDoc of `./a2ui` and of the `A2uiIcon*` types, and the
  Storybook agent guide carry no preview notice (PRD §7.4 `:988`; §9.2).
- From then on the renderer and the icon map follow the PRD §7.1 breaking-changes policy (ARCHITECTURE §17.7
  `:1741-1743`).

### 6.P Stream P — Platform and release

Owner of every P row: infra-supervisor (plan §4.0); test files are webcomponents-supervisor edits (§4.0).

#### 6.P.1 P1 — The per-machine size table (D21)

- `scripts/report-size.mjs` keeps its component rows under Phase 1 SD21 (component alone; Lit, `line-core` and Zag
  external) and adds a per-machine table: the nine Phase 2 machines of §4.2 and the Phase 1 two, `@zag-js/presence`
  and `@zag-js/toggle` (`packages/line-components/package.json:113-114`), each with its marginal
  gzip weight over the report's "Zag core + vanilla" row and its esbuild code-split chunk (R8 §2.3, §2.4; R8 §6 item 5).
- The marginal uses R8's aliased entry, `export { machine as machine_<m>, connect as connect_<m> } from
  '@zag-js/<m>'` with `-` in `<m>` replaced by `_` (R8 §2.3), and the split build takes one entry for the baseline
  plus one per machine, Phase 1 and Phase 2, each importing `VanillaMachine` and its machine (R8 §2.4), because the
  aliased entry moves the gzip marginals by 4–10 B for the four machines R8's review gate re-ran (R8 §2.3)
  `[INFERENCE: for the split entry set]`.
- DateInput's row in the table also shows the share of `@internationalized/date` (R8 §2.5).
- The baseline row keeps `export *` from `@zag-js/core` and `@zag-js/vanilla`, and its comment at
  `scripts/report-size.mjs:15` stops citing the named-import row of Phase 1 research R9 §2.4
  (`docs/research/01-research-packaging.md`) (R8 §2.6, §6 item 7).
- 1 KB is 1,000 B, and CI's GNU gzip is the reference (PRD §1.6 `:157`; R8 §2.6, §6 item 6).
- The report gates nothing (PRD §1.6). Acceptance: the CI log prints the table for every machine merged so far.

#### 6.P.2 P2 — folded into C4 (main session 2026-12-14)

- No row. C4 declares `@internationalized/date` at `^3.12.4` in its own PR (§6.C.2 C4), so `line-components`'
  `dependencies` never names a package no `dist/` file imports (Phase 1 spec §4.2 `:314`). D22's content stands: the
  same version, the one R5 and R8 measured, because `@zag-js/date-input` declares it only as an unbounded peer (R8
  §2.5, §6 item 8). Consequence on D22 (main session 2026-12-14, round 44): the declaration moves from a step-1 row to
  C4; the numbering of P3–P6 stays.

#### 6.P.3 P3 — The derived CDN import map

- The unpkg import map in `packages/line-components/__tests__/cdn.e2e.ts` and in the docs derives from the bare-import
  closure of each package's `dist`, instead of growing by hand with each row (R8 §2.7, §6 item 11; plan §5.3 lesson
  1). P3 derives the count as well; R8 §2.7's derived count includes `@zag-js/password-input` and
  `@zag-js/auto-resize`, which `line-components` does not depend on (§4.2; §10 SD32) `[INFERENCE: not run on a CDN]`.
- Acceptance: `cdn.e2e.ts` comes from the derived closure, the derived list holds no package outside the bare-import
  closure of `line-components`' `dist` (so neither `@zag-js/password-input` nor `@zag-js/auto-resize`), and
  `cdn.e2e.ts` passes in `cdn-check.yml`. The Getting Started import map takes the derived closure in row D3, which
  waits on Phase 1 row D5 (§6.D.3).

#### 6.P.4 P4 — Playwright 1.66 (D32)

- `blocked` until a stable Playwright ships Firefox build 1575 or later, expected as 1.66 `[INFERENCE]` (R3 §2.8). The row moves
  `playwright` and its browsers and checks `@axe-core/playwright` against it. It also moves the `line-testing`
  `playwright` peer to the root range and lands the Phase 1 spec AM of §11.2 item 44 in its first commit.
- Acceptance: P4 rebuilds R3 probe 3.8, whose files R3 deleted, which first crashes Firefox build 1572 (Playwright
  1.65.1), and adds the plain `aria-labelledby` (IDREF) case from
  the upstream reports R3 §2.8 cites. The probe passes in Firefox on the new build for a main-world read then a role
  locator, for axe and `getByRole` in both orders, and for the IDREF case. Only then does the same PR lift the Firefox
  axe skip of §7.6, the §10 SD27 page split and the §7.6 main-world-read rule (R3 §2.8 `[INFERENCE]`).
- P4 is no dependency of P5 or Z1. If Playwright 1.66 has not shipped at the phase exit, the row carries forward to
  Phase 3, as Phase 1 carried `00-Z29` (plan §1.2), and the §7.6 skip and the §10 SD27 page split stay until it lands.

#### 6.P.5 P5 — Phase-exit minors

- **Deps:** every other Phase 2 row except P4 and Z1, the rows the exit sweep files included. P5's ledger row stays
  `blocked` until the main session has run the exit sweep and the sweep's rows are `done`, as Phase 1 row P13's did
  (Phase 1 spec §6.P.13; §6.Z.1).
- A `minor` changeset for each package still at `0.2.x` with no pending `minor`, so every package ends Phase 2 in
  `0.3.x`, as Phase 1 row P13 did (plan §2.6; §7.1).

#### 6.P.6 P6 — The Firefox engine tree (§10 SD31)

- **Deps:** C6 (step 4).
- Tries R3 §5 item 7's Firefox route, WebDriver plus the accessibility service through geckodriver, on Phase 2 pages
  with a reflected name, a reflected description and C6's hidden-error removal `[INFERENCE: unproven in this repo]`.
- If the route reads them, the row adopts it as a gate of §7.3 through an `AM-nnn`; if not, it records the attempt and
  the gap stays. No C, G, D or S row waits on P6; P5 and Z1 do (§6.0).
- Acceptance: the PR records the result for each of the three cases.

### 6.D Stream D — Documentation

Owner of every D row: webcomponents-supervisor (plan §4.0).

#### 6.D.1 Row D1 — The `Patterns` section and the floating label

- A Storybook `Patterns` section with a floating-label story and its full CSS, built on Field's `data-focused` and
  `data-filled` (PRD §5.1 `docs/PRD.md:512-520`; ARCHITECTURE §9 `:517`). Deps C1, C6.

#### 6.D.2 Row D2 — The forms guide

- **Deps:** C1, C5, C6, C7, C11 and G7 (§6.0, step 6).

One MDX page under `apps/storybook/stories/`, as Phase 1 placed its guides (Phase 1 spec §10 SD70). It covers:

- native participation through `ElementInternals`, and the slotted native control of Input, PasswordInput and Textarea
  (§10 SD6, SD46), which works before upgrade and without JavaScript;
- that `disabled` and `custom-validity` on an Input, PasswordInput or Textarea host take effect only after upgrade, so
  a form that must work without JavaScript puts `disabled` on the native control itself (MANIFESTO Law 8 `:53`;
  §10 SD44; rule C4);
- a native `<select>` in `<line-field>` as Select's no-JavaScript and OS-picker path (MANIFESTO Law 8);
- validity, `custom-validity` and the `user-invalid` state, with the warning that from page load Firefox matches
  `:user-invalid` on an invalid form-associated `line-*` host and `:user-valid` on a valid one, while Chromium and
  WebKit never match them on a host; Input, PasswordInput and Textarea hosts stay valid, and their slotted control
  carries the native state (R2 §2.2, §6 Q1; plan §4.5);
- a warning that a `:not(:defined)` rule must not hide a form control's slotted fallback, which stays undefined without
  JavaScript for the whole session (R7 §2.3, §7 Q5);
- Field, labelling and label activation (§6.C.2 C6), with the named `generic` host an author `<label for>` leaves in
  Chromium and Firefox (R3 F13);
- label association: outside a Field, every `FormControl` control's role element takes its name from a `<label for>`
  on its host or a wrapping `<label>` (§10 SD43; SD6 and SD46 for the slotted controls; Button stays out), at the cost of a
  named `generic` host in Chromium, and in Firefox for `<label for>` (R3 F5, F6, F13) `[INFERENCE: until a screen-reader
  pass]`; a `<label for>` that must work without JavaScript targets the slotted `<input>`'s own `id`, because the
  undefined host is not labelable (MANIFESTO Law 8 `:53`; R7 §2.1, not form-associated; HTML labelable elements);
- implicit submission (§10 SD5), and the asymmetry that native rules never count a line control as a blocking field;
- password managers as best effort, with PasswordInput's author `<input type="password">` in light DOM, which the
  engine never saves or restores, and its visibility toggle returning `type` to `password` on submit and `pagehide`
  (§10 SD46);
- SSR under §10 SD22: load `lit-element-hydrate-support` first, shim `CSSStyleSheet`, and the Astro, Next.js and Nuxt
  findings as documentation, never as adapters (R7 §2.5, §2.6, §7 Q9, Q10; MANIFESTO Out of Scope `:63`);
- the agent path: the surface form rule, checks to rule C4, and the shown-after-interaction departure (§6.G).

#### 6.D.3 Row D3 — Getting Started

- **Deps:** Phase 1 row D5, P3 and every C row (step 5), so the page lists all 15 form components (§6.0) and takes
  P3's derived import map (§6.P.3).
- The form components on the Getting Started page, with the rule to keep every `@zag-js/*` package on one version
  (D23; R8 §2.4). Phase 1 row D5 settles how its CDN snippets stay current (plan §4.5); the page's import map then
  comes from P3's derived closure (§6.P.3).

### 6.S Stream S — The Theming showcase (D31)

#### 6.S.1 S1 — `/theming/`

- **Owner:** webcomponents-supervisor; the route's build wiring is infra-supervisor's (§4.0). **Deps:** C9, C10, C11,
  C12, C13 (plan §6). One row, as the Phase 1 landing page was (Phase 1 spec §6.S.1; D31).
- **Changes (infra-supervisor):** `apps/site/package.json` gains the devDependencies `@websublime/line-utils` and
  `@websublime/line-schemas` for the build-time contrast table, which uses `line-utils/contrast` and
  `contrastFor(hue, mode)` over `PER_HUE_CONTRAST` and `PER_HUE_CONTRAST_DARK` (row 01-Z30;
  `packages/line-schemas/src/contrast-table.ts:51`, `:63`, `:76`), with `bun.lock` (R10 §2.6 (b); §4.0; §5).
- **Scope.** R10 §2.6 option (a), a minimal theme browser, with the contrast readout of option (b), on its own route
  `/theming/` (PRD §5.3 `docs/PRD.md:588`; D31).
- **Controls** (R10 §2.2):

| Axis | Control | Form name |
|---|---|---|
| Accent: 31 hues, grouped by auto-pair gray, a swatch per item. The indigo item is the Select's default value, so with no pick the scope carries `data-accent="indigo"` and `FormData` and the URL carry `accent=indigo`; without the attribute the scope would fall back to the page's accent (R10 §2.3, §3.2). R10 §2.2 lists 32 options, "indigo (default)" plus the 31 hues; this spec folds the default into the indigo item | `<line-select>` | `accent` |
| Gray: 6 hues, a swatch per item, disabled as a group while auto-pair is on | `<line-radio-group>` | `gray` |
| Gray auto-pair on or off | `<line-switch>` | `auto` |
| Colour scheme: System, Light, Dark | `<line-toggle-group>`, single, `deselectable: false` | `scheme` |
| Shadow strength, 0–100 %, live while dragging | `<line-slider>` | `shadow` |

- **Mechanics.**
  - The panel is a `<form method="get">`, so the URL is each control's own `FormData` (R10 §2.2, §2.3).
  - The preview is a scoped `<section data-accent data-gray>` that holds Phase 1 components covering every role. The
    controls sit outside it, so they stay readable under any choice (R10 §2.3).
  - Site CSS redeclares `--line-focus-ring-color` and `--line-focus-ring` on the scope, because the ring, gradient,
    highlight and SVG tokens resolve on `html` (R10 §2.3, probe 3.2; probe 3.3 for the redeclaration; PRD §9.4 `:1372`).
  - The readout shows the computed contrast of each role pair from a build-time table on `line-utils` contrast (R10
    §2.6 (b)).
  - The auto-pair source follows §10 SD23; the test compares against a scope with the expected `data-gray` in the same
    engine, because macOS WebKit reports a P3 slate (R10 §3.2). An unknown hue never reaches an attribute (R10 §2.3).
  - CSS delivery and a first-paint script are the implementer's, recorded in the PR, as Phase 1 SD73 left them
    (R10 §6 Q7, Q8).
- **Acceptance** (R10 §2.5):
  - `apps/site/__tests__/theming.e2e.ts` asserts every `line-*` tag on the route is `:defined` in three engines.
  - The test drives each control by keyboard and asserts the effect on the scope: the attribute, a resolved role token,
    `color-scheme` and the shadow knob. Until P4, Firefox axe runs on a page with no ARIA computation, and the keyboard
    and role assertions run on a second page (§10 SD27; §7.6).
  - A shared URL sets the controls and the preview, and `FormData` matches the URL.
  - axe passes in three engines in light and dark on the default theme, and in Chromium on each accent with its
    auto-pair gray in both modes, with no exclusion. Row 01-Z30 brought the label pair to 4.5:1 on all 62 hue × mode
    pairs (plan §2.8). The preview paints no `-text-low` text on `gray-1` or `gray-2`, because R10 §2.5 measured
    `--line-accent-text-low` below 4.5:1 on `gray-1` and `gray-2` for some hues, and the success and warning
    `-text-low` tokens below it on `gray-2` in every light combination (R10 §2.5). The site's own
    `--line-accent-text-low` uses (the link `apps/site/src/styles/site.css:66`, the wordmark accent `:121` and the
    spinner `:351`) go to ledger
    row 01-Z35. R10 §2.5 also measured the `--line-accent-8` focus ring below 3:1 on `gray-1` in 196 of 372
    combinations, which axe does not test; that is the ring gap plan §5.7 tracks (`:605`), which row 01-Z31 closed with
    `--line-accent-11` and a build gate (plan §8 `:684`; D30), and the preview recomposes that ring on its scope
    (Mechanics). The showcase adds no visual baselines; Phase 1 SD98's Roles coverage stands (R10 §4, §6 Q12).
  - A green `deploy-site.yml` run on the merge commit, and the live route at `line-ui.websublime.com` (PRD §7.4 `:989`).

### 6.Z Stream Z — Repo-wide

#### 6.Z.1 Z1 — Phase exit and retrospective

- **Owner:** main session. **Deps:** every other Phase 2 row except P4 (§6.P.4), and P5's phase-exit Version PR merged.
- The main session runs the exit sweep before the last rows land; each finding becomes a row (Phase 1 spec §6.Z.2).
  The retrospective records the sweep's date and the ledger rows it filed.
- A §9 criterion that the exit evidence finds not to hold becomes a new ledger row that joins Z1's Deps, and Z1 lands
  only after that row is `done`; the row is not a P5 dependency, because P5 has landed. When the row changes a
  published package, its changeset is a `patch`, and Z1 lands only after the Version PR that releases it merges with
  its release-time records; the remote slice for that criterion then runs again against the released version (Phase 1
  spec §6.Z.2 Contract).
- Z1 revisits the controller start default of D8 for the Phase 1 components and records the outcome (ARCHITECTURE §6
  `:389`).
- Z1 lands the preview-exit revision of the PRD, ARCHITECTURE and MANIFESTO (§11.2) if G9 has not.
- Z1 evidences every §9 criterion, ticks §9 and plan §7, adds the PRD §7.4 status line, and writes
  `docs/retrospective/02-phase-02-retro.md` with a hand-off to Phase 3 that names the SD76 widening duty for `^0.4.0`
  (Phase 1 spec §6.Z.2, §7.2, AM-030) and, while P4 is open, P4 with the Firefox axe skip of §7.6 and the §10 SD27 page
  split it keeps.

---

## 7. Cross-Cutting Concerns

### 7.1 Versioning and changesets

| Package | Version today | Phase 2 changeset | Version at phase exit | Source |
|---|---|---|---|---|
| `line-tokens` | 0.2.1 | `minor` at P5 unless an earlier row adds one, then `patch` once that `minor` has shipped (PROCESS §6) | 0.3.x | plan §2.6, §7.4 |
| `line-colors` | 0.2.1 | as `line-tokens` | 0.3.x | plan §7.4 |
| `line-schemas` | 0.2.1 | as `line-tokens` | 0.3.x | plan §7.4 |
| `line-themes` | 0.2.1 | as `line-tokens` | 0.3.x | plan §7.4 |
| `line-utils` | 0.2.1 | as `line-tokens` | 0.3.x | plan §7.4 |
| `line-core` | 0.2.4 | `minor` at the first of F1 and F2 to merge, then `patch` once that `minor` has shipped (PROCESS §6) | 0.3.x | §6.F.1, §6.F.2 |
| `line-components` | 0.2.9 | `minor` at the first C row to merge, then `patch` once that `minor` has shipped (PROCESS §6) | 0.3.x | §6.C |
| `line-icons` | 0.2.2 | `minor` at P5 unless an earlier row adds one | 0.3.x | §6.P.5 |
| `line-genui` | 0.2.0 | `minor` at the first G row that adds capability, expected G2, then `patch` once that `minor` has shipped (PROCESS §6) | 0.3.x | §6.G |

- Versions today are the `version` fields in `packages/*/package.json`. The `patch` changesets of rows 01-Z30 and
  01-Z31 shipped in "Version Packages (#383)", and `.changeset/` holds no pending bump.
- A package's first Phase 2 `minor` releases it as `0.3.0` in whichever Version PR carries it. Once that Version PR has
  merged, the package's later Phase 2 changesets use `patch`, even for new capability (PROCESS §6; plan §2.7). The
  implementer picks the bump against `main` as it stands when the PR opens.
- The SD76 widening. The first PR that adds a `minor` changeset for `line-components` or `line-icons` widens both
  `line-genui` peers to `workspace:^0.1.0 || ^0.2.0 || ^0.3.0` on `main`, before `changeset version` builds the Version
  PR (Phase 1 spec §7.2, §10 SD76; `packages/line-genui/package.json:37-40`). Under Changesets 3 a missed widening gives
  `line-genui` a `patch` whose peers read `workspace:^0.3.0` and drop the `0.2` peers (Phase 1 spec AM-119). The
  `checks.yml` step `Peer ranges (SD76)` fails a PR that misses it (Phase 1 spec §7.2, row 01-Z14). The `devDependencies`
  follow Changesets.
- Miguel checks that no Version PR of Phase 2 takes a package past `0.3.x` (plan §2.6; PROCESS §6).
- Every Version PR carries its release-time records and passes the required `release-records` status, citing runs on
  its base sha of `snapshot-deploy.yml`, `cdn-check.yml` and `visual-off-pairs.yml` (Phase 1 spec §7.2, AM-114;
  PROCESS §6).
- Phase 1 row D5 lands before Miguel merges the first Phase 2 Version PR (its first release) (plan §1.2).

### 7.2 Custom Elements Manifest

- The Phase 1 content rules carry over unchanged: `@fires` mandatory, tests filtering on `privacy`, `static` and
  `inheritedFrom`, the inherited static `formAssociated`, ARIA in the descriptor, `schemaVersion` as emitted, and no
  analyser plugin (Phase 1 spec §7.3, §10 SD61).
- A `FormControl` component inherits `formAssociated` through `FormAssociated`, so the drift tests read it as Phase 1
  does (Phase 1 spec SD61). Input, Textarea and PasswordInput follow §10 SD6 (PasswordInput under §10 SD46).
- Each family tag gets its own declaration, looked up by tag (Phase 1 spec §7.3).
- Gate (the first of C3 and C8 to merge; §10 SD47): the manifest lists the members and the
  `@fires line-validity-change` that the component inherits from the mixin, and the drift test reads them
  `[INFERENCE: inheritance of mixin events in the analyser is not probed]`. F1 adds no `FormControl` subclass under the
  analyser's globs (`packages/line-components/custom-elements-manifest.config.mjs:6`), so it has nothing to check.

### 7.3 axe tier and accessibility assertions

- The Phase 1 axe tier carries over: Playwright with `@axe-core/playwright` 4.14.1, the WCAG 2.0 and 2.1 A and AA tags,
  zero violations as a failing check, on every story of every component and on the surface stories (Phase 1 spec §7.4,
  §10 SD78, SD79), with the Firefox axe scan skipped for the Field-related rows, G7 and G8 included, until P4 (§7.6;
  D32).
- Zero violations do not prove a name. axe ignores roles set only through `ElementInternals` and gives a false negative
  on a wrapping `<label>` around a custom element (R3 §2.4).
- Names and descriptions are asserted under §10 SD31. Every name a Phase 2 control gets through element reflection is
  asserted in the Browser tier, through the Chromium CDP accessibility tree (`Accessibility.getPartialAXTree`) and
  through Playwright's role and name computation in three engines, which honours `ariaLabelledByElements` from 1.65
  (R3 §2.4, §5 item 7).
- Descriptions set by reflection are asserted in Chromium only, through CDP; Playwright does not compute them, and
  no method tried observed a WebKit description (R3 §2.4).
- Firefox and WebKit divergence that only an engine tree shows (R3 F4, F15u, F10) is a recorded gap in each component
  spec (§10 SD31). Row P6 tries the Firefox route of R3 §5 item 7, WebDriver plus the accessibility service, and adopts
  it if it works (§6.P.6); the private WebKit inspector path stays Miguel's decision (plan §10.1).
- A role set only through internals keeps the Phase 1 rule: a CDP tree assertion plus an `INTERNALS` read-back in three
  engines (Phase 1 spec §10 SD39). §6.C.1 keeps roles on native elements wherever they can sit.

### 7.4 Size measurement

- Component rows: Phase 1 SD21, unchanged. The component alone, with Lit, `line-core` and Zag external, measured with
  esbuild and `gzip -9 -n` on the packed tarball (Phase 1 spec §7.6).
- The per-machine table of P1: each machine's marginal over the report's Zag baseline row and its code-split chunk, with the entry shape and split entry set §6.P.1 fixes
  (D21). For scale, R8 measured these marginals over that row (R8 §2.3) and the split chunks (R8 §2.4), in bytes of
  Apple gzip. Over whole bundles GNU gzip differed by −109 to +30 B (R8 §2.6), and R8 §3.4 gives the GNU marginals,
  12–63 B below the table for these nine machines:

| Machine | Marginal (B) | Split chunk (B) |
|---|---|---|
| `@zag-js/checkbox` | 5,085 | 1,884 |
| `@zag-js/radio-group` | 5,901 | 2,810 |
| `@zag-js/switch` | 5,090 | 1,795 |
| `@zag-js/toggle-group` | 3,081 | 2,012 |
| `@zag-js/slider` | 8,272 | 5,805 |
| `@zag-js/number-input` (with `@internationalized/number`) | 9,443 | 7,979 |
| `@zag-js/select` | 26,738 | 20,167 |
| `@zag-js/editable` | 5,314 | 2,676 |
| `@zag-js/date-input` (with 4,919 B of `@internationalized/date`) | 16,507 | 15,870 |

- `@zag-js/auto-resize` (546 B in R8's sweep) leaves the table, because C5 uses its own resize (§10 SD32); no other
  marginal changes, while the split-build chunks may, because the shared chunk depends on the entry set `[INFERENCE:
  not measured]`. C5's own resize lands in its component row, which P1 measures `[INFERENCE: not measured]`.

- The < 5 KB target is soft and gates nothing; 1 KB is 1,000 B of GNU gzip output, as CI runs it (PRD §1.6 `:157`,
  §1.7 `:169`).

### 7.5 Bundle splitting and CDN delivery

- The Phase 1 checks run on the packed tarball for every Phase 2 subpath: the registration harness, the isolation scan,
  the esbuild consumer bundle, the `instanceof` harness and the undeclared-specifier check (Phase 1 spec §7.5). A family
  is one module tree, so the scan accepts its part tags (R8 §2.2 option (a); `bundle-splitting.test.ts:204-207`).
- `line-input` is both the Input tag and the rule C3 live-edit event (ARCHITECTURE §17.2 rule C3 `:1636`), so a
  value-bearing component's bundle carries the string without referring to the tag. For a tag that is also an event
  name, the isolation scan matches only tag contexts: `<line-input`; the tag as the argument of
  `customElements.define(`, `customElements.get(` or `customElements.whenDefined(`; the tag in `createElement(`; and
  CSS or selector strings, such as a `querySelector(` argument (§10 SD26). Today `tagPattern` matches any occurrence
  (`packages/line-components/__tests__/bundle-splitting.test.ts:118`, `:204-207`). The test change lands in C1's first
  commit, because C1 adds the `./input` row of `EXPECTED_TAGS`; the tag-context match holds whether or not another
  bundle carries the string `line-input` yet, and the Phase 1 spec AM of §11.2 item 17 lands with it (main session
  2026-12-14).
- The CDN contract of Phase 1 holds: jsDelivr `+esm` and unpkg raw files with an import map and the `process` shim; one
  exact version for every `@websublime/*` URL on a page (Phase 1 spec §7.7). P3 derives the import map (§6.P.3).

### 7.6 Test conventions

| Rule | Source |
|---|---|
| Every form claim is proven in the Browser tier; happy-dom fakes `attachInternals` | plan §5.3; Phase 1 retrospective lesson 7 |
| Three engines through the `chromium`, `firefox` and `webkit` projects (`playwright.config.ts:39-41`). A WebKit claim holds once CI's `ubuntu-latest` run, which is Linux WebKit on x86_64, passes; a local macOS or aarch64 run does not establish it | plan §5.3; `.github/workflows/checks.yml:9`, `:48-49`; R2 §6 Q11; R3 §7 Q13; R9 §6 Q10 |
| A probe gate before approval that names "four builds" means Chromium, Firefox, macOS WebKit and Linux WebKit, with the R1 §3.1 container run (`mcr.microsoft.com/playwright:v1.65.1-noble`) as the fourth build; CI's `ubuntu-latest` x86_64 run confirms it at acceptance | R1 §3.1; R2 §3; R9 §3.2 |
| The §10 SD41 claim holds on a recorded macOS WebKit run, the exception plan §5.3 records to the CI rule above: its C8 and G7 tests run only where `process.platform === 'darwin'`, as the Tab helpers do, and the PR records the run | §10 SD41; plan §5.3 (`docs/plans/02-plan-essential-forms.md:352`); R1 §3.2, §2.12; `packages/line-components/__tests__/integration/alert/alert.e2e.ts:101-102` |
| C5's lifecycle-gate cases (b) and (c) drag the native resizer with the Playwright mouse in Chromium, Firefox and macOS WebKit; the macOS WebKit drag holds on a recorded macOS run, under the same exception as the §10 SD41 claim, because the Playwright mouse does not operate the resizer in Linux WebKit, which runs the cases' scripted equivalent (inline `width` and `height` writes) in CI; the test runs the drag only where `process.platform === 'darwin'` for WebKit, and the PR records the run | plan §5.3 (`docs/plans/02-plan-essential-forms.md:352`); R11 §2.6, §2.9, §5 G9; §6.C.2 C5 |
| Field-related rows skip the Firefox axe scan until P4. A row is Field-related when a test page sets ARIA element references across a Field: C6, every Field-compatible control's forwarding tests, every test that places a control in `<line-field>`, and G7 and G8 | D32; plan §5.3; R3 §2.8 |
| Until P4, every page whose elements carry ARIA element references, reflected or IDREF, Field-related or not (C1, C2 and C5 label pages under §10 SD6 and SD46, every row's §10 SD43 label page, C4, C8, C9, C10, C11, C13, C14, C15, S1), runs Firefox axe on a page with no role locator and its role locators on a separate page; a role locator is any Playwright ARIA computation (`getByRole`, `getByLabel`, `ariaSnapshot`, `toHaveAccessibleName`, `toHaveRole`) | §10 SD27; R3 §2.8 (#44135) |
| Until P4, no Firefox test reads a reflection property in the page's main world and runs a Playwright role computation on the same page; read-backs move to a second page | R3 §2.8, §5 item 7 |
| A test that clicks a reset button waits a microtask before it asserts | R2 §2.3 |
| Disabled is asserted as `:disabled`, focus refusal, `FormData` and the request, and as barred from validation, never with `toBeDisabled()` | R9 §6 Q9, §2.1, §3.6 |
| Restore is asserted on a back navigation, on a page served without `Cache-Control: no-store`, under which Firefox restores nothing; Playwright never entered the back/forward cache, and reload restore is Firefox-only | R2 §2.4, §6 Q5 |
| A test finds a control by slotted label text; Playwright 1.65 drops unslotted text from names | R3 §2.4 |
| macOS WebKit skips buttons on Tab; the existing helpers press Alt+Tab there | R9 §2.6; `packages/line-components/__tests__/integration/alert/alert.e2e.ts:101-102` |
| Touch runs through Playwright emulation (`hasTouch`); no device claim follows from it | R1 §2.12; R4 §2.6 |
| Keyboard navigation runs in the Browser tier; stories keep play functions as documentation | Phase 1 spec §10 SD99 |
| No DOM snapshots; visual tier Chromium-only with committed Linux baselines | Phase 1 spec §10 SD81, SD98 |
| Tests resolve workspace packages by name and never reach into another package by a relative path | Phase 1 spec §7.8 |

### 7.7 Writes on author DOM (MANIFESTO Law 5)

Law 5 allows a component four kinds of write on author-supplied light DOM (`docs/MANIFESTO.md:47`; ARCHITECTURE §6
`:392-398`). Every Phase 2 write on author DOM is one of them, and each component spec documents its own. DateInput
creates its live region in its own shadow root, so no node reaches `document.body` (§10 SD39).

| Component | Write | Law 5 clause |
|---|---|---|
| Input, Textarea, PasswordInput | the entries of the host-write table (§7.7.1): the name list, `ariaLabel`, `ariaDescription`, the described-by list, `disabled`, custom validity, PasswordInput's `type` and Textarea's `style.height`, each captured on adoption and restored on release under §10 SD48; and `value` through the host's setter (rule C4) | a native control it adopts from its slot |
| Field | `ariaLabelledByElements` and `ariaDescribedByElements` on its slotted control, and none on a slotted element without `validity`, such as `<line-fieldset>` (§6.C.2 C6); never `for`; the reflection setter leaves an empty `aria-labelledby` and `aria-describedby` (R3 §3.5 for `aria-labelledby`; the HTML reflection setter for both) | an orchestrator's ARIA reflection properties |
| Select, Radio Group, Toggle Group | the machine props of §10 SD12 on their `line-*` parts, with no `style` and no `dir` key; author ids pass to the machine as `ids.root`, `ids.item`, `ids.trigger` or `ids.content`, otherwise Zag's generated part ids are documented hooks (§10 SD37); the reflected name and description lists the `FormControl` layer forwards to a light-DOM role part such as `line-select-trigger` (§6.F.1 Field hooks; §6.C.1); the host's `aria-label` and `aria-description`, which rule C5 has the family apply to that role part (ARCHITECTURE §17.2 rule C5 `:1638`); and, for Select, `popover="manual"` on `line-select-content` and the `showPopover({ source: trigger })` and `hidePopover()` calls that show and hide it from machine state (§6.C.2 C11; §10 SD14) | a family host's documented hooks |
| Radio Group, Select | a machine input rendered in the page tree, with `form=""` (§6.F.1 Form value) | pending: the C9 and C11 gates decide where it lands; outside the four kinds, the row returns to Miguel (§10 SD30) |
| Fieldset | none; it reads the author's fieldset | — |
| DateInput | none: the machine's live region is created in C4's shadow root (§10 SD39) | —; if the C4 gate fails, the fallback move of ARCHITECTURE §6 `:398` under the Z29 review round 1 DateInput ruling (`docs/context/01-z29.md`), which touches a node the machine appends to `document.body`, not author DOM |
| Slider | on iOS, Zag 1.49.0's drag tracking writes `style.webkitUserSelect` on `<html>` and restores it | pending: the C13 gate records the write; the row returns to Miguel before approval (§10 SD33) |

- The `FormControl` layer never writes the host's `disabled` attribute (§6.F.1).
- C8, C9, C10 and C11 make no page-global write, because they override `trackFocusVisible` and drop Zag's
  `data-focus-visible` key (§10 SD34); C11 also overrides `trackDismissableElement`, so the layer stack writes nothing
  on `line-select-content` (§10 SD35), and C14 renders no `scrubber` part (§10 SD36).
- A light-DOM family writes no inline style and no `dir` on its host or parts, and keeps author ids (§10 SD37).
- No component spreads a Zag `children` key (§6.C.1).
- The surface creates and wires its own elements, `form=""` included, as its rendering cycle, and the components it
  renders make only their documented Law 5 writes on those elements (§7.7.1), as ARCHITECTURE §17.4 `:1713` states;
  Phase 1 spec §6.G.4's Law 5 reading (`docs/specs/01-spec-core-primitives.md:1481`, AM-002) is restated to match
  through §11.2 item 21.

#### 7.7.1 Host-write table (§10 SD48)

The C1, C2 and C5 host writes these entries, and only these, on its adopted control. Each is captured on adoption and
again at each resume, applied by its precedence, and restored exactly on release, on the host's disconnect and, for
C2's `type`, on fallback (§6.C.2 C1 Host-write lifecycle). An author change the host observes stops the host writing
that entry and drops its capture; the host writes the entry again, re-capturing first and applying its own by the
entry's precedence, when its own source for it next
changes or on the next adoption, and the name list when the author's value is removed, except that an author removal
of the captured `aria-labelledby` while the host writes a list stops it until the next adoption (§10 SD48 fork 1 (b)
and its consequences of 2026-12-09; R11 §5 G15). R11 ran every entry C1 owns through the C1 lifecycle gate in six
builds, as the gate stood at `6d9e1f5` (R11 §2.1); steps added later are marked in §6.C.2 C1.

| Entry | Written | Source | Precedence | Capture and restore | Author change while adopted |
|---|---|---|---|---|---|
| Name list (C1, C2, C5) | `ariaLabelledByElements`; the setter leaves `aria-labelledby=""` | Field's forwarded references; otherwise F1's label writer, from the `<label for>` and ancestor `<label>` it resolves for the host and the control, with `for` and `id` read as attributes (§6.F.1; §10 SD43 consequence, Miguel 2026-12-09; R11 §2.8) | Field's references replace an author `aria-labelledby`, as on a native control (ARCHITECTURE §9 `:513`); without them an author name on the control (a non-empty `aria-labelledby`, or an `aria-label` the host did not write) wins and the writer writes no labels, nor does it while the host forwards its own `aria-label`, which outranks the labels (§10 SD6) | the `aria-labelledby` attribute, its value or its absence, captured at adoption and at each resume; restored when no source applies, on release and on disconnect, an empty capture with `removeAttribute` and then `setAttribute('aria-labelledby', '')`, because WebKit keeps the list after a bare `setAttribute` (R3 §3.5; R11 §2.1, §2.7) | an attribute write, or a reflection write that leaves only the marker, which every engine records even over an existing marker (R11 §2.7), stops the writer until the author's value is removed (§10 SD6); an author removal of the captured `aria-labelledby` while the host writes a list stops it until the next adoption (R11 §5 G15); a list set only through reflection cannot be captured or restored (§10 SD27) |
| `ariaLabel` (C1, C2, C5) | `ariaLabel` | the host's `aria-label` (rule C5) | an author `aria-label` on the control wins; the host never writes over it | the `aria-label` attribute, its value or its absence | observed: the host stops and drops the capture; it resumes when the host's `aria-label` next changes or on the next adoption |
| `ariaDescription` (C1, C2, C5) | `ariaDescription` | the host's `aria-description` (rule C5) | an author `aria-description` on the control wins; the host never writes over it; Field's described-by list wins over it in the description, as natively | the `aria-description` attribute, its value or its absence | observed: the host stops and drops the capture; it resumes when the host's `aria-description` next changes or on the next adoption |
| Described-by list (C1, C2, C5) | `ariaDescribedByElements`; the setter leaves `aria-describedby=""` | Field's forwarded hint, and its error while shown | Field's references replace an author `aria-describedby`, as on a native control (ARCHITECTURE §9 `:513`) | the `aria-describedby` attribute, its value or its absence, captured at adoption and at each resume; restored when Field stops forwarding (Field writes `null`, §6.C.2 C6), on release and on disconnect, an empty capture with `removeAttribute` and then `setAttribute('aria-describedby', '')`, because WebKit keeps this list too after a bare `setAttribute` (R11 §2.7) | an attribute write, or a reflection write that leaves only the marker, which every engine records (R11 §2.7; §4.1 `lc-p3-names-refl`): the host stops and drops the capture; it resumes, re-capturing, when Field's forwarded list next changes or on the next adoption; a list set only through reflection cannot be captured or restored (§10 SD27) |
| `disabled` (C1, C2, C5) | the `disabled` property | the host's `disabled` (§10 SD44) | a union: the host sets `true` while it is disabled and never clears an author `disabled` | the prior `disabled` property | observed: the host stops and drops the capture; it resumes when the host's `disabled` next changes or on the next adoption |
| Custom validity (C1, C2, C5) | `setCustomValidity()` | the host's `custom-validity` (rule C4, after upgrade only) | an author's custom error wins, as an author `aria-label` does: the host writes its non-empty message only while the control has no author custom error; an empty host value is no override, and the entry returns to its capture (§10 SD48 consequence, Miguel 2026-12-09) | only whether the author had a custom error: `validity.customError`, read at adoption before the `disabled` entry applies, and again at each resume; release and disconnect call `setCustomValidity('')` only if the host's last write was non-empty and is still the control's custom error; on release, on disconnect and when the host's `disabled` is removed, the `disabled` entry is restored first and custom validity is compared and restored after it, also when one host update carries both a `disabled` change and a `custom-validity` change (§10 SD48 consequences, Miguel and main session 2026-12-09; R11 §5 G4, §7.4 G19); while the host's own `disabled` entry is applied, whatever else also bars the control, the host writes no custom validity and keeps the latest source value as pending, and when it removes its `disabled` it restores that entry, compares, and applies the pending value only if no author error is present (§10 SD48 consequence, Miguel 2026-12-09, option (b)) | not observable as an event: before each write and at release the host compares `validationMessage` with its last non-empty write where `willValidate` is true, and `validity.customError` with whether its last write was non-empty where it is false, because a barred (disabled, fieldset-disabled or `readonly`) control's `validationMessage` is `""`, while `validity.customError` does not depend on barring and `validationMessage` is the message verbatim where `willValidate` is true (HTML; R11 §2.7); a custom error its last write did not cause is the author's, and the host does not write; it resumes, re-capturing, at the next source change at which no author error is present. Known limit (§10 SD48 consequence, Miguel 2026-12-09; R11 §4.1 `lc-p8-limit`, §5 G3): while a `<fieldset disabled>`, `readonly` or an author `disabled` bars the control, an author message that replaced the host's is overwritten at a host source change and lost at a release while still barred; until then the form stays invalid `[INFERENCE: R11 observed the overwrite only on a disabled host, lc-p8-limit (3), and ran no author-disabled case]` |
| `type` (C2) | `type` | the toggle (§10 SD46) | the toggle's to write: `password` when hidden, `text` when visible | the `type` attribute, the author's `password`; restored on release, on disconnect and on fallback. `submit`, `pagehide` and reset also return the toggle to hidden; they are not lifecycle (§10 SD46) | observed: the host stops writing `type` and drops the capture `[INFERENCE: unprobed]`; it resumes on the next toggle press or on the next adoption |
| `style.height` (C5) | inline `style.height` | Textarea's own resize, while `auto-resize` is set (§10 SD32); every recompute, whatever its trigger, is deferred to the next animation frame and coalesced, and no write lands after release or disconnect (§10 SD32 consequences, main session 2026-12-09; R11 §5 G6, §7.4 G20, G21) | the host's while `auto-resize` is set | the inline `style.height`, its value or its absence, captured at adoption and at each resume; release leaves the inline declarations an engine wrote, such as WebKit's drag margins, and an empty `style` attribute (R11 §2.6, §5 G9) | an inline height the host did not write, a user's drag of the native resizer included, is an author change: the host stops and drops the capture; a `ResizeObserver` callback in which the inline `width`, or an inline `height` the host did not write, differs from the value seen at the previous callback is part of that author change, not a source change (R11 §5 G7), and a height-only callback with no such difference is no source change either (R11 §5 G8); the height stands until the next change of the control's content or of its layout width (a container or viewport change with no accompanying inline write the host did not make), or the next adoption, when the host resumes, re-capturing; after a diagonal drag each engine has written an inline px `width`, so only a content change or the next adoption resumes it; native `resize` stays on both axes (§10 SD48 consequences, Miguel 2026-12-09; R11 §2.6) |

`value` is not an entry: the host's `value` setter writes the control's `value` on request (rule C4), and release
leaves it, as for any script write to a value.

### 7.8 SSR authoring rule

Under §10 SD22, every Phase 2 component reads no DOM beyond what the Lit SSR shim provides in its constructor,
`render()` and `willUpdate()`, and it reads `name` and the other form attributes from attributes or reflected
properties (R7 §2.5, §2.6, §6.3). No test gates SSR (O8 (a)).

---

## 8. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| The run-time catch cannot sit in the controller without patching Zag, because actions run in a microtask of `send` | Medium `[INFERENCE: unprobed]` | High | F3 probes before any machine row (§6.F.3); a failed probe returns to Miguel |
| No Radio Group item shape passes R1 probe P3, so D6's light-DOM family cannot hold native radio grouping | Medium | High | The C9 gate before approval; R1 §2.9 gives the shapes and R8 §2.2 option (a) the entry and tags; a failure returns to Miguel (§6.C.2) |
| Creating DateInput's live region in its shadow root silences announcements, or the overrides do not take effect | Medium `[INFERENCE: unprobed]` | Medium | The C4 gate before approval (§10 SD39); the fallback move and an upstream `root` or opt-out request (plan §10.1); a failure returns to Miguel |
| DateInput announces a fixed English "Empty" | High (confirmed, R5 §2.5) | Medium | C4 overrides `announceSegmentValue` with consumer text (§10 SD39; §11.1 Q1); otherwise the string stays until an upstream `translations` key (plan §10.1), with a MANIFESTO Out of Scope sentence |
| Combobox semantics for Select's search have no probe; D14 (b) went against R4's recommendation | Medium | High | The C11 gate before approval; a design that needs a separate component returns to Miguel |
| Zag form wiring is a no-op in a shadow root | High (confirmed, R1 §2.3) | High | The `FormControl` layer drives `ElementInternals` and the callbacks (§6.F.1) |
| Select stays open after any focus move a pointer did not cause, while the family's root node is a shadow root, and on touch | High (R4 §2.4) | Medium | §10 SD15's `focusout` remedy |
| `:user-invalid` differs by engine on a form-associated host | High (R2 §2.2) | Medium | The layer's own `user-invalid` state (§10 SD4); the forms guide warning |
| Restore differs by engine, and Firefox hands one element's state to another | Medium (R2 §2.4) | Medium | The identity-stamped state (§6.F.1); the Firefox misroute report is Miguel's (plan §10.1) |
| PasswordInput's value is saved in form state like any text input's while its toggle shows it | Medium `[INFERENCE]` | Medium | Chromium and WebKit key the saved state by `type`, and Firefox saves none (§6.C.2 C2); the toggle returns `type` to `password` on submit and on `pagehide`; the C2 visible-value gate before approval renders the control as `type="text"` on the return navigation, so a saved value shows (§10 SD46) |
| The reflection hand-off breaks silently when rendering writes `aria-labelledby` or Zag spreads an `undefined` key | Medium (R3 §2.3) | High | The §6.F.1 rule; CDP and Playwright assertions (§7.3) |
| Playwright 1.65.1's Firefox crashes when axe or a reflection read runs beside a role locator | High (R3 §2.8) | Medium | The §7.6 skip for Field-related rows; the §10 SD27 page split for every page with ARIA element references, reflected or IDREF; no component reads a reflection property until P4; P4 when 1.66 ships |
| Eight of the nine pre-built machines exceed the 5 KB soft target (Toggle Group, 3,081 B, does not) | High (measured, R8 §2.3) | Low | The per-machine table makes the cost visible (§7.4) |
| `web_core` 0.18.0 breaks 17 of 571 `line-genui` tests (18 with the exact-pin assertion) and the Storybook Alert fixture, and `limits.ts` no longer matches it on v0.9 `null` writes and component `catalogId` | Realised (R6 §2.6; R6 round 2 §2.1, §2.6) | High | G1's AM-001 settles the five items and the `limits.ts` alignment (§6.G.1) |
| Agent form controls join a host-page `<form>` | High (confirmed, R6 §2.4, P6) | High | The surface form rule (§10 SD17); security review of every G row and of the C1, C2 and C5 descriptors, with SD20's before C2 merges (§10 SD45) |
| A slotted `form=""` opt-out on surface-created native controls behaves differently from the custom-element case | Low `[INFERENCE]` | Medium | The G4 gate (§6.G.4) |
| Linux WebKit differs from macOS WebKit (focus on mousedown, which triggers the re-render whose click WebKit drops on both platforms) | High (R1 §2.12; R4 §2.7) | Medium | CI before WebKit claims; the re-render rule of §6.C.1 |
| WebKit O(n²) on large inserts and `web_core` O(N) per message as surfaces grow with forms | Medium | Medium | R6 §2.7 measured form-sized surfaces at 20–68 ms for a first render and 8–32 ms for batch updates (Text and Button rows; the form types were not renderable); no cap is added in Phase 2 |
| A §10 decision proves wrong during a component row | Medium | Medium | The row stops and lands an `AM-nnn` with trigger `decision` for Miguel before code (PROCESS §3) |
| Locator churn when the PRD or ARCHITECTURE moves lines | High | Low | Component specs pin their sources (PROCESS §3; O6 (c)) |

---

## 9. Acceptance Criteria

Phase 2 is complete when every item below holds. The list mirrors plan §7 item by item. The PRD §7.4 criteria keep their
wording (`docs/PRD.md:980-989`), and the plan's additions are in *italics*.

### 9.1 Components

- [ ] All listed components pass the 8-point test checklist (§5.2)
  - Tasks: C1–C15.
  - Check: the "Unit tier" and "Browser tier" steps of `.github/workflows/checks.yml` pass for every Phase 2 test file.
- [ ] Field correctly detects child state via events, validity, and explicit props
  - Tasks: C1, C2, C5, C6, C7, F1, and each Field-compatible row through its §6.C.3 Field case.
  - Check: the C6 Browser-tier tests, and C1's, C2's and C5's where each merges second, prove the three state sources of ARCHITECTURE §9, with `data-readonly` and `data-focused` (§6.C.2 C6), around a native `<input>`, a
    native `<select>`, a form-associated line control, `<line-input>`, `<line-password-input>` and `<line-textarea>` (§6.C.2 C1, C2, C5), each Field-compatible row's §6.C.3 Field case, and the disabled tracking of
    §10 SD9, with C7's SD9 gate for an element that matches neither `:disabled` nor `:enabled`, in three engines.
- [ ] formAssociated components participate in native `<form>` submit, reset, and validation
  - Tasks: F1, C3, C4, C8–C15, and C1, C2 and C5 through the slotted control.
  - Check: each row's form tests cover the value, reset and constraint-validation items of §6.C.3 row 3, for the
    constraints it declares, in three engines and in CI.
- [ ] *Each form-associated component also proves the `form` attribute, disabled from a native `<fieldset>` ancestor,
  including one inside `<line-fieldset>`, external validity (C4), and state restore where the engine supports it and the
  native counterpart restores, in three engines.*
  - Tasks: F1, C7, and each form-associated row.
  - Check: the remaining items of §6.C.3 row 3 on each component. The `<line-fieldset>` case: C7's acceptance runs it
    on C1, C2, C3, C6's control set and C8, and each form-associated row merged after C7 runs it itself (§6.C.2 C7;
    §6.C.3).
- [ ] *Input, Textarea and PasswordInput prove the same through the author's slotted native control (rule C4 after
  upgrade only), before upgrade and after it, in three engines (MANIFESTO Law 8); PasswordInput, like a native
  `<input type="password">`, restores nothing.*
  - Tasks: C1, C2, C5, and C7 for the `<line-fieldset>` case of C1 and C2 (§6.C.2 C7).
  - Check: §6.C.3 row 3 through the slotted control, before upgrade and after it, with rule C4 `custom-validity` and
    the host's own `disabled` after upgrade only (before upgrade, the slotted control's native validity and its own
    `disabled` stand for them); and the C1, C2 and C5 gates of §6.C.2, where C2's restore gate asserts no restore.
- [ ] Storybook documentation complete for every component
  - Tasks: C1–C15, row D1.
  - Check: the Storybook build passes, and each autodocs page shows the attributes, slots, events and CSS parts from the
    shipped manifest.
- [ ] Zero axe-core violations
  - Tasks: C1–C15, G7, G8, S1.
  - Check: `packages/line-components/__tests__/a11y/<c>.e2e.ts` passes with the §7.3 ruleset; Field-related rows skip
    Firefox until P4, and every page with ARIA element references, reflected or IDREF, splits its Firefox pages (§7.6;
    §10 SD27); the G7 and G8 surface axe acceptance (§6.G.7, §6.G.8); the S1 axe acceptance (§6.S.1).
- [ ] CEM manifest generated and verified
  - Tasks: C1–C15.
  - Check: `verify-pack` finds `custom-elements.json` in the `line-components` tarball; the drift and coverage tests
    pass (§7.2).
- [ ] Changeset entry for every component
  - Tasks: C1–C15.
  - Check: each component PR adds a `.changeset/*.md` entry.
- [ ] *Every Phase 2 component spec is APPROVED before code, with the Agent contract section filled.*
  - Tasks: C1–C15.
  - Check: each `docs/specs/NNNN-<component>.md` carries Status `approved` and its `Pinned sources` row before its
    implementation PR opens.
- [ ] *Every story of every Phase 2 component has a committed Chromium baseline, and the visual tier passes.*
  - Tasks: C1–C15.
  - Check: `packages/line-components/__tests__/visual/<c>.visual.ts` and its `-visual-linux.png` baselines from
    `visual-baselines.yml`.
- [ ] *Every component fills its htmx Tests row, and every value-bearing or compound component runs the harness for the
  four PRD Appendix A behaviours (`docs/PRD.md:1753-1756`), path (a) among them for each form-associated component.*
  - Tasks: C1–C15 (§6.C.0 htmx column).
  - Check: the component spec Tests row; the harness `@websublime/line-testing/htmx` runs for each harness row.
- [ ] *Every component fills its row in `docs/COMPETITIVE-COMPONENT-ANALYSIS.md` §4.2.*
  - Tasks: C1–C15.
  - Check: the row exists for each of the 15 components.
- [ ] *Each component's gzipped size is reported against the < 5 KB soft target (1 KB = 1,000 B, GNU gzip as CI runs
  it), and the report's per-machine table lists each Zag machine's marginal weight and split chunk (not gating).*
  - Tasks: P1, C1–C15.
  - Check: the CI log of the "Size report" step prints both tables (§7.4).
- [ ] *Bundle splitting is verified for every Phase 2 subpath and family (the `./select`, `./radio-group` and
  `./toggle-group` families among them).*
  - Tasks: C1–C15.
  - Check: `packages/line-components/__tests__/bundle-splitting.test.ts` runs the §7.5 checks on the packed tarball.
- [ ] *CDN delivery through unpkg and jsDelivr is verified for the Phase 2 subpaths, and each Version PR records its
  `cdn-check.yml` run.*
  - Tasks: P3, C1–C15.
  - Check: each C row's subpath is in `cdn.e2e.ts` `SUBPATHS` (§6.C.3); `cdn.e2e.ts` passes on both paths in
    `cdn-check.yml`; the `release-records` status cites the run.

### 9.2 Agent-driven UI

- [ ] *Every Phase 2 component has a descriptor (exposed, or `agentExposed: false` with a reason), and the CEM drift
  and coverage tests pass.*
  - Tasks: C1–C15, G2.
  - Check: the drift and coverage tests in `packages/line-genui` pass for both protocol versions.
- [ ] *The basic catalog maps TextField, CheckBox, ChoicePicker, Slider and DateTimeInput, each in `<line-field>`,
  validity reaches each control from A2UI checks through C4, and each writes the data model on `line-input` and
  `line-change`.*
  - Tasks: G3, G7, G8.
  - Check: the G7 and G8 acceptance on both protocol versions in three engines.
- [ ] *`<line-a2ui-surface>` renders every agent-exposed Phase 2 component with zero axe-core violations, and disables an
  agent Button while its checks fail.*
  - Tasks: C1–C15 (render fixture), G5.
  - Check: the surface stories pass the §7.3 ruleset; the G5 acceptance.
- [ ] *Every form control the surface creates follows the Phase 2 spec's surface rule, which states how a host-page
  `<form>`, C4 validity from A2UI checks and MANIFESTO Law 7 apply (§5.5).*
  - Tasks: G4, G7, G8, and C1–C5 and C7–C15 for their `line` catalog nodes.
  - Check: a surface inside a host `<form>` adds no field, no value and no blocking validity to it, in three engines:
    for Button and the G4 fixture (§6.G.4), for TextField `shortText` and `obscured` and CheckBox (§6.G.7), for
    ChoicePicker, Slider, DateTimeInput and TextField `longText` and `number` (§6.G.8), and for each C row's `line`
    catalog node (§6.C.3).
- [ ] `line-genui` emits the A2UI v1.0 catalogs beside v0.9.1, the surface renders both protocol versions, and the A2UI
  renderer leaves preview
  - Tasks: G1, G2, G6, G9, Z1.
  - Check: the G2 acceptance; the G6 acceptance; the G9 statements and the §11.2 revision landed.
- [ ] *Per O3 (b), the five form types map on both protocol versions, and `line-icons/a2ui` leaves preview with the
  renderer.*
  - Tasks: G7, G8, G9.
  - Check: the G7 and G8 acceptance on v0.9.1 and v1.0; the `line-icons` README and JSDoc drop the preview notice.

### 9.3 Documentation

- [ ] Floating label pattern documented in Storybook Patterns section
  - Task: row D1.
  - Check: the `Patterns` story renders in the deployed Storybook with its CSS.
- [ ] *A forms guide covers native participation, the slotted native control of Input, Textarea and PasswordInput, the
  native `<select>` path, validity, Field and the agent path.*
  - Task: row D2.
  - Check: the guide covers every bullet of §6.D.2.
- [ ] The site's Theming showcase (§5.3) is built with Phase 2 line://ui components and is live at
  `line-ui.websublime.com`
  - Task: S1.
  - Check: the S1 acceptance (§6.S.1).

### 9.4 Platform and release

- [ ] *Every package is released in `0.3.x` through `release.yml` with provenance, each package's first Phase 2 `minor`
  as its `0.3.0`, and every Version PR carries its release-time records.*
  - Tasks: P5 and every row with a changeset.
  - Check: after the phase-exit Version PR, `npm view` shows a `0.3.x` version with provenance for all nine packages;
    each Version PR merged with `release-records` green (§7.1).
- [ ] *The SD76 widening landed before the first Version PR that carries a Phase 2 `minor` of `line-components` or
  `line-icons`.*
  - Task: the first such PR.
  - Check: `packages/line-genui/package.json` peers read `… || ^0.3.0` on `main` before that Version PR; the
    `Peer ranges (SD76)` step passed.
- [ ] *The exit sweep runs before the last rows land, its findings become ledger rows, and the Phase 2 retrospective is
  written with a hand-off to Phase 3.*
  - Task: Z1.
  - Check: `docs/retrospective/02-phase-02-retro.md` exists with its hand-off and its exit-criteria evidence, and
    records the exit sweep's date, before the last rows landed, and the ledger rows the sweep filed.

---

## 10. Design Decisions

Every row is a phase decision this spec makes between real options (PROCESS §3). Miguel approved SD1–SD25 on
2026-11-30, SD26–SD42 and the SD5 consequence on 2026-12-02, SD43, SD44, SD45 and the SD6 consequences on 2026-12-03, and SD46, SD47 and SD48 on
2026-12-04, and SD48's fork 1 and five SD48 consequences on 2026-12-09, and the consequences each row's Origin records; the main session corrected SD40's mechanism and added consequences to SD6, SD9, SD29, SD35 and SD43 on
2026-12-03, to SD6, SD27, SD28, SD44, SD45 and SD46 on 2026-12-04, and to SD6, SD32, SD42, SD43 and SD48 on 2026-12-09. Each takes the option the draft or the coherence review recommended; the "Rejected"
column keeps the alternatives and why they lost. Rules this spec states from evidence, with no real alternative left,
are not rows; §10.2 maps them. A bare `SDn` names a row of §10.1; a Phase 1 row is always cited as "Phase 1 spec §10
SDn" or "Phase 1 SDn", so this spec's SD1 to SD48 and the Phase 1 rows of the same numbers cannot be confused.

### 10.1 Decision rows

| ID | Question | Decision | Rejected | Evidence | Origin | Status |
|---|---|---|---|---|---|---|
| SD1 | What shape does the shared form layer take? | A `FormControl` mixin in `line-core` (`src/form-control.ts`, root export) over `FormAssociated(LineElement)`. It implements the three form callbacks, the value model, validity, the interaction state, implicit submission and the reflection overrides; a component supplies hooks (§6.F.1) | Folding the contract into `FormAssociated`, which changes the mixin Button already uses with its own callbacks; a `ReactiveController`, which the platform cannot call, so each component would forward the three callbacks and two accessors by hand | plan §4.1; R1 §7 Q11; R2 §4; R9 §6 Q4; `packages/line-core/src/form-associated.ts:43-49` | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD2 | Which value model do the form controls follow? | The native model: the `value` attribute (`checked` for a checkable control) is the default; the `value` property is the current value with a dirty flag; a reset returns to the attribute | Zag's model, separate `value` (controlled) and `default-value` attributes, which departs from native semantics; the `value` attribute as the reflected current value with the first connected value as the reset target, which no native control does | MANIFESTO Law 7 `:51`; R1 §2.4, §5 item 8; R2 §2.3; R7 §2.2 (Input; Textarea's value submission only) | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD3 | How does the layer compute validity, and where do the messages come from? | The layer computes the flags of each component's declared constraints on every value change, with HTML's rule for each flag, so `minlength` and `maxlength` apply only after a user edit, as on a native input. The declared set includes `required` (`valueMissing`) wherever the native counterpart honours it; a C block names a control with none, such as Slider and Toggle Group (§6.C.3). Each message is the UA's localised text, read from a native `<input>` in the shadow root that carries the same constraint and value; `tooShort` and `tooLong`, which a script-set value never raises, take the message of the rendered input the user edited, otherwise the consumer attribute. A flag no native input can phrase, such as a partial DateInput entry, takes a consumer attribute the component spec names, with its behaviour when absent stated before that spec's approval. `custom-validity` overrides all. F1 gate: a native input that is not rendered yields the UA message for `required`, `pattern`, `min`, `max`, `step` and `type` in three engines `[INFERENCE]` | R2 §4 item 1 literally, `tooShort` and `tooLong` for every value source, which departs from HTML's rule and needs a consumer message for every flag; mirroring the inner native input's validity, which covers no machine without an inner input | R2 §2.1 (probe 3.1), §4 item 1, §6 Q9; MANIFESTO Out of Scope `:66`; plan §2.3 `:117`; coherence review round 10, plan↔PRD lens finding 2 (the `required` scope) | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD4 | What sets the error-after-interaction state, and what is it called? | `user-invalid` (`data-user-invalid`, `:state(user-invalid)`): invalid and interacted. "Interacted" is set by a `focusout` that leaves the control after a user edit since the last reset, and by an `invalid` event at the host, which covers a submission attempt and also a script `checkValidity()`, because the platform cannot tell them apart. A reset clears it | `focusout` only, so a blocked submission of an untouched field would show no Field error; Field driving the state, so a control outside a Field would have none; the names `touched`, which consumers would compose with `:invalid`, and `error`, taken by Field and Avatar (ARCHITECTURE §14.8 `:1284`) | R2 §2.2, §4 item 2, §6 Q4; whatwg/html#9878; R3 §2.7; D13 | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD5 | Which controls emulate implicit submission, and which fields block it? | PasswordInput, SearchInput, Number Input and DateInput run the HTML algorithm on Enter (`keydown`, not `isComposing`); Editable never does, because Enter commits its edit. The default button is the form's first native submit button: enabled, the layer clicks it, which keeps the submitter's `name=value`; disabled, nothing. With none, `requestSubmit()` runs when the form owns at most one blocking field, counting native text-like inputs (Input's slotted control included) and the emulating line controls. A line Button is never the default button. Consequence (Miguel 2026-12-02): the emulation also ignores a `keydown` with `keyCode === 229`, because Safari can deliver the IME-confirming Enter with `isComposing` false (WebKit bug 165004) `[INFERENCE: not probed in Safari 26/27]`; the F1 IME acceptance asserts it. Consequence (Miguel 2026-12-04, SD46): PasswordInput's control is the author's native `<input type="password">`, which submits implicitly by itself, so PasswordInput leaves the emulating list and its control counts as a native text-like input | No emulation, so Enter would never submit from a line text control; `requestSubmit()` always, which loses the submitter and ignores a disabled default button; counting every form-associated element as blocking, which no native rule does | R2 §2.5, §4 item 5, §6 Q7; D3; ARCHITECTURE §7 `:415-416`; §10 SD46; coherence review round 13, research lens finding 5 | Drafting, row 01-Z34; decision, Miguel 2026-11-30; consequences, Miguel 2026-12-02 and 2026-12-04 | Approved — Miguel 2026-11-30 |
| SD6 | Are the Input and Textarea hosts form-associated? | Yes, for the callbacks only: the host never sets a form value or validity, so the slotted control stays the only participant; it gets `formResetCallback` and `formDisabledCallback` and matches `:disabled` under a fieldset, and it stays `:valid` while the slotted control carries `:invalid`. C1 gate on the `FormData`, `checkValidity()` and reset-order facts. Consequence (Miguel 2026-12-03): because the defined host is labelable, a wrapping `<label>` or `<label for>` targets it, so the host reads its labels (`ElementInternals.labels`) and sets them as the slotted control's `ariaLabelledByElements`, an ARIA reflection write Law 5 allows, keeps the list current on connect, on `slotchange` and through a `MutationObserver` on its root (as later checked by R11 §2.2, whose §2.8 found this `labels` source stale in WebKit; the 2026-12-09 consequence below replaces it), and focuses the slotted control on a label click. Field's forwarded references win when present, as a native control's `aria-labelledby` wins over its `<label>`. Second consequence (Miguel 2026-12-03, option (a)): the host writes the labels only while the slotted control carries no author `aria-labelledby` and no author `aria-label`, read as attributes so SD27 holds, and never clears or overwrites an attribute it did not set. Consequence (main session 2026-12-03, applying R3 §3.5): an author name is an `aria-label` attribute or an `aria-labelledby` attribute with a non-empty value, because any non-null reflection write leaves an empty `aria-labelledby=""`; F1's `line-core` label writer is the single writer (SD43), which the host runs through `shared/slotted-control.ts` with its `labels` composed with `control.labels`; the writer also forwards the host's own `aria-label` and `aria-description` (rule C5), and the name follows native precedence: Field's references, then an author name on the control, then the host's `aria-label`, then the labels; it re-reads on `for`, `id` and child-list changes; the host also re-reads `:state(user-invalid)` in its `formResetCallback`; an author's own reflection write on the slotted control shows as a `MutationObserver` record the host did not cause, and stops the host's writes until it is removed (R11 §2.1, §2.7). Consequences (main session 2026-12-03 and 2026-12-04, rounds 18, 20 and 23), now instances of SD48: Field's forwarded references replace an author `aria-labelledby`, as Field's write does on a native control (ARCHITECTURE §9 `:513`), and the captured author value comes back when Field stops forwarding; the host's writes last only while the control is adopted, adoption (a `slotchange` that assigns a control, or a connect or reconnect of a host with one) captures and applies every entry of the host-write table, and release and disconnect restore each captured value; the host also listens for `reset` on `control.form`, re-resolved on adoption and when the control's `form` attribute changes, and re-reads in a task, as Field does, because a reset through the control's `form` attribute from outside the host's form runs no `formResetCallback` on the host (R11 §2.5: the host's state clears in six builds); the C1 lifecycle and form-attribute reset gates prove them. Consequence (Miguel 2026-12-04, SD46): PasswordInput's host takes this shape and its consequences. Consequence (Miguel 2026-12-09, option (b) of R11 §6 Q2): Field resolves the form owner through an SD6 host's slotted control, as the `form` of the control its lookup finds (§6.C.2 C6), listens for `reset` there, re-resolves it on connect, on each `slotchange` and when that control's `form` attribute changes, and re-reads in a task, as C1 does, because the host's own form owner is `null` when only the slotted control names the form, so Field's `data-error` stayed set in six builds (R11 §2.5, §5 G2); the C1 form-attribute reset gate asserts that Field's `data-error` clears. Consequence (Miguel 2026-12-09, through SD43): the writer no longer reads `labels` (`ElementInternals.labels`, `control.labels`); it resolves `<label for>` and the ancestor `<label>` for the host and the control itself (R11 §2.8, §5 G16). Consequence (main session 2026-12-09, round 29): the host registers its `reset` listener on `control.form` in the capture phase and Field registers its own without capture, so the host's re-read task is queued before Field's and Field reads the cleared `user-invalid` state, because the `reset` event targets the form, at the target capture listeners run before non-capture ones (DOM, event dispatch), and timers with equal delay run in the order they were queued (HTML, timer initialisation steps); the C1 form-attribute reset gate runs with `<line-input>` defined first and with `<line-field>` defined first, and both passed in six builds while a non-capture host failed the `<line-field>`-first run (R11 §7.2 step 2, §7.3 `host-reset-noncapture`). C1 gate before approval, in three engines: before upgrade and without JavaScript, a wrapping `<label>` and a `<label for>` with the slotted control's own `id` name and focus it; after upgrade, `<label for=host-id>`, `<line-input>.focus()`, Field's label click and the update cases work, a re-read with no labels leaves the native name, an author `aria-labelledby` or `aria-label` on the slotted control inside a wrapping `<label>` keeps the native name, an author reflection write stops the host's writes, a host `aria-label` ranks after an author name on the control and before the labels, and an author `aria-labelledby` inside a Field, then the Field removed or emptied, restores the author's name; a failure returns the row to Miguel | A plain host, R7's probed "adopt" shape, which would observe the slotted control's events, the form owner's `reset` event and the ancestor fieldsets to stay in sync; for the first consequence, (b) a plain host, the alternative above, and (c) documenting a wrapping label as unsupported; for the second, (b) labels always win; for Field's reset path (R11 §6 Q2), (a) a host event when `user-invalid` alone changes, (c) a host `form` that reads through to the control, and dropping Field's `data-error` from the gate; for the listener order, Field queuing a second task from its first | R7 §2.1 (an undefined element is not form-associated), §2.2, §2.3, §7 Q2; HTML labelable elements; HTML, timer initialisation steps; DOM, event dispatch; ARCHITECTURE §7 `:428`, §9 `:513`, `:519-522`, §14.8 `:1282`, §17.2 rule C5 `:1638`; R2 §2.3; R3 F6, §2.3, §3.5; R11 §2.1, §2.2, §2.5, §2.7, §2.8, §5 G2, G16, §6 Q2, §7.2, §7.3; MANIFESTO `:47`, `:53`; §10 SD32, SD43, SD44, SD46, SD48; coherence review round 14, research lens finding 14; round 15, research lens finding 1 and ARCHITECTURE lens findings 1 and 2; round 16, research lens finding 2 and ARCHITECTURE lens findings 1 and 5; round 17, research lens finding 2 and ARCHITECTURE lens findings 3, 5 and 7; round 18, ARCHITECTURE lens finding 1 and research lens finding 4; round 19, ARCHITECTURE lens finding 7; round 20, ARCHITECTURE lens findings 1 and 3 and research lens finding 9; round 21, research lens finding 4; round 23, ARCHITECTURE lens finding 1 and research lens finding 2; round 26, research lens minor 6; round 29, research lens finding 2; round 36, research lens note | Drafting, row 01-Z34; decision, Miguel 2026-11-30; consequences, Miguel 2026-12-03, 2026-12-04 and 2026-12-09 and main session 2026-12-03, 2026-12-04 and 2026-12-09 | Approved — Miguel 2026-11-30 |
| SD7 | What is the validity-change event of a Field-compatible line control? | `line-validity-change`, `detail: { valid: boolean; message: string }`, bubbling, not composed, on every change of `validity.valid` or `validationMessage` from any source | The pair `line-invalid` and `line-valid` of ARCHITECTURE v0.8.28, two events where one carries the state; `line-validity`, which breaks the `-change` naming | R3 §2.5, §7 Q5; ARCHITECTURE §9 `:511`, `:521`; the Phase 1 `-change` naming (`line-icon-registry-change`) | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD8 | What does `<line-field error>` do to its control? | Presentation only: it shows the error slot, adds the error to the described-by list and sets `data-error`; the control's validity and `aria-invalid` stay the control's own. To block a submission the author or the surface sets the control's `custom-validity` (rule C4) | Field also setting `ariaInvalid` on the control, a reflection property Law 5 allows, which line controls would forward and which would compete with the control's own `aria-invalid`; Field setting the control's validity, a method call Law 5 grants an adopting component, not an orchestrator | R3 §2.7, §7 Q6; ARCHITECTURE §9 `:509`, §6 `:393-394` | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD9 | How does Field learn that a fieldset disabled its control? | Field re-reads `control.matches(':disabled')` on every native event and on `line-validity-change`, and a `MutationObserver` watches the `disabled` attribute of the control and of each ancestor `<fieldset>`, re-collected on connect and on `slotchange`. C6 gate on nested fieldsets in three engines, which R11 ran for a native `<input>` and a `<line-input>` and which passed in six builds (R11 §2.3, §4.3, `c6-nested-fieldset`). Consequence (main session 2026-12-03): for a control that matches neither `:disabled` nor `:enabled`, such as `<line-fieldset>`, the same `MutationObserver` also watches the control's `data-disabled`, SD9's mechanism on one more attribute; the C7 gate proves it | Native events only, which stay stale, because a fieldset toggle fires no event on the control; a disabled-change event from line controls, which misses native controls (ARCHITECTURE §9 "any form control, native or line", `:502`) | R9 §2.1, §2.6, §4, §6 Q6; R11 §2.3, §4.3; ARCHITECTURE §9 `:502`, `:510`; coherence review round 16, research lens finding 4; round 29, ARCHITECTURE lens minor 6; round 37, research lens minor 4 | Drafting, row 01-Z34; decision, Miguel 2026-11-30; consequence, main session 2026-12-03 | Approved — Miguel 2026-11-30 |
| SD10 | How are internal parts named? | A host attribute `<part>-label` (`toggle-label`, `clear-label`, `increment-label`, `decrement-label`), consumer text. A part whose action has a keyboard path on the role element (the steppers and the arrow keys) renders unlabelled as pointer-only, `aria-hidden="true"` and out of the tab order. A part with no other keyboard path (the password toggle) renders only when labelled. Value text, such as Slider's, takes a consumer template attribute, as AvatarGroup's `overflow-label` does | Parts that always render, so an unlabelled one fails axe as the author's error; slots for part content, against ARCHITECTURE §13.3's "part (not slot)" | plan §5.5; PRD §1.7 `:173`; MANIFESTO Out of Scope `:66`; ARCHITECTURE §13.3 `:645-646`; Phase 1 spec AM-095 | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD11 | How do Input, Select, Number Input and Button align in size? | No `size` attribute in Phase 2. Each single-line control's frame takes `--line-<component>-height` with Button's default, `var(--line-size-7)`, and Button's padding and font-size defaults, so they align by default; consumers rescale through tokens | A reflected `size` enum on every control and on Button, a cross-component API with no PRD basis; sizing left to each component spec, which would not align them | plan §5.5; `packages/line-components/src/button/button.ts:80-83`, `:119-122`; ARCHITECTURE §17.2 rule C6 | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD12 | Which element applies the machine props in a light-DOM family? | The family host spreads each part's props onto its `line-*` parts, the shape R4 probe P7 proved in four builds; each component spec documents the writes as hooks (Law 5) | Each part applying its own props from the host's API through a module-private reference, which keeps every write on the part's own element but was not probed | R4 §2.5, §4 item 3, §6 Q5; R1 §2.9, probe P11; MANIFESTO `:47`; ARCHITECTURE §6 `:395` | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD13 | What are the Radio Group and Toggle Group item tags? | `line-radio-group-item` and `line-toggle-group-item`, the `<family>-item` pattern of ARCHITECTURE §12 | `line-radio`, as other libraries name it, which breaks the §12 family pattern; `line-toggle`, which reads as the ToggleButton §13.1 rules out | R8 §2.2, §6 item 2; ARCHITECTURE §12 `:597-614`, §13.1 `:634` | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD14 | How is Select's listbox placed? | The implicit anchor: `showPopover({ source: trigger })`, `position-anchor: auto`, `anchor()` insets keyed by direction, `position-try-fallbacks: flip-block`, `min-inline-size: anchor-size(width)`; no positioner part, so the popper writes nothing, and C11 passes no `ids.positioner`, so no element matches Zag's positioner id (`select.machine.mjs:421-426`, and the dismissable layer's style target, `:403`; `select.dom.mjs:10`). C11 gates RTL under the implicit anchor and a dialog opened over an open listbox | Zag's popper on the popover box, probed and working, rejected for the inline styles it writes on the box; Zag's dismissable-layer writes, a separate effect, are handled by SD35. The popper's 10.2 KB stays in the bundle either way `[INFERENCE: R4 §2.8]` | R4 §2.3 (P3, P7), §2.8, §4 item 4, §6 Q6; `docs/specs/0010-avatar-group.md` AM-006; ARCHITECTURE §16.2 `:1510`; coherence review round 9, ARCHITECTURE lens finding 2; round 16, research lens finding 6 | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD15 | Where does the zag#3088 remedy live? | `packages/line-components/src/shared/focus-outside.ts`, private shared code that Select uses now and the Phase 3 overlays can reuse. It closes with `CLOSE`, `src: 'focus-outside'`, `restoreFocus: false` when `focusout`'s `relatedTarget` leaves trigger and content | A copy per component, which the Phase 3 overlays would repeat; a public `line-core` helper, which adds published API | R4 §2.4, §4 item 5, §6 Q7; R1 §5 item 6; Phase 1 spec AM-002 | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD16 | Which keyboard model does Select follow? | Zag's select-only model in Phase 2: DOM focus on the listbox with `aria-activedescendant`, Tab held while the content has no tabbable descendant, no Page Up or Page Down, all documented as departures from the APG select-only combobox; Escape always closes. The search mode follows the C11 gate | The APG keyboard through overrides of the machine's content `keydown`, which no note probed | R4 §2.4, §2.5, §6 Q8; R1 §2.6 | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD17 | What is the surface rule for form controls inside a host `<form>`? | `form=""` on every form participant the surface creates, set at creation: every form-associated line element, Button included, and every native form control it creates (§6.G.4) | Joining the host form on opt-in, which needs a naming rule and a security review of agent values in host submissions; a nested `<form method="dialog">`, which swallows `submit` and `reset` propagation (a nested form is non-conforming by the `form` content model, and `form=""` because a specified `form` attribute must name a form element's ID; `form=""` stays because it behaves interoperably, R6 P6); documentation only, which AM-081 rejected for Button | R6 §2.4 (P6), §4 item 1, §6 Q1; Phase 1 spec AM-081; MANIFESTO Law 7 `:51`; HTML, the `form` attribute and the `form` content model; coherence review round 17, ARCHITECTURE lens finding 9 (the rationale) | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD18 | How do A2UI checks reach a control? | The first message of `validationErrors` goes to `custom-validity`, `''` when `isValid`; the Field `error` slot holds every message of `validationErrors`; v1.0 `warning` and `info` results show nowhere in Phase 2, documented; no required indicator is inferred | Every message joined into the validity message, which the UA bubble shows as one string; warnings in the Field `hint` slot, which mixes agent warnings with author hints; `required` and `aria-required` inferred from a `required` check on the bound path, which the upstream reference does not do | R6 §2.2, §4 item 2, §6 Q3 | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD19 | Where do the A2UI value adapters live? | One explicit adapter per form type in the basic map: CheckBox, boolean ↔ `checked`; TextField, every variant, string ↔ `value`, with `number` writing C14's machine-readable string; Slider, number ↔ `value`; DateTimeInput, the SD25 strings; ChoicePicker, the §6.G.8 table (§6.G.3). The `line` catalog binds element members directly | A value-transform member in the descriptor binding map, which every catalog would carry for an A2UI-only mismatch | R6 §2.1, §4 item 5, §6 Q6; ARCHITECTURE §17.3 `:1651`; coherence review round 15, research lens finding 4 | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD20 | What happens to v0.9.1 `validationRegexp`, and which `autocomplete` does an agent password field get? | Accept `validationRegexp` and apply nothing, as the upstream reference does, and say so in the agent-facing description. The `autocomplete` token of an agent password field, and passwords in `sendDataModel`, go to G7's security review before merge. Consequence (Miguel 2026-12-03, SD45): the review moves from G7 to the C2 row and runs before C2 merges; G7 applies its outcome. Consequence (Miguel 2026-12-04, SD46): the C2 descriptor's native-control map creates the agent field's `<input type="password">`, so the token the review sets is fixed by the descriptor and never bound (SD45), and the review also decides whether the field's `value` binds | Mapping `validationRegexp` to `pattern`, which would compile it with HTML's `v` flag, while v0.9.1 defines no dialect for it and v1.0's `regex` function uses A2UI's `u` dialect `[INFERENCE: per the HTML spec; R6 §2.3]`; a synthesised `regex` check, which needs a message no one supplied | R6 §2.3, §4 item 7, §6 Q8; §10 SD45, SD46; coherence review round 19, research lens finding 1 (the rationale) | Drafting, row 01-Z34; decision, Miguel 2026-11-30; consequences, Miguel 2026-12-03 and 2026-12-04 | Approved — Miguel 2026-11-30 |
| SD21 | What does a DateTimeInput with both flags explicitly `false` render? | What the reference renderer renders: the Field with its label and no control. Absent flags mean a date field (`enableDate ?? !enableTime`). G8 gate: `web_core` 0.18.0 (§12 AM-001) tells an absent flag from an explicit `false` on the node | A date field for both explicitly `false`, which departs from the reference renderer | R5 §2.6, §4 item 7, §6 Q9; R6 §2.3; R6 round 2 §2.10, P14 | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD22 | Does Phase 2 state an SSR authoring rule? | Yes, R7 §6.3 (a): no DOM access beyond the Lit SSR shim in the constructor, `render()` or `willUpdate()`; form attributes read from attributes or reflected properties; the forms guide names the consumer's part; no test gate (§7.8) | SSR recorded as unsupported with no rule, which lets new components break it; shipping SSR support, close to a stream, which O8 (a) excluded | R7 §2.5, §2.6, §6.3, §7 Q6; MANIFESTO Out of Scope `:65` | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD23 | Where does the showcase read the auto-pair table? | A copy of the PRD §9.5 pair table in `apps/site`, guarded by the S1 test, which compares each accent's pair, as the computed `--line-gray-1` of a scope that has no `data-gray`, with a scope that has the expected `data-gray`, in the same engine; no published change | An `AUTO_PAIR` export in `line-schemas`, a published change in its own row | R10 §3.2, §5 gap 3, §6 Q6 | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD24 | What are the v1.0 `line` catalog id and file? | Id `https://line-ui.websublime.com/a2ui/v1_0/catalogs/line/v1/catalog.json`, with the protocol segment placed as in the upstream basic ids and `v1` kept as the `line` catalog's own version; emitted to `@websublime/line-genui/catalog.v1_0.json`; `./catalog.json` stays the v0.9.1 catalog | `…/a2ui/catalogs/line/v2/catalog.json`, which spends the catalog's own version on a protocol change; a per-protocol directory of exports, which adds subpaths for one file | R6 §2.5 (P4), §6 Q13; Phase 1 spec §10 SD42; ARCHITECTURE §17.3 `:1661`, `:1663` | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD25 | Which strings carry a date, a date-time and a time? | The HTML normalized strings at the field's granularity, for both the form value and the data model: `YYYY-MM-DD`, `YYYY-MM-DDTHH:MM` (seconds only at second granularity) and `HH:MM` (likewise). A time-only value carries no date (D18) | The same form value with data-model writes that always carry seconds, as the reference renderer writes `${date}T${time}:00`, which gives one value two strings; seconds always in both, which departs from the native normalized strings | R5 §2.6, §4 items 2 and 7; R6 §2.3; D18 | Drafting, row 01-Z34; decision, Miguel 2026-11-30 | Approved — Miguel 2026-11-30 |
| SD26 | How does the isolation scan treat a tag name that is also an event name, such as `line-input`? | The scan matches such a tag only in tag contexts: `<line-input`; `customElements.define(`, `get(` and `whenDefined(`; `createElement(`; and CSS or selector strings such as a `querySelector(` argument. C1, which adds the `./input` row, makes the `bundle-splitting.test.ts` change in its first commit (§7.5; main session 2026-12-14) | (b) An `ALLOWED_TAG_REFERENCES` row per emitting subpath, which loses detection of a real reference to the tag in those bundles; (c) renaming the event, which changes ARCHITECTURE §17.2 rule C3 (`:1636`) and §9 (`:520`) | `packages/line-components/__tests__/bundle-splitting.test.ts:118`, `:204-207`; ARCHITECTURE §17.2 rule C3 `:1636`; coherence review round 1, ARCHITECTURE lens finding 2; round 37, plan↔PRD lens minor 1 | Coherence review round 1, row 01-Z34; decision, Miguel 2026-12-02 | Approved — Miguel 2026-12-02 |
| SD27 | How do rows whose test pages carry ARIA element references avoid the Playwright 1.65.1 Firefox crash until P4? | D32's Firefox axe skip stays scoped to Field-related rows. Scope: every row whose page's elements carry ARIA element references, reflected or IDREF attributes (C1, C2 and C5 label pages under SD6 and SD46, every row's SD43 label page, C4, C8, C9, C10, C11, C13, C14, C15, S1, and the Field-related rows for the Firefox tests they still run), splits pages: Firefox axe on a page with no role locator, role locators on a separate page. Until P4 no Phase 2 component reads an ARIA element-reflection property at run time: a forwarding getter returns the stored list, and Field keeps its own described-by list. Each such row carries the gate (§6.C.1; §7.6). Consequence (main session 2026-12-04, round 23): S1's showcase pages, which §6.S.1 and §7.6 already split, are named in this scope | (b) Widening D32's skip to those rows, which drops Firefox axe coverage on eight components; at round 6, keeping the split to reflected references with a repo crash check | R3 §2.8 (F12: axe and a role locator crash Firefox in either order; the plain `aria-labelledby` case from the upstream reports R3 §2.8 cites, #43967 and #44135); R4 §2.5 (Select's IDREF attributes); D32; coherence review round 4, research lens finding 3; scope extended to IDREF attributes and C11 by Miguel on 2026-12-02 (coherence review round 6, research lens finding 4); C1, C5 and SD43 pages added by Miguel's ruling of 2026-12-03 (round 15, ARCHITECTURE lens minor 1); C2 pages added by SD46 (Miguel, 2026-12-04); S1 named by the main session (round 23, research lens finding 10) | Coherence review rounds 4 and 6, row 01-Z34; decision, Miguel 2026-12-02; consequence, main session 2026-12-04 | Approved — Miguel 2026-12-02 |
| SD28 | How does a `line` catalog node of Input, Textarea or Fieldset get its native control? | A descriptor member, the native-control map (ARCHITECTURE §17.3 `:1650`), through which the surface creates the native control in the component's slot and applies the G4 surface form rule to it; G3 names and shapes it as `nativeControl` and states the schema rule (§6.G.3). G4's rule covers every native control the surface creates, from either catalog. `agentExposed` stays `true` for C1, C5 and C7. Consequences: a Fieldset node's children go inside the native `<fieldset>` after its `<legend>`, the surface writes the node's `accessibility.label` and its `accessibility.description` on that `<fieldset>`, and write-back applies to Input and Textarea only (§6.G.3; §6.C.2 C7). Consequence (Miguel 2026-12-04, SD46): a PasswordInput node gets its `<input type="password">` the same way, with `type` in the map's fixed attributes (SD45), and `agentExposed` stays `true` for C2; corrected by the main session on 2026-12-04 (round 21): write-back applies to it only when the C2 security review lets `value` bind (SD20) | (b) `agentExposed: false` for the three, which leaves the `line` catalog without a text field, a textarea or a fieldset | ARCHITECTURE §17.3 `:1647-1655`, §15.1 `:1375`, §17.4 `:1701`; `packages/line-genui/src/catalog/descriptor.ts:192-216`; §10 SD20, SD45, SD46; coherence review round 4, ARCHITECTURE lens finding 2; round 5, ARCHITECTURE lens finding 4; round 21, ARCHITECTURE lens finding 4 | Coherence review rounds 4 and 5, row 01-Z34; decision, Miguel 2026-12-02; consequence, Miguel 2026-12-04, corrected by the main session 2026-12-04 | Approved — Miguel 2026-12-02 |
| SD29 | How does a `multipleSelection` × `checkbox` ChoicePicker take its label and checks in a Field? | The ChoicePicker `label` goes into the surface-created `<legend>`, and the Field label slot stays empty, as for CheckBox. The checks' error reaches the Field's explicit `error`, presentation only (SD8). `custom-validity`, the first check message (SD18), goes to the first `<line-checkbox>`, which is then `:invalid` with that `validationMessage`; no submission is blocked and focus does not move, because the checkboxes have no form owner (SD17) and the agent Button is disabled while checks fail (§6.G.5). Consequence (Miguel 2026-12-02): the surface sets `ariaDescribedByElements` on the native `<fieldset>` it creates, holding the Field's hint element, and its error element only while the Field shows the error, which applies C6's rule (ARCHITECTURE §9 `:513`); it sets the Field's `error` after the first interaction with any checkbox in the group, a `line-change` on any of them or a `focusout` that leaves the group, so no error is read before interaction (coordinator ruling, round 12, applying Miguel's intent: the first checkbox's `user-invalid` alone would hide the error from a user who touches only the others; corrected in round 13 from `change`, which stays in each checkbox's shadow root); Field writes no reflection property on the `<line-fieldset>` host (§6.G.8). Consequence (main session 2026-12-03, R3 F2c): that last clause corrects the earlier wording, which said Field's writes on that host stay inert; a reflection write on a host with no forwarding override names the host itself, as R3 observed in three engines, and describes it, as R3 observed in Chromium and Firefox, WebKit's description being unreadable `[INFERENCE: R3 probed form-associated hosts; the C7 and G8 gates check it]` | (b) The label in the Field slot with no legend, which leaves the group without a native group name; (b) for the Field around `<line-fieldset>`, which leaves the group with no description and shows the error on first render | ARCHITECTURE §17.3 `:1691`, §9 `:513`, `:519-522`; R1 §2.5; R2 §2.2; R3 §2.2 (F2c), §2.3 (F15), §2.5; R6 §2.3; §10 SD4, SD8, SD17, SD18; coherence review round 6, ARCHITECTURE lens finding 1; round 7, ARCHITECTURE lens findings 1 and 2 and plan↔PRD lens finding 1; round 9, ARCHITECTURE lens finding 3; round 12, research lens observation; round 13, research lens finding 1; round 17, research lens finding 1; round 21, research lens finding 5; round 26, research lens minor 10; the Field consequence decided by Miguel on 2026-12-02 | Coherence review rounds 6, 7, 9, 12 and 13, row 01-Z34; decision, Miguel 2026-12-02; consequence, main session 2026-12-03 | Approved — Miguel 2026-12-02 |
| SD30 | May a light-DOM family's machine input (Radio Group's radios, Select's hidden `<select>`) land in author light DOM? | An item of the C9 and C11 gates: if the item shape the gate picks writes a node into author light DOM, outside the four Law 5 kinds (MANIFESTO `:47`), the row returns to Miguel before approval with the probe result. §7.7 records the write as pending on those gates | (b) Allowing it now as a new Law 5 reading, before any probe; (c) forbidding it now, so every machine input stays in a shadow root, before the gates have probed the shapes | MANIFESTO `:47`; R1 §2.3, §2.9 (P3, P11); R8 §2.2; `docs/context/01-z29.md` round 1 Law 5 scope; coherence review round 6, ARCHITECTURE lens finding 4 | Coherence review round 6, row 01-Z34; decision, Miguel 2026-12-02 | Approved — Miguel 2026-12-02 |
| SD31 | How does the Browser tier assert names and descriptions? | Through the Chromium CDP tree, plus Playwright's role and name computation in three engines; Firefox and WebKit divergence (R3 F4, F15u, F10) is a recorded gap. Row P6 tries R3 §5 item 7's Firefox route, WebDriver plus the accessibility service, and adopts it if it works. The WebKit path stays Miguel's (plan §10.1) | (b) Requiring Firefox engine trees now, which is unproven in this repo and could block rows | R3 §2.4, §5 item 7; plan §8 (R3 Q11 mitigation), §10.1; coherence review round 6, research lens finding 9 | Coherence review round 6, row 01-Z34; decision, Miguel 2026-12-02 | Approved — Miguel 2026-12-02 |
| SD32 | How does Textarea auto-resize without writing more than Law 5 allows? | C5 implements its own height-only resize and does not use `@zag-js/auto-resize`. It recomputes on `input`, on a `value` write the component makes and on a `ResizeObserver` of the control, writes only `style.height` on the adopted `<textarea>` and only while adopted, defines no accessor and writes no other inline style. C5 gate: after the host releases the control, no own property and no inline style other than that height remain, in three engines (§6.C.2 C5). Consequence (Miguel 2026-12-02): the resize also recomputes in the host's `formResetCallback` (SD6), because a reset changes the content but not the height, so the `ResizeObserver` does not fire; gate: after `form.reset()` the height matches the reset content, in three engines. Consequence (Miguel 2026-12-04, SD48): `style.height` is an entry of the host-write table, so release and disconnect restore the captured inline height, absence included, and the C5 lifecycle gate checks it in place of the release gate above. Consequence (main session 2026-12-09, R11 §5 G6): C5 writes the height outside the `ResizeObserver` callback, in the next animation frame, because a write inside it raised `ResizeObserver loop completed with undelivered notifications` as an `ErrorEvent` on `window` in all three engines (and a Playwright `pageerror` in WebKit), an error MANIFESTO Law 9 keeps from the consumer; gate: no such `ErrorEvent` reaches `window` during any C5 case, in three engines; C5 first measures after the host's first update, because at the first connect the textarea has no box (R11 §2.6, §5 G12). Consequences (main session 2026-12-09, R11 §7.4 G20, G21): every C5 height recompute, whatever its trigger (`input`, a `value` write, reset, the observer), is deferred to the next animation frame and coalesced; no height write lands on the control after release or disconnect, whether the host cancels its pending frame or the frame callback checks that it still holds the control, so the rule states the result, not the means; gate, in three engines: a release by slot change, and by a move that keeps the textarea rendered, between a `ResizeObserver` callback and its frame, and between an `input` and its frame, leaves `style.height` equal to the restored capture after the frame (R11 §7.2 `ad-c5-cancel-slot`, `ad-c5-raf`, §7.3 `c5-no-cancel-raf`, `c5-no-cancel-raf-guarded`). Consequence (main session 2026-12-14, round 39): a release by disconnect is a gate step too: `host.remove()` between the trigger and its frame leaves `style.height` equal to the restored capture after two frames, read while the textarea is still detached and, in a second run, after the textarea is appended to a rendered container right after `host.remove()` `[INFERENCE: unprobed for other fits]`; R11's `NaNpx` result, where the stale frame's write on the detached textarea was dropped, held only for R11's own fit (R11 §7.3 `c5-no-cancel-raf`) | (b) Accepting the helper's extra writes (`style.overflowY`, an own `value` accessor its cleanup never removes) as a new Law 5 reading; (c) a gate that returns the choice later; for the loop error, accepting the `ErrorEvent`; for the deferral, deferring only the observer-caused write; for the release rule, naming `cancelAnimationFrame` as the only allowed means | MANIFESTO `:47`, `:55`; ARCHITECTURE §6 `:393`; `@zag-js/auto-resize` 1.49.0 `dist/autoresize-textarea.mjs`; R11 §2.6, §5 G6, G12, §7.2, §7.3, §7.4 G20, G21; §10 SD6, SD48; coherence review round 8, ARCHITECTURE lens finding 1; round 12, ARCHITECTURE lens finding 7; round 39, research lens finding 1 | Coherence review rounds 8 and 12, row 01-Z34; decision, Miguel 2026-12-02; consequences, Miguel 2026-12-04 and main session 2026-12-09 and 2026-12-14 | Approved — Miguel 2026-12-02 |
| SD33 | May Slider's iOS drag write `style.webkitUserSelect` on `<html>`? | A C13 gate before approval: under the WebKit iPhone descriptor, a probe records Zag 1.49.0's `document.documentElement.style.webkitUserSelect` write during a drag and its restore, after it records `navigator.platform`, `maxTouchPoints` and whether Zag's `isIos()` branch runs (if not, a method gap or a branch forced with `addInitScript`, said so); the row returns to Miguel before approval with the result, as with DateInput's `document.body` case. §7.7 records it as pending on that gate | (b) Accepting the write now as a Law 5 reading; (c) having C13 avoid the write, by overriding Zag or tracking the drag itself | MANIFESTO `:47`; ARCHITECTURE §6 `:392-398`; `@zag-js/slider` 1.49.0 `slider.machine.mjs:165`; `@zag-js/dom-query` 1.49.0 `pointer-move.mjs`, `text-selection.mjs`, `platform.mjs`; R4 §2.6 (P8); coherence review round 8, ARCHITECTURE lens finding 5; round 9, research lens finding 4 (the method) | Coherence review round 8, row 01-Z34; decision, Miguel 2026-12-02 | Approved — Miguel 2026-12-02 |
| SD34 | How do Checkbox, Radio Group, Switch and Select reflect focus visibility without Zag's page-global `focus` patch? | C8, C9, C10 and C11 override their machine's `trackFocusVisible` effect, so the machine never patches `HTMLElement.prototype.focus` or adds document listeners; each computes `data-focus-visible` from `:focus-visible` on its focusable element (ARCHITECTURE §14.9). Gate on each row, before approval, in three engines: the override takes effect in Zag 1.49.0, the prototype `focus` stays native and none of `setupGlobalFocusEvents`'s document capture or window `focus`, `blur` or `beforeunload` listeners is added (round 12 scoping, so C11's own outside-click listener of SD35 does not count); if the machine does not allow the override, the row returns to Miguel. §7.7 notes that these rows make no page-global write (§6.C.1). Consequence (Miguel 2026-12-02): the rows drop Zag's `data-focus-visible` key from every prop object they spread, and a gate on a page where a `<line-select>` has opened shows that mouse focus on Checkbox, Switch and Radio sets no `data-focus-visible`. C11 applies the overrides to every Zag machine it runs | (b) A gate that returns the choice to Miguel later; (c) accepting the patch and its listeners as a Law 5 reading; for the consequence, a gate that returns to Miguel | MANIFESTO `:47`; ARCHITECTURE §14.9 `:1296`, Revision Notes `:38`; `@zag-js/focus-visible` 1.49.0 `dist/index.mjs:43`, `:135`, `:151-170`, `:182`, `:207-210`, `:221-223`; `checkbox.machine.mjs:47`, `:81-83`; `radio-group.machine.mjs:53`, `:97-98`; `switch.machine.mjs:48`, `:77-79`; `select.machine.mjs:270`, `:382-383`, `:453-454`; coherence review round 9, ARCHITECTURE lens finding 1; round 11, ARCHITECTURE lens finding 4; round 12, ARCHITECTURE lens findings 3 and 4; round 13, ARCHITECTURE lens minor 1; round 29, ARCHITECTURE lens minor 4 | Coherence review rounds 9 and 11, row 01-Z34; decision, Miguel 2026-12-02 | Approved — Miguel 2026-12-02 |
| SD35 | How does Select dismiss its listbox without the dismissable layer's writes on `line-select-content`? | C11 overrides `trackDismissableElement` and handles Escape and outside click itself, with the SD15 `focus-outside` remedy. Gate before approval, in three engines: the override takes effect, no inline style or `data-*` from the layer stack reaches `line-select-content`, Escape and outside click close the listbox, and the C11 cases inside a modal `<dialog>` still pass; if the override is not possible, C11 returns to Miguel. Consequence (main session 2026-12-03): the gate adds that a click on the trigger or the clear trigger while the listbox is open is not an outside click and closes it once, as Zag's `exclude` list did, and that an outside click on a focusable element, or a right-click (`contextmenu`), leaves focus there while any other close returns focus to the trigger, as Zag's `restoreFocus` rule did | (b) A gate that returns the choice to Miguel later; (c) accepting the writes | MANIFESTO `:47`; §10 SD14, SD15; `select.machine.mjs:268-272`, `:396-405`, `:409`, `:683-686`; `@zag-js/dismissable` 1.49.0 `dismissable-layer.mjs:24-25`, `layer-stack.mjs:60`, `:79-86`, `:100-102`, `:135-143`, `pointer-event-outside.mjs:9-12`, `:27-32`; coherence review round 9, ARCHITECTURE lens finding 2; round 16, ARCHITECTURE lens finding 6; round 17, ARCHITECTURE lens finding 6; round 19, ARCHITECTURE lens finding 4 | Coherence review round 9, row 01-Z34; decision, Miguel 2026-12-02; consequence, main session 2026-12-03 | Approved — Miguel 2026-12-02 |
| SD36 | May Number Input render Zag's `scrubber` part? | C14 renders no `scrubber` part; a design that needs one returns to Miguel | (b) A gate whose probe decides | MANIFESTO `:47`; ARCHITECTURE §6 `:398`; `@zag-js/number-input` 1.49.0 `number-input.anatomy.mjs`, `number-input.machine.mjs:125`, `:151`, `:246-252`, `number-input.dom.mjs:33-35`, `:86`; coherence review round 9, ARCHITECTURE lens finding 4 | Coherence review round 9, row 01-Z34; decision, Miguel 2026-12-02 | Approved — Miguel 2026-12-02 |
| SD37 | What do light-DOM families do with Zag's `style` and `id` props on author elements? | A family drops the `style` key of every Zag prop object it spreads on an element in author light DOM (the host and its `line-*` parts) and moves any declaration it needs into its own CSS. It keeps an author `id` on the host by passing it as the machine's `ids.root`. The C9 and C12 gates, and C11's where its root or content props carry a style, assert after start and after interaction, in three engines, no inline style on the host or parts and an unchanged author `id`. §7.7 notes both. Consequence (Miguel 2026-12-02): families also drop Zag's `dir` key, and the C9, C11 and C12 gates add, in three engines, that toggling `<html dir>` after start flips the arrow keys, the host and parts keep no own `dir` they did not author, and an author `dir="auto"` survives | (b) A gate that returns the choice to Miguel later; for the consequence, a gate that returns to Miguel | MANIFESTO `:47`; §10 SD12, SD14, SD35; `radio-group.connect.mjs:59-74`, `toggle-group.connect.mjs:29-39`; `@zag-js/vanilla` 1.49.0 `spread-props.mjs:37-43`; `radio-group.dom.mjs:3`, `toggle-group.dom.mjs:4`, `select.dom.mjs:2` (`ids.root`); `dir`, for example: `radio-group.connect.mjs:73`, `:94`, `toggle-group.connect.mjs:33`, `:76`, `select.connect.mjs:110`, `:157`, `:253`, `:310`, `:322`, `:383`, `packages/line-core/src/mixins/direction.ts`; coherence review round 10, ARCHITECTURE lens finding 2; round 11, ARCHITECTURE lens finding 3; round 20, research lens finding 8 and ARCHITECTURE lens finding 7 (the `dir` list) | Coherence review rounds 10 and 11, row 01-Z34; decision, Miguel 2026-12-02 | Approved — Miguel 2026-12-02 |
| SD38 | How do Number Input and Editable keep Zag's English strings from assistive technology? | C14 drops `aria-roledescription` ("numberfield") from its input's spread props in its own shadow root; CDP gate: no role description. C15 passes consumer text through Zag `translations` from SD10's `<part>-label` attributes (input, edit, submit and cancel) and drops from its spread props each `aria-label` whose key has no consumer label, the input's included; gate: with no consumer labels, the role elements carry no Zag English string | (b) A gate that returns the choice to Miguel later, as with DateInput's "Empty" | MANIFESTO Out of Scope `:66`; §10 SD10; `number-input.connect.mjs:129`; `editable.connect.mjs:6-11`, `:98`, `:171`, `:215`, `:241`, `:259`; `@zag-js/utils` `object.mjs:40-48`; coherence review round 10, ARCHITECTURE lens finding 3; round 11, ARCHITECTURE lens finding 6 | Coherence review round 10, row 01-Z34; decision, Miguel 2026-12-02 | Approved — Miguel 2026-12-02 |
| SD39 | How does DateInput keep its live region and "Empty" off `document.body` and away from assistive technology? | C4 overrides Zag 1.49.0's `setupLiveRegion` effect, so the region is created in C4's shadow root from the start (`createLiveRegion({ level: "assertive", document, root })`), and its `announceSegmentValue` action, so it announces consumer text in place of "Empty". No node ever reaches `document.body`. This superseded the move of the Z29 round 1 DateInput ruling and the move that ARCHITECTURE `:398` and `:647` stated before v0.8.32. Gate before approval, in three engines: the overrides take effect (through `machine.implementations`), no node is appended to `document.body`, the region keeps `role`, `aria-live` and `aria-atomic`, its text never holds Zag's "Empty" (a `MutationObserver` record), and in Chromium the CDP tree shows the region's `live`, `atomic` and `relevant` properties and its text; R5 tested no screen-reader announcement in any engine (R5 §2.2). If the override does not take effect, the row falls back to the move and to §11.1 Q1's fallback (a). Consequence (Miguel 2026-12-02): the consumer text is the `empty-label` attribute, and when it is absent the announcement omits the word (SD40); C4 declares `@zag-js/live-region` | (b) Keeping the move and correcting only the premise | MANIFESTO `:47`, Out of Scope `:66`; ARCHITECTURE §6 `:398`, §13.3 `:647`; R5 §2.2, §2.5, §4 items 4–5, whose "lacks" means no prop or option turns Zag's region off; the override goes through `machine.implementations` instead; `date-input.machine.mjs:67`, `:240-246`, `:415-426`; `@zag-js/live-region` 1.49.0 `dist/index.mjs:24-27`, `:46`; `@zag-js/vanilla` `machine.mjs:78`, `:94`; coherence review round 11, ARCHITECTURE lens finding 2; round 12, ARCHITECTURE lens findings 1 and 2; round 17, research lens finding 10 (the Chromium method); round 18, research lens finding 7; round 19, ARCHITECTURE lens finding 1 (the call); round 29, ARCHITECTURE lens minor 3 | Coherence review rounds 11 and 12, row 01-Z34; decision, Miguel 2026-12-02 | Approved — Miguel 2026-12-02 |
| SD40 | How does the consumer override DateInput's segment placeholders, segment labels and the "Empty" replacement? | C4 exposes three JSON attributes on the host (rule C1), which the descriptor schema carries: `segment-placeholders`, an object keyed by segment type, wired to Zag's `translations.placeholder`; `segment-labels`, wired to `translations.segmentLabel`; `empty-label`, after the SD10 `<part>-label` pattern, the consumer text that replaces "Empty" (SD39). When `empty-label` is absent, the announcement omits the word. Gate, in three engines: an override replaces the bundled placeholder and the segment's `aria-valuetext`, and an absent `empty-label` announces no "Empty". Consequence (Miguel 2026-12-02): the two objects become per-segment string attributes, `<segment>-placeholder` and `<segment>-label` for the segments C4 renders (`year`, `month`, `day`, `hour`, `minute`, `day-period`, and `era` when the formatter emits one), which conform to rule C1 and §17.3 unchanged; `empty-label` stays. A segment without an attribute keeps Zag's default placeholder and the `Intl.DisplayNames` label. The gate splits: a placeholder override replaces the placeholder and the `aria-valuetext` while the placeholder shows; a label override replaces the segment's `aria-label` and the announcement label; both are proven with a partial set. Correction (main session, 2026-12-03), the mechanism changes and the decision stays: C4 passes no `translations.placeholder`, so Zag's merged default serves every segment; for a segment whose `<segment>-placeholder` is set, C4 renders that text in place of `segment.text` and replaces the segment props' `aria-valuetext` while `segment.isPlaceholder` is true, `day-period` and `era` included; `translations.segmentLabel` returns the attribute or the `Intl.DisplayNames` label C4 computes itself. Zag's default table is not exported, and C4 never copies it | (b) A function-valued `translations` property kept out of the descriptor; for the 2026-12-02 consequence, (b) keeping the objects, leaving them out of the tools, and amending rule C1 and Phase 1 SD47 | MANIFESTO Out of Scope `:66`; ARCHITECTURE §17.2 rule C1 `:1634`, §17.3 `:1666` (flat tool parameters, no open maps); §10 SD10, SD39; `@zag-js/date-input` 1.49.0 `date-input.machine.mjs:144`, `:153-156`, `dist/utils/segments.mjs:30-44`, `:69-73`, `:83-84`, `:127-131`, `dist/utils/placeholders.mjs:407-427`, `package.json` `exports`; R5 §2.5; D7; coherence review round 12, ARCHITECTURE lens finding 1; round 13, ARCHITECTURE lens finding 2 and research lens finding 3; round 14, ARCHITECTURE lens finding 1 and minor 1 | Coherence review rounds 12, 13 and 14, row 01-Z34; decision, Miguel 2026-12-02; correction, main session 2026-12-03 | Approved — Miguel 2026-12-02 |
| SD41 | How does a mouse toggle of `<line-checkbox>` in Safari reach `user-invalid`? | In Safari, C8 focuses its hidden input on a pointer click, as Zag's switch does (`switch.connect.mjs:69`) and as Radio Group (`radio-group.connect.mjs:132`) and Toggle Group (`toggle-group.connect.mjs:92`) do; Zag's checkbox lacks it (`checkbox.connect.mjs:49-72`). Gate in the macOS WebKit build (§7.6, the SD41 exception; only where `process.platform === 'darwin'`, with the run recorded): toggling an invalid `required` checkbox on and off again with the mouse, so it ends unchecked and invalid, then clicking outside, sets `user-invalid`. G7 acceptance runs the same check for a CheckBox whose check fails while unchecked | (b) A gate only, which records the Safari gap without fixing it | R1 §3.2 (P3), §2.12; §10 SD4; D13; `@zag-js/dom-query` `platform.mjs` (`isSafari`); coherence review round 13, research lens finding 2; round 14, research lens findings 1 and 2 | Coherence review rounds 13 and 14, row 01-Z34; decision, Miguel 2026-12-02 | Approved — Miguel 2026-12-02 |
| SD42 | What does C11 do with the live regions and English strings of a machine it adds, such as `@zag-js/combobox`? | It overrides `trackLiveRegion`, so any region is created in C11's own shadow root or none is (the SD39 precedent), and routes consumer text through `translations` for `triggerLabel`, `clearTriggerLabel`, `resultsCount`, `noResults`, `loading` and `highlightedItem`, dropping each English default without a consumer value (the SD38 precedent). Select's own `clearTriggerLabel` takes the same treatment if C11 renders a clear trigger. Gate in three engines: no node appended outside C11's tree, and no Zag English string in the CDP tree or in the region text; if the override is refused, the row returns to Miguel. Consequence (main session 2026-12-09, rule C3 read broadly): C11 stops each added machine's synthetic events from leaving the family; for `@zag-js/listbox` it drops or wraps the search input's `onKeyDown` forward (`listbox.connect.mjs:146-172`) and drives navigation through `send`; gate, if listbox is used: ArrowUp, ArrowDown, Home and End in the search field deliver no untrusted, unprefixed event to a capture listener on `document` or `window`, in three engines | (b) A gate that returns the choice to Miguel later | MANIFESTO `:47`, Out of Scope `:66`; ARCHITECTURE §17.2 rule C3 `:1636`; D10; §10 SD34, SD35, SD38, SD39; `combobox.machine.mjs:6`, `:355-360`, `:640-651`; `combobox.translations.mjs`; `listbox.connect.mjs:146-172`; `select.connect.mjs:8`; `@zag-js/live-region` `dist/index.mjs:27`; coherence review round 13, ARCHITECTURE lens finding 1; round 27, ARCHITECTURE lens finding 2 | Coherence review round 13, row 01-Z34; decision, Miguel 2026-12-02; consequence, main session 2026-12-09 | Approved — Miguel 2026-12-02 |
| SD43 | How does a form-associated line control take its name from a `<label>` outside a Field? | The `FormControl` layer (§6.F.1 Field hooks) puts `internals.labels` into the role element's name list when Field forwards none, with SD6's precedence: it writes only while the role element carries no author `aria-labelledby` or `aria-label`, read as attributes so SD27 holds, never clears or overwrites an attribute it did not set, and Field's references win when forwarded. This covers every `FormControl` control; Button, which is `FormAssociated` only, stays out of scope; C1, C2 and C5 do it through SD6 (C2 under SD46), and a light-DOM family states its path in its component spec. Gate in F1 on the test element and in each C row, in three engines: `<label for=host>` outside a Field names the role element, and axe does not flag it. C1, C2, C5 and the SD43 label pages join the SD27 page split. Consequence (main session 2026-12-03, applying R3 §3.5): an author name is an `aria-label` attribute or an `aria-labelledby` attribute with a non-empty value, because any non-null reflection write leaves an empty `aria-labelledby=""`; the label writer, a `line-core` unit F1 exports that C1's `shared/slotted-control.ts` also uses, is the single writer of the role element's list, which is Field's references when present, otherwise the component's own name elements, registered through an F1 hook, followed by `internals.labels` and the labels an extra-labels hook supplies; the author-name guard holds back only the component's own name elements and the labels, never Field's references; the writer re-reads on connect, on `slotchange` and from a root `MutationObserver` for `for`, `id` and child-list changes. Consequence (main session 2026-12-09): the forwarding overrides store both lists, and the label writer and the description forwarding re-apply after every render that creates or replaces the role element, the first render and the F3 fallback flip, as the layer sets validity again when a render replaces the anchor; F3's acceptance checks Field's name and description and the `<label for>` name after a flip, and the C6 definition-order gate covers a Field inserted together with an already-defined control; R11 passed both in six builds (R11 §2.3, §2.4). Consequence (Miguel 2026-12-09, option A of R11 §6 Q11; supersedes the `labels` source above): the writer reads no `labels` NodeList (`internals.labels`, `control.labels`) and drops the extra-labels hook; for each label target (the host, and for C1, C2 and C5 also the slotted control) it resolves each `<label>` in the target's root node whose `for` equals the target's `id`, and an ancestor `<label>` with no `for` whose first labelable descendant is the target, reading `for` and `id` as attributes, because WebKit 27.2 keeps a `<label for>` in `labels` after the labelled element's `id` changes while its accessibility tree drops the label, so the writer kept a stale name in every WebKit run of the F1 case (R11 §2.8, §5 G16); re-reads stay on the existing triggers, and the `id`-change acceptance stays a three-engine claim. Consequence (main session 2026-12-09, R11 §5 G1): the writer also re-reads when the host's `aria-label` or `aria-description` changes, because a host `aria-label` set after the first render re-renders the same role element and never reached the name in six builds. Consequence (main session 2026-12-09, round 29; refines the one before): for a shadow-root role element that re-read runs after the render that applies the value, in `updated()` whenever `aria-label` or `aria-description` changed, R11's passing repair variant (R11 §2.2), because an attribute observer's callback runs before Lit renders the new `aria-label` on the role element; the attribute `MutationObserver` on the host stays only for C1, C2 and C5, where the writer forwards the value itself; the `updated()` re-read passed in six builds and an observer re-read failed in six (R11 §7.2 step 1, §7.3 `f1-mo-reread`); F3's flip case runs inside a probe Field that performs C6's documented writes (as R3 §3.2), because `<line-field>` merges after F3, and C6's gates repeat it with `<line-field>`; both passed in six builds (R11 §7.2 step 5) | (b) Fixing only the forms guide, which leaves `<label for>` naming nothing outside a Field; for the WebKit `labels` staleness (R11 §6 Q11), recording a WebKit gap for the `id`-change step, or keeping `labels`; for the re-read timing, the observer callback awaiting `updateComplete` | R3 §2.2 (F2, a reference into an ancestor tree, and F12 for the hand-off; F5, F5c), §2.4 (the axe `label` rule fires for F5 and passes F13), F6, F13, §3.2, §3.5; R2 §2.1 (the anchor set again after a render) `[INFERENCE: R2 probed a removed anchor, not a Lit re-render]`; R4 §2.5 P5 (for `ariaActiveDescendantElement`); R11 §2.2, §2.3, §2.4, §2.8, §5 G1, G16, §6 Q1, Q11, §7.2, §7.3; HTML, a label's labeled control; ARCHITECTURE §9 `:513`, §17.2 rule C5 `:1638`; MANIFESTO Law 9 `:55`; §10 SD6, SD27, SD46; `packages/line-components/src/button/button.ts:91`; coherence review round 15, research lens finding 2; round 16, research lens finding 2 and ARCHITECTURE lens findings 1, 2 and 4; round 17, research lens finding 9 and ARCHITECTURE lens findings 3, 4 and 5; round 21, research lens finding 4; round 23, research lens finding 7; round 27, research lens minor 6; round 28, ARCHITECTURE lens finding 2 and research lens finding 2; round 29, plan↔PRD lens finding 1 and research lens finding 1 | Coherence review round 15, row 01-Z34; decision, Miguel 2026-12-03; consequences, main session 2026-12-03 and 2026-12-09 and Miguel 2026-12-09 | Approved — Miguel 2026-12-03 |
| SD44 | Does `<line-input disabled>` disable its slotted control? | Yes: the C1/C5 host forwards its own `disabled` to the adopted control's `disabled` property, a standard property Law 5 allows, and restores the control's prior state when the attribute is removed; it never clears an author `disabled` it did not set. Gate in three engines: `<line-input disabled>` makes the slotted input `:disabled`, unsubmitted and unfocusable, and removal restores it. §7.7 lists the write. Consequences (main session 2026-12-04, rounds 20 and 23), now instances of SD48: `disabled` is an entry of the host-write table, a union with the author's; adoption, a reconnect included, applies it, so a control appended to a disabled host or moved with it is disabled, and release and disconnect restore the captured prior `disabled`; the C1 lifecycle gate proves it. Consequence (Miguel 2026-12-04, SD46): the C2 host does the same | (b) Documenting that authors put `disabled` on the `<input>` | R9 §2.1 (a form-associated host's own `disabled` disables only itself); MANIFESTO `:47`; ARCHITECTURE §6 `:393`; §10 SD6, SD32, SD46, SD48; coherence review round 15, research lens minor 5; round 19, ARCHITECTURE lens finding 7; round 20, ARCHITECTURE lens findings 1 and 3; round 23, ARCHITECTURE lens finding 1 | Coherence review round 15, row 01-Z34; decision, Miguel 2026-12-03; consequences, main session 2026-12-04 and Miguel 2026-12-04 | Approved — Miguel 2026-12-03 |
| SD45 | When does the security review of agent password fields and native-control bindings run, and what may the native-control map bind? | SD20's security review moves from G7 to the C2 row and runs before C2 merges; its outcome covers the agent password field's `autocomplete` token and passwords in `sendDataModel`, and G7 applies it. `security-reviewer` joins the C1, C2 and C5 rows for their descriptors, which extends PROCESS `:140` for these rows (§6.C.3). The native-control map binds only an allowlist of the native attributes Input, Textarea and Fieldset need (§6.G.3), and never `type`, `name`, `autocomplete`, `form` (the surface sets `form=""`) or any `on*` handler, after the Phase 1 spec AM-081 precedent. G3 gate: a descriptor whose map binds an attribute outside the list fails the drift and schema test. Consequence (Miguel 2026-12-04, SD46): PasswordInput's `<input type="password">` joins the map; its descriptor fixes `type` and never binds it, and the C2 security review still runs before C2 merges. Consequence (main session 2026-12-04, round 21, completing SD46 in G3): `nativeControl` gains a fixed-attributes member, which holds only PasswordInput's `type="password"` and at most one `autocomplete` token the C2 review sets; the surface writes it once, at creation and before append, and never again, so it never undoes C2's toggle; the G3 gate accepts fixed values and still fails a bound `type`, `name`, `autocomplete`, `form` or `on*`, and G3's fixture adds an `<input>` with a fixed `type="password"` | (b) C2 ships `agentExposed: false` until G7's review has run | §10 SD17, SD20, SD28, SD46; PROCESS §5 `:140`; Phase 1 spec AM-081; R6 §6 Q8; ARCHITECTURE §17.3 `:1650`, and `:1658`, which names the allowlist in this branch; coherence review round 17, ARCHITECTURE lens finding 1; round 18, ARCHITECTURE lens finding 7; round 21, ARCHITECTURE lens finding 2 | Coherence review round 17, row 01-Z34; decision, Miguel 2026-12-03; consequences, Miguel 2026-12-04 and main session 2026-12-04 | Approved — Miguel 2026-12-03 |
| SD46 | How does PasswordInput keep its value out of the engine's saved form state? | PasswordInput takes the Input shape (SD6): its host is form-associated for its callbacks only, and its control is the author's `<input type="password">`, adopted from its slot, which submits natively before upgrade, after it and without JavaScript (Law 8). Native parity then holds by construction: no engine saves or restores a native password input's value (Chromium's and WebKit's `PasswordInputType::ShouldSaveAndRestoreFormControlState()` return `false`, and Firefox saves no value for an input that has had `type=password`), while Chromium and Firefox save and restore a form-associated element's submission value, with no restore state too `[INFERENCE: read from source]`. The custom machine keeps only the visibility; the toggle switches the adopted control's `type` between `password` and `text`, a standard property Law 5 allows (§7.7), and while it is `text` Chromium and WebKit may save the value under the text key, as for any native text input and as on native sites, and Firefox never saves it `[INFERENCE: read on main; gated]`. Proposed by the main session on 2026-12-04: the toggle also returns `type` to `password` on `submit` and on `pagehide`, besides reset (gated). C2 reuses `shared/slotted-control.ts` and carries the C1 obligations that apply (labels, `disabled`, `custom-validity`, the host-write lifecycle, the `invalid` capture, the reset re-read, the before- and after-upgrade split), and claims no autofill detection; it sets no form value and uses no `FormControl` mixin, so the `setFormValue(value, null)` rule, the null-state restore gate and C2's CEM-gate role go (the CEM gate goes to the first of C3 and C8 to merge, SD47). The `line` descriptor's native-control map creates `<input type="password">` with `type` in the map's fixed attributes, written once at creation and never bound (SD45); SD45's security review runs on C2 before merge; SD10's `toggle-label` stays. Gates before approval, in three engines: no earlier password after a back navigation and after a reload; with the toggle at `text`, `submit` and `pagehide` return `type` to `password`, and no earlier password comes back into a control the return navigation parses as `type="text"` with the same `name` and position, once a bare native control case on the same page shape has shown that the method restores a value in Chromium and WebKit; a failure returns the row to Miguel. SD5, SD6, SD20, SD27, SD28, SD43, SD44 and SD45 record their consequences. Consequence (main session 2026-12-04, applying SD32's adoption scope), now an instance of SD48: `type` is an entry of the host-write table, so release, disconnect and fallback restore its captured `password` and a host that adopts a control starts its machine at hidden; `submit`, `pagehide` and reset stay the toggle's own triggers; the lifecycle gate over `type` proves it | (b) Keeping the form-associated shape with `setFormValue(value, null)` and clearing the value on `pagehide`, which no probe proves; (c) accepting the saved password and reverting Miguel's restore ruling (§11.1 Q2) | R2 §2.4 (Chromium and Firefox restore a form-associated element's submission value; WebKit does not), §2.6, §3.6, §4 item 4; Chromium 159.0.8154.6 `element_internals.cc` (`:146`, `:710-715`), `password_input_type.cc:60-62` `[INFERENCE: source reads, not in R2]`; Firefox `9a2dc53` `HTMLElement.cpp:93-123`, `ElementInternals.cpp:512-525`; on main branches `[INFERENCE: read on main]`: Blink `form_controller.cc` (`AppendControlState`, `TakeControlState`), WebKit `PasswordInputType.cpp:50-53` and `FormController.cpp:313`, Firefox `HTMLInputElement.cpp:4774-4775`, `:6393`; MANIFESTO `:47`, `:53`; §10 SD5, SD6, SD10, SD20, SD32, SD44, SD45, SD47, SD48; §11.1 Q2; `docs/context/01-z34.md` Q3; coherence review round 20, research lens finding 1; round 21, research lens findings 1, 2, 3 and 6 and ARCHITECTURE lens findings 2 and 4; round 22, ARCHITECTURE lens finding 1 and research lens finding 2; round 24, research lens finding 1; round 25, research lens minor 9 | Coherence review round 20, row 01-Z34; decision, Miguel 2026-12-04; the `pagehide` rule, main session 2026-12-04; the gate method, engine scope and autofill scope, main session 2026-12-04 (round 21); the release and fallback rule, main session 2026-12-04 (round 22); the control case, main session 2026-12-04 (round 24) | Approved — Miguel 2026-12-04 |
| SD47 | Which control validates the `FormControl` text value path in the first wave, now that PasswordInput takes the Input shape? | SearchInput (C3) joins the first wave as the validating set's text `FormControl` control: it validates the text value path, its constraints (`minlength`, `pattern`), implicit submission (SD5), and reset and restore through the layer. Its Deps become step 3's: F1–F3, G2–G4, P1 and P3. G7 leaves them: it was there only because plan §6 ordered "the other 11" after the TextField and CheckBox mapping, and C3 needs nothing from it, because SearchInput is no target of an A2UI basic type (ARCHITECTURE §17.3 `:1680`) and its own descriptor needs only G2–G4. The one thing C3 drew from step 5 was its `<line-fieldset>` assertion after C7; C7's acceptance now runs it on C3, as on C1, C2, C6's control set and C8. PasswordInput stays in the first wave beside Input as the proof of the slotted shape (SD46). F1's first `FormControl` consumers are C3 and C8, and the §7.2 CEM gate goes to whichever of them merges first. This revises Miguel's plan decision O1 (its 2026-11-27 revision made PasswordInput the set's text control). Consequence (main session 2026-12-14, round 43): step 3's Deps also take P3, so each first-wave row's Zag chain reaches the derived import map (§6.0; §6.P.3) | (b) Checkbox (C8) alone as the layer's validating control, which leaves the text value path unproven until step 5; (c) Number Input (C14) in place of C3 | plan O1 (`docs/plans/02-plan-essential-forms.md:363-366`), §6 (`:614-615`), §11 (`:744`); §10 SD3, SD5, SD46; §6.C.2 C3, C7; §7.2; ARCHITECTURE §17.3 `:1680` | Miguel's ruling on O1 after SD46, row 01-Z34; decision, Miguel 2026-12-04; consequence, main session 2026-12-14 | Approved — Miguel 2026-12-04 |
| SD48 | How does the C1, C2 and C5 host manage the writes it makes on an adopted control? | One rule for every write, stated once in §6.C.2 C1 (Host-write lifecycle) and listed in the host-write table (§7.7.1), which C2 and C5 reference. (1) Every property or attribute the host writes on an adopted control is a table entry with its source, its precedence and how its prior value is captured and restored: the name list, `ariaLabel`, `ariaDescription`, the described-by list, `disabled`, custom validity, C2's `type` and C5's `style.height`; `value` writes on request and is not an entry. (2) Adoption, a `slotchange` that assigns a control or a connect or reconnect of a host with one: the host captures the author's prior value of each entry, absence included, then applies its own by the entry's precedence, which follows native behaviour and ARCHITECTURE §9: Field's references replace the author's `aria-labelledby` and `aria-describedby`; an author's `aria-label` and `aria-description` win over the host's; `disabled` is a union, so the host never clears an author `disabled`; C2's `type` is the toggle's to write. (3) Release (a slot change or a move), the host's disconnect, and fallback for the entries the stopped machine sources (C2's `type`): the host restores exactly the captured value, absence included; while an entry's source holds no host value, the entry holds its capture. (4) An author change the host observes through a `MutationObserver` on the control's attributes, with its own writes marked, stops the host writing that entry and drops its capture, so the author's value stands; a list an author sets only through reflection leaves only its marker, which the observer records (R11 §2.7), and can be neither captured nor restored (SD27). The name list resumes when the author's value is removed (SD6); every other entry resumes when the host's own source for that entry next changes (a new host value, a new Field list, a toggle press, a content or layout width change for C5), or on the next adoption (fork 1 (b), Miguel 2026-12-09). (5) The lifecycle consequences of SD6, SD32, SD44 and SD46 are instances of this rule; event triggers that are not lifecycle, such as `submit`, `pagehide` and reset for C2's `type`, stay where they are. One C1 gate, the host-write lifecycle gate, runs every entry through adoption with and without an author value, the host's override, an author change followed by a change of the entry's host source that makes the host write again, release, a move into a second host, fallback and disconnect, names its method per entry and can fail for each; C2 runs it over `type` and C5 over `style.height`. Consequence (Miguel 2026-12-09, custom validity; supersedes the draft's reading that the host's non-empty message wins): an author's custom error wins, as an author `aria-label` does; the capture is only whether the author had one, `validity.customError` read at adoption before the `disabled` entry applies; the host writes its message only while the control has no author custom error, an empty host value is no override, and release and disconnect call `setCustomValidity('')` only if the host's last write was non-empty and is still the control's error; before each write the host compares `validationMessage` with its last non-empty write where `willValidate` is true, and `customError` with whether its last write was non-empty where it is false, because a barred control's `validationMessage` is `""` (HTML; R11 §2.7); on an author error it does not write, and it resumes, re-capturing, at the next source change at which no author error is present; the known limit is that an author message replacing the host's while the control is barred is lost if release happens while it is still barred, and until then the form stays invalid; the gate's author-call, source-change, author-clear, source-change sequence and its disabled, fieldset-disabled and `readonly` cases prove it. Consequence (Miguel 2026-12-09, option A of R11 §6 Q3, restore order and limit): on release, disconnect and the host's `disabled` removal, the host restores `disabled` before it compares or restores custom validity, so a control only the host barred keeps an author's message at release (R11 §5 G4); the recorded limit also covers a host source change while a `<fieldset disabled>`, `readonly` or an author `disabled` bars the control, which overwrites the author's message, and the form stays invalid until then (R11 §4.1 `lc-p8-limit`, §5 G3); the gate's phase (8) order run asserts the order fix and its fieldset-disabled and `readonly` runs the stated loss. Consequence (Miguel 2026-12-09, option (b), host-disabled deferral): R11 observed a host source change overwrite the author's message while the host's own `disabled` barred the control (R11 §4.1 `lc-p8-limit` (3)), so while the host's `disabled` entry is applied, whatever else also bars the control, the host writes no custom validity and keeps the latest source value as pending; when it removes its `disabled` it restores that entry first, then compares against the control's message, now readable where `willValidate` is true, so an author error wins as usual, and only then applies the pending value, if any; the known limit covers only a fieldset-disabled control, a `readonly` control and an author `disabled`; phase (8) runs `setCustomValidity('A1')`, a host source change to `H2` and the removal of the host's `disabled`, after which the control keeps `A1`, and after the author clears it the next host source change writes the host's message. Consequence (Miguel 2026-12-09, C5 resizer): an inline height the host did not write, a user's resizer drag included (R11 §2.6), is an author change that stands until the next change of the control's content or width; the height-only `ResizeObserver` callback the drag causes is not a source change; the C5 gate runs the scripted equivalent. Consequence (Miguel 2026-12-09, C5 diagonal drag, option A): a size change that arrives together with an inline `style.width` or `style.height` write the host did not make is part of the author change, not a source change; a width change that resumes the host is a layout width change only (container or viewport), with no accompanying inline write the host did not make; native `resize` stays on both axes (ARCHITECTURE §16.2 unchanged); after a diagonal drag in default CSS only a content change or the next adoption resumes the host, because each engine writes an inline px `width` on that drag (R11 §2.6, five builds; source reads: Chromium `paint_layer_scrollable_area.cc` `Resize()`, WebKit `RenderLayer.cpp:3298`, Firefox `XULResizerElement.cpp:307-311`); the C5 gate, in three engines, runs the container-resize resume after a scripted height-only write and after a vertical-only drag, and the diagonal drag with the Playwright mouse to a content-change resume, and release restores the re-capture. Consequences (main session 2026-12-09): on every resume the host first captures the entry's current value as the author's, as on adoption, then applies its own by the entry's precedence, so an author `aria-label` or `aria-description` that is still set stands and the host writes again only after its removal, which the gate's phase (3) runs as a set and a removal; release, disconnect and fallback restore that capture; release and disconnect also remove the host's `reset` listener on `control.form` and its observers and listeners on the control, and phase (5) asserts that the first host dispatches nothing for the moved control; adoption is a `slotchange` that assigns a control the host has not adopted, or a connect or reconnect of a host whose slotted control it has not adopted since its last release, so a first render adopts once; while no control is adopted, the forwarding setters store Field's list and write nothing, and adoption applies the stored list after its capture, which the C6 move gate's `<line-input>` case proves (R11 §2.3); an empty captured `aria-labelledby` or `aria-describedby` is restored with `removeAttribute` then `setAttribute(…, '')`, because WebKit keeps either list after a bare `setAttribute` (R11 §2.1, §2.7), and the lifecycle gate adopts a control that already carries both empty attributes and asserts, after release and disconnect, that no element is still referenced, through Playwright's name computation and, for the described-by list, a getter read-back in Firefox and WebKit and CDP in Chromium; Field writes `null` to a control's lists when the control leaves its default slot and on Field's disconnect, only on elements it wrote to, which ends an SD6 host's forwarding, writes both lists again on its own connect, because a move of the Field with its control fires no `slotchange`, and writes on a custom-element control only once it is defined, and then only if the element is still its slotted control and Field is still connected, re-reading the control's whole state in the same continuation (§6.C.2 C6), which the C6 removal-before-definition and C7 `<line-fieldset>` gates prove; F1's label writer owns, for its three entries, capture at adoption and at each resume, the stop on an observed author change, a release step, and the marking of its own writes (§6.F.1). Consequences (main session 2026-12-09, from R11): own writes are marked with `takeRecords()` (pending records go to the author path, the write runs, the records it produced are discarded), because a flag around the write cannot mark records that arrive after its call stack unwinds (R11 §2.1, §2.7, §5 G11); at a connect before the first render the host finds the control among its light-DOM children with no `slot` attribute, and adoption is not delayed (R11 §5 G12); Field writes `null` for a list with no element, an empty array counts as no forwarding, and an emptied Field is a `slotchange` that leaves its `label` and `hint` slots with no element (R11 §5 G13); Field finds an SD6 host's slotted control as the first light-DOM child `<input>`, `<textarea>` or `<select>` with no `slot` attribute, which works before definition, so the `whenDefined` continuation re-collects no SD9 targets (R11 §3.5 `field-no-recollect`, §5 G14); an author removal of the captured `aria-labelledby` while the host writes a list stops the name list until the next adoption, which phase (3) runs (R11 §5 G15); phase (5)'s dispatch check moves to an enabled second host with no `custom-validity`, because with the disabled one `fill` cannot run and the check could not fail (R11 §5 G5); a `ResizeObserver` callback is part of an author change when the inline `width`, or an inline `height` the host did not write, differs from the value seen at the previous callback (R11 §5 G7), and C5 (a) adds a height-only resize with no inline write (R11 §5 G8); C5 (b) and (c) drag in Chromium, Firefox and macOS WebKit on a recorded macOS run (§7.6), Linux WebKit runs their scripted equivalent, and the WebKit drag margins and the leftover `style=""` are engine effects release leaves (R11 §2.6, §2.9, §5 G9); the C7 gate reads Field's writes on the `<line-fieldset>` host (R11 §5 G10). Consequences (main session 2026-12-09, round 29): Field applies that lookup only to a slotted element whose tag name, compared as a string with no import, is `line-input`, `line-password-input` or `line-textarea`, and treats any other custom element as a `FormControl` host, so a family's own light-DOM machine input, such as Select's hidden `<select>`, is never taken for its control; a C11 cross-gate in whichever of C6 and C11 merges second shows Field around `<line-select>` clearing `data-error` after `form.reset()`; release and disconnect also disconnect C5's `ResizeObserver`, and no C5 height write lands after them (SD32); C5 observes the content box, and the C5 (a) padding step asserts that the test's observer saw a callback; phase (5)'s disabled second host keeps its custom validity pending, so the moved control's `validity.customError` reads false there; phase (8) adds the order run: adopt with the host enabled so it writes `H1`, `host.setAttribute('disabled', '')`, `control.setCustomValidity('A1')`, then a release by slot change while disabled, or `custom-validity` set to `H2` and `disabled` removed, each expecting `A1`, which a host that compares before restoring `disabled` fails; the order run and the lookup held in six builds and their mutants were caught (R11 §7.2 steps 3 and 4, §7.3 `cv-compare-before-restore`, `field-lookup-unrestricted`). Consequence (main session 2026-12-09, R11 §7.4 G19): when one host update carries both a `disabled` change and a `custom-validity` change, the host applies the `disabled` restore before it compares or writes custom validity; the order run's case (ii) runs twice, with `await host.updateComplete` between the two host writes, which catches a compare-before-restore host in six builds (R11 §7.2 `ad-p8-order` (4)), and with both writes in the same task, which checks this rule, passed in six builds and cannot catch that host (R11 §7.2 `ad-p8-order` (5)) `[INFERENCE: no mutant of the within-update order ran]`; both expect `A1` | Per-case lists of each write and each trigger, which coherence review rounds 20 to 24 kept finding incomplete; for fork 1, (a) resuming only on the next adoption, which leaves a disabled host with an enabled control for the rest of the adoption, and (c) resuming when the author's value is removed, which undoes an author change that is itself a removal; for custom validity, the host's non-empty message winning, which a barred control's empty `validationMessage` made undecidable; for the diagonal drag, restricting the slotted textarea to `resize: vertical`; for the barred source change (R11 §6 Q3), a host that does not write while any barring holds; for the host-disabled source change, (a) recording the overwrite in the known limit; for the lookup's scope, a C11 rule that no page-tree machine input is an unslotted direct child of the host; for the order within one update, a gate that always awaits between the two writes | ARCHITECTURE §9 `:502`, `:513`, `:522`, §16.2 `:1574`; MANIFESTO `:45`, `:47`; HTML, the `validationMessage` getter; R3 §3.2, §3.3, §3.5; R11 §2.1–§2.9, §3.5, §4.1, §5 G3–G15, §6 Q3–Q10, §7.2–§7.4 G19; §10 SD6, SD27, SD30, SD32, SD44, SD46; §4.2; §6.F.1; §6.C.2 C1, C2, C5, C6, C7, C11; §7.7.1; coherence review round 24, ARCHITECTURE lens finding 1 and Miguel's ruling on it; round 25, ARCHITECTURE lens findings 1, 2, 3 and 5 and research lens findings 1 to 7 and 15; round 26, ARCHITECTURE lens findings 1 and 2 and research lens findings 1 and 2; round 27, ARCHITECTURE lens findings 1, 4 and 5 and research lens findings 1, 2 and 3; round 28, ARCHITECTURE lens finding 1 and minor 3, research lens finding 1 and plan↔PRD lens finding 1; round 29, ARCHITECTURE lens finding 1 and minor 2, research lens finding 3 and minors 1, 2 and 4 | Coherence reviews rounds 20 to 29 and R11, row 01-Z34; decision, Miguel 2026-12-04; fork 1 and the custom-validity, restore-order, host-disabled deferral, resizer and diagonal-drag consequences, Miguel 2026-12-09; the other consequences, main session 2026-12-09 | Approved — Miguel 2026-12-04; fork 1 (b) Miguel 2026-12-09 |

### 10.2 Coverage of plan §5.5 and the (B) list

Every question plan §5.5 and its (B) list leave to this spec (`docs/plans/02-plan-essential-forms.md:463-542`), with
the place that answers it. "Rule" is a rule this spec states from evidence; "SDn" is a §10.1 row; "Deferred" names the
row and gate that settle it; "Miguel" is an action outside the documents (plan §10.1); "Decided" is a D-decision.

**Counts.** Plan §5.5, 9 items: SD 7, Deferred 2. The (B) list, 87 items: Rule 57, SD 24, Deferred 4, Miguel 1,
Decided 1. In all, 96 items: Rule 57, SD 31 (27 distinct rows), Deferred 6, Miguel 1, Decided 1. SD24, SD26–SD30,
SD32–SD38, SD40–SD44, SD46–SD48, the `reset.css` rule, the R10 Q4 rule and the R11 Q12 rule answer questions outside the plan's list, the last
rows of the table, with the 15 R11 questions (R11 §6 Q1–Q12, §7.5 Q13–Q15), answered by SD6, SD32, SD43, SD48 and one
rule, rows those counts already include. Twenty more rows outside the plan's list map R6–R10 questions that a
post-research decision of row 01-Z29 (D1–D33) already answers (Decided); R8 §6 item 9 and R9 §6 Q8 have no row, because no decision or spec
section answers them as asked.

| Item | Question | Answer | Where |
|---|---|---|---|
| §5.5-1 | The shared layer's API; Zag's inner input kept out of the form | SD1, SD2; the shadow root keeps the input out (rule) | §6.F.1 |
| §5.5-2 | The error-after-interaction state | SD4 | §6.F.1 |
| §5.5-3 | The surface rule for form controls in a host form | SD17 | §6.G.4 |
| §5.5-4 | Select's listbox layer and placement | SD14; the `popover` layer is a rule | §6.C.2 C11 |
| §5.5-5 | Radio Group and Toggle Group item tags; the R1 P3 gate | SD13; the gate is a rule | §4.2; §6.C.2 C9, C12 |
| §5.5-6 | A control size scale | SD11 | §6.C.1 |
| §5.5-7 | Each control's static fallback and what it submits | Deferred: each C row names its template under the §6.C.1 rule; C4 returns to Miguel if it needs a native date input | §6.C.1; §6.C.2 |
| §5.5-8 | RTL, touch and pointer for the custom machines | Deferred: the C1, C2, C3, C5 and C6 gates under the §6.C.1 rule | §6.C.1 |
| §5.5-9 | Consumer-supplied labels of internal parts | SD10 | §6.C.1 |
| R1 Q3 | Trusted `input` and Select's composed `change` under rule C3 | Rule: `input` passes, documented per component; Select's `change` is stopped, with a C11 gate | §6.F.1 Events; §6.C.2 C11 |
| R1 Q6 | Switch `role="switch"` | Rule, with a gate | §6.C.2 C10 |
| R1 Q7 | Number Input attribute format and the `valueAsNumber` event | Rule | §6.C.2 C14; §6.F.1 |
| R1 Q8 | Multi-value submission; `null` without `name` | Rule | §6.F.1 Form value |
| R1 Q9 | zag#3239 | Rule, with a gate | §6.C.2 C9 |
| R1 Q10 | PasswordInput hidden on owner reset and submit | Rule, with a gate | §6.C.2 C2 |
| R1 Q11 | The shared-layer API | SD1 | §6.F.1 |
| R1 rec 1 | `id` and `getRootNode` in every props function | Rule | §6.F.2 |
| R1 rec 8 | Number Input applies its initial value once | Rule | §6.C.2 C14 |
| R1 rec 4, R9 Q5 | Zag's fieldset tracking inert or overridden | Rule: inert in a shadow root; in the light-DOM families overridden, because it cannot stay inert there, and the row returns to Miguel if the override does not take effect, per the C9 and C11 gates | §6.F.1 Disabled; §6.C.2 C9, C11 |
| R1 Q12 | Tier inputs | Decided: D15; PasswordInput Custom (2026-11-27) | §4.2 |
| R2 Q4 | What sets the error-after-interaction state; its name | SD4 | §6.F.1 |
| R2 Q5 | What "restore where supported" proves | Rule | §6.F.1 Acceptance; §7.6 |
| R2 Q6 | The identity-stamped string state | Rule; the upstream report of the Firefox misroute is Miguel's (plan §10.1; §8) | §6.F.1 Restore |
| R2 Q8 | Composed line form controls stay in light DOM | Rule | §6.C.1 Composition |
| R2 Q9 | Validation messages | SD3 | §6.F.1 Validity |
| R2 Q10 | The `form-associated.ts:48` comment | Rule | §4.1; §6.F.1 |
| R2 Q11 | x86_64 Linux WebKit | Rule: CI before a WebKit claim | §7.6 |
| R2 Q12 | Password managers | Rule: best effort, no automated claim, with PasswordInput's author control in light DOM (§10 SD46); a manual check is Miguel's | §6.C.2 C2 |
| R2 rec 1 | Validity computed in the layer | SD3 | §6.F.1 Validity |
| R2 rec 3 | Everything reset in `formResetCallback` | Rule | §6.F.1 Reset |
| R2 Q7 | Which controls emulate implicit submission; which fields block | SD5 | §6.F.1 |
| R2 Q1 | The forms-guide warning on Firefox `:user-invalid` | Rule | §6.D.2 |
| R3 Q2 | Zag's label part rendered or replaced | Rule: no Zag `aria-labelledby` on the role element; reflection | §6.C.1 Role element |
| R3 Q3 | `<label for>` or click forwarding; the named `generic` host | Rule: Field never writes `for` (Law 5); an author `<label for>` activates natively through `delegatesFocus` or the §10 SD6 host, and names the role element through §10 SD43 when Field forwards none; the named `generic` host is a cost the forms guide states, `[INFERENCE]` until a screen-reader pass | §6.C.2 C6; §6.F.1 Field hooks; §6.D.2 |
| R3 Q4 | Event `detail` types and `composed`; which events a control emits | Rule: typed `detail.value`, bubbling, not composed; a control emits `line-input`, `line-change` and `line-validity-change`, and `line-focus` and `line-blur` are dropped, because `focusin` and `focusout` cross the shadow boundary (ARCHITECTURE §9 `:524`) | §6.F.1 Events; ARCHITECTURE §9 `:524` |
| R3 Q5 | The validity-change event name | SD7 | §6.F.1 |
| R3 Q6 | `<line-field error>` visual only or validity | SD8 | §6.C.2 C6 |
| R3 Q8 | Uniform `required`, `readOnly`, `value` reads | Rule | §6.F.1 Field hooks |
| R3 Q9 | Reference target later | Rule: not in Phase 2, with a revisit trigger | §6.C.1 |
| R3 Q10 | Host roles | Rule: roles on native elements wherever possible | §6.C.1 |
| R3 Q11 | Engine-tree assertions; the private WebKit path | SD31; the WebKit path is Miguel's | §7.3; §6.P.6 |
| R3 Q12 | Slotted label text | Rule | §6.C.1 |
| R3 Q13 | Linux x86_64 check | Rule | §7.6 |
| R4 Q5 | The family part and props split; whether `line-select-content` carries `popover` | SD12; `popover="manual"` on `line-select-content` is a rule | §6.C.1; §6.C.2 C11 |
| R4 Q6 | Implicit anchor or popper; RTL; dialog stacking | SD14, with C11 gates, the dialog case included | §6.C.2 C11 |
| R4 Q7 | The zag#3088 remedy's location | SD15 | §6.C.2 C11 |
| R4 Q8 | Tab trap against the APG keyboard | SD16 | §6.C.2 C11 |
| R4 Q9 | Form value through `ElementInternals`; the hidden `<select>` | Deferred: the C11 spec renders it or not after a probe; the value rule is §6.F.1 | §6.C.1 Hidden machine inputs |
| R4 Q10 | The surface render root | Rule: light DOM; the focus-outside remedy covers any shadow root | §6.C.1; §6.C.2 C11 |
| R4 rec 7 | The required Select tests | Rule | §6.C.2 C11 gates |
| R5 Q2 | ISO form value, empty while incomplete | Rule | §6.C.2 C4 |
| R5 Q3 | Range through component validity; time bounds | Rule | §6.C.2 C4 |
| R5 Q4 | IME and digit normaliser | Rule, with a gate | §6.C.2 C4 |
| R5 Q5 | "Empty" and the live region | SD39: C4 creates the region in its shadow root and announces consumer text; the C4 gate before approval (§11.1 Q1) | §6.C.2 C4 |
| R5 Q6 | iOS VoiceOver pass | Miguel (plan §10.1), before DateInput ships; C4 does not merge until Miguel has decided | §6.C.2 C4 |
| R5 Q7 | Screen-reader verification | Rule, with a gate: segment `value` in the Chromium CDP tree, `valuetext` recorded as the observed `""`, a gap; the desktop screen-reader pass is Miguel's decision (plan §10.1 `:733-734`) | §6.C.2 C4 |
| R5 Q9 | A2UI flag defaults | SD21 | §6.G.8 |
| R5 Q12 | Range selection out of Phase 2 | Rule | §2 |
| R5 Q13 | DateInput's static fallback | Deferred: the C4 gate | §6.C.2 C4 |
| R5 rec 9 | `createCalendar` as an opt-in | Deferred: the C4 spec picks the mechanism; the Gregorian default is a rule | §6.C.2 C4 |
| R6 Q1 | The surface rule, Button included | SD17 | §6.G.4 |
| R6 Q3 | Checks to the validity message, warnings, required indicator | SD18 | §6.G.7 |
| R6 Q4 | First-render error against the interaction state | Rule: validity at once, shown after interaction (D13) | §6.G.7 |
| R6 Q6 | Value adapters | SD19 | §6.G.3; §6.G.8 |
| R6 Q7 | The ChoicePicker matrix; when Select renders | Rule | §6.G.8 |
| R6 Q8 | `validationRegexp`, `obscured` autocomplete, security review | SD20, SD45 | §6.G.7; §6.C.2 C2 |
| R6 Q9 | Missing labels | Rule: `MISSING_ACCESSIBLE_NAME` | §6.G.7 |
| R6 Q10 | Slider `step` default and rounding | Rule: the G8 stop formula and tolerance, with the C13 gate | §6.G.8; §6.C.2 C13 |
| R6 Q11 | ISO forms per flag | SD25 | §6.G.8 |
| R6 Q15 | The `web_core` pin AM, 0.18.0 since §12 AM-001 | Rule | §6.G.1 |
| R7 Q5 | The `:not(:defined)` warning | Rule | §6.D.2 |
| R7 Q6 | An SSR-tolerant authoring rule | SD22 | §7.8 |
| R7 Q7 | Lazy `line-core` sheets | Rule: out of Phase 2 | §2 |
| R7 Q8 | SSR rows for Avatar, AvatarGroup, Badge | Rule: none; R7 is the record | §2 |
| R7 Q9 | Hydrate-support docs | Rule | §6.D.2 |
| R7 Q10 | Framework notes | Rule: documentation only | §6.D.2 |
| R7 Q12 | R1 and R2 probes on the slotted-native anatomy | Rule | §6.C.2 C1 |
| R7 Q2 | Input and Textarea hosts and `formAssociated`; rule C4 to the slotted control | SD6; `setCustomValidity()` is a rule | §6.C.2 C1 |
| R8 §6 item 1 | Independent entries and tags | Rule | §4.2 |
| R8 §6 item 2 | Item tag names | SD13 | §4.2 |
| R8 §6 item 7 | The report's baseline row and comment | Rule: keep `export *`, correct the comment | §6.P.1 |
| R8 §6 item 11 | A derived CDN import map | Rule | §6.P.3 |
| R8 §6 item 12 | Shared wrappers for Range Slider and Segmented Control | Rule: no Phase 2 action; a later wrapper goes to `src/shared/` (Phase 1 spec AM-002) | §4.2 |
| R9 Q2 | Where `reset.fieldset.css` applies | Rule, with the C7 gate | §6.C.2 C7 |
| R9 Q3 | Non-form-associated controls under a disabled Fieldset | Rule: Phase 1 spec SD36 stands | §6.C.2 C7 |
| R9 Q4 | The layer owns the disabled state and never writes the host's `disabled` | Rule | §6.F.1 Disabled |
| R9 Q6 | Field learns fieldset-disabled | SD9 | §6.C.2 C6 |
| R9 Q9 | The disabled assertions | Rule | §6.F.1 Acceptance; §7.6 |
| R9 Q10 | A CI run before WebKit claims | Rule | §7.6 |
| R10 Q5 | The control mapping | Rule | §6.S.1 |
| R10 Q6 | The auto-pair source | SD23 | §6.S.1 |
| R10 Q7 | CSS delivery | Deferred: the S1 implementer records it (Phase 1 spec SD73 precedent) | §6.S.1 |
| R10 Q8 | Query string and first-paint script | Rule: query string from the panel form; the first-paint script is the implementer's | §6.S.1 |
| R10 Q9 | Controls inside or outside the themed scope | Rule: outside | §6.S.1 |
| R10 Q11 | Requirements for the component specs | Rule | §6.C.2 C9, C11, C12, C13 |
| R10 Q12 | The showcase's axe combinations and baselines | Rule: every accent with its auto-pair gray, no exclusion, the preview paints no `-text-low` text on `gray-1` or `gray-2` | §6.S.1 |
| R6 Q2 (outside the plan's list) | Write-back timing | Decided: D24 | §6.G.3 |
| R6 Q5 (outside the plan's list) | Field wrapping of the form types | Decided: D26 | §6.G.7 |
| R6 Q12 (outside the plan's list) | The agent Button and its checks | Decided: D27 | §6.G.5 |
| R6 Q14 (outside the plan's list) | v1.0 Text headings | Decided: D28 | §6.G.6 |
| R7 Q1 (outside the plan's list) | Law 8 anatomy for Input and Textarea | Decided: D1 | §6.C.2 C1 |
| R7 Q3 (outside the plan's list) | Law 5 and author light DOM | Decided: D4, with the Z29 review round 1 Law 5 scope | §7.7 |
| R7 Q4 (outside the plan's list) | Select's no-JavaScript path | Decided: D2 | §6.C.2 C11 |
| R7 Q11 (outside the plan's list) | MANIFESTO `:68` and consumer-run SSR | Decided: D7 | §7.8 |
| R8 §6 item 3 (outside the plan's list) | The slot wording | Decided: D6 | §4.2 |
| R8 §6 item 4 (outside the plan's list) | Rule or list in ARCHITECTURE §12 | Decided: D6 | §4.2 |
| R8 §6 item 5 (outside the plan's list) | What the soft target counts for pre-built components | Decided: D21 | §6.P.1; §7.4 |
| R8 §6 item 6 (outside the plan's list) | The unit | Decided: D21 | §7.4 |
| R8 §6 item 8 (outside the plan's list) | `@internationalized/date` | Decided: D22 | §6.C.2 C4 |
| R8 §6 item 10 (outside the plan's list) | Zag version alignment | Decided: D23 | §4.2; §6.D.3 |
| R9 Q1 (outside the plan's list) | Fieldset shape | Decided: D19 | §6.C.2 C7 |
| R9 Q7 (outside the plan's list) | The plan's ancestor-`fieldset` criterion | Decided: D19 | §6.C.2 C7; §9.1 |
| R10 Q1 (outside the plan's list) | Showcase scope | Decided: D31 | §6.S.1 |
| R10 Q2 (outside the plan's list) | Showcase placement | Decided: D31 | §6.S.1 |
| R10 Q3 (outside the plan's list) | Theming target | Decided: D31 | §6.S.1 |
| R10 Q10 (outside the plan's list) | Sequencing of the S row | Decided: D31 | §6.0; §6.S.1 |
| R6 Q13 (outside the plan's list) | The v1.0 `line` catalog id | SD24 | §6.G.2 |
| Coherence review round 1, ARCHITECTURE lens finding 2 (outside the plan's list) | A tag name that is also an event name in the isolation scan | SD26 | §7.5 |
| Coherence review round 4, research lens finding 3 (outside the plan's list) | Pages with reflected references outside a Field, and the Firefox crash | SD27 | §6.C.1; §7.6 |
| Coherence review round 4, ARCHITECTURE lens finding 2 (outside the plan's list) | A `line` catalog node of Input, Textarea or Fieldset and its native control | SD28 | §6.G.3; §6.G.4 |
| ARCHITECTURE §14.10 `:1345` (outside the plan's list) | Whether `reset.css` gains a rule for the slotted control of Input, Textarea and PasswordInput (§10 SD46) | Rule | §6.C.2 C1 |
| Coherence review round 6, ARCHITECTURE lens finding 1 (outside the plan's list) | Label and checks of a `multipleSelection` × `checkbox` ChoicePicker in a Field | SD29 | §6.G.8 |
| Coherence review round 6, ARCHITECTURE lens finding 4 (outside the plan's list) | A page-tree machine input and MANIFESTO Law 5 | SD30 | §6.C.2 C9, C11; §7.7 |
| R10 Q4 (outside the plan's list) | Contrast policy: which policy applies to the 34 failing solid pairs (R10 §6 Q4), and the `-text-low` pairs R10 §2.5 measured below 4.5:1 | Rule: row 01-Z30 brought the solid pair to 4.5:1 on all 62 hue × mode pairs, and axe runs on every accent with no exclusion; the preview paints no `-text-low` text on `gray-1` or `gray-2`; the site's link pairs go to ledger row 01-Z35; the `--line-accent-8` ring R10 §2.5 measured below 3:1 is the plan §5.7 ring gap, which row 01-Z31 closed with `--line-accent-11` (plan §8 `:684`; D30) | §6.S.1 |
| Coherence review round 8, ARCHITECTURE lens finding 1 (outside the plan's list) | Textarea auto-resize and Law 5 | SD32 | §6.C.2 C5; §7.7 |
| Coherence review round 8, ARCHITECTURE lens finding 5 (outside the plan's list) | Slider's iOS write on `<html>` | SD33 | §6.C.2 C13; §7.7 |
| Coherence review round 9, ARCHITECTURE lens finding 1 (outside the plan's list) | Zag's page-global `focus` patch | SD34 | §6.C.1; §6.C.2 C8–C11; §7.7 |
| Coherence review round 9, ARCHITECTURE lens finding 2 (outside the plan's list) | Select's dismissable-layer writes | SD35 | §6.C.2 C11; §7.7 |
| Coherence review round 9, ARCHITECTURE lens finding 4 (outside the plan's list) | Number Input's `scrubber` part | SD36 | §6.C.2 C14; §7.7 |
| Coherence review round 10, ARCHITECTURE lens finding 2 (outside the plan's list) | Zag's `style` and `id` props on a family's author elements | SD37 | §6.C.1; §6.C.2 C9, C11, C12; §7.7 |
| Coherence review round 10, ARCHITECTURE lens finding 3 (outside the plan's list) | Zag's English strings in Number Input and Editable | SD38 | §6.C.2 C14, C15 |
| Coherence review round 12, ARCHITECTURE lens finding 1 (outside the plan's list) | Consumer overrides for DateInput's placeholders, labels and "Empty" | SD40 | §6.C.1 Internal parts; §6.C.2 C4 |
| Coherence review round 13, research lens finding 2 (outside the plan's list) | `user-invalid` after a mouse toggle in Safari | SD41 | §6.C.2 C8; §6.G.7 |
| Coherence review round 13, ARCHITECTURE lens finding 1 (outside the plan's list) | Live regions and English strings of a machine C11 adds | SD42 | §6.C.2 C11 |
| Coherence review round 15, research lens finding 2 (outside the plan's list) | `<label for>` naming outside a Field | SD43 | §6.F.1 Field hooks; §6.C.3 |
| Coherence review round 15, research lens minor 5 (outside the plan's list) | The Input and Textarea host's own `disabled` | SD44 | §6.C.2 C1; §7.7 |
| Coherence review round 20, research lens finding 1 (outside the plan's list) | PasswordInput's saved password and its shape | SD46 | §6.C.2 C2; §6.F.1 Restore; §7.7 |
| Miguel's ruling on plan O1 after §10 SD46, 2026-12-04 (outside the plan's list) | The validating set's text `FormControl` control | SD47 | §6.0; §6.C.0; §6.C.2 C3, C7; §7.2 |
| Miguel's ruling on the host-write lifecycle, 2026-12-04, after coherence review round 24, ARCHITECTURE lens finding 1 (outside the plan's list) | How the C1, C2 and C5 host captures, applies and restores its writes on an adopted control | SD48 | §6.C.2 C1, C2, C5; §7.7.1 |
| R11 Q1 (outside the plan's list) | When the F1 writer re-reads after a host `aria-label` or `aria-description` change | SD43: in `updated()` for a shadow-root role element; an attribute observer for C1, C2 and C5 | §6.F.1 Field hooks |
| R11 Q2 (outside the plan's list) | How Field learns of a reset through a slotted control's `form` attribute | SD6: Field resolves the form owner through the slotted control; the host listens in the capture phase | §6.C.2 C1, C6 |
| R11 Q3 (outside the plan's list) | Custom validity while barred, and the restore order | SD48: `disabled` restored first; host-disabled deferral; the known limit | §6.C.2 C1; §7.7.1 |
| R11 Q4 (outside the plan's list) | Phase (5)'s second host | SD48: an enabled second host with no `custom-validity` for the dispatch check | §6.C.2 C1 |
| R11 Q5 (outside the plan's list) | The `ResizeObserver` loop error | SD32: the height write is deferred to the next animation frame | §6.C.2 C5 |
| R11 Q6 (outside the plan's list) | "Arrives together" in observer terms, and a height-only step with no inline write | SD48 | §6.C.2 C5; §7.7.1 |
| R11 Q7 (outside the plan's list) | The C5 drags in Linux WebKit and the WebKit margins | SD48: macOS WebKit on a recorded run, the scripted equivalent in Linux WebKit, the margins left at release | §6.C.2 C5; §7.6 |
| R11 Q8 (outside the plan's list) | Where the C7 gate reads Field's writes | SD48: on the `<line-fieldset>` host | §6.C.2 C7 |
| R11 Q9 (outside the plan's list) | `takeRecords()` marking, the connect-time lookup, an emptied Field and the name-list resume after a removal | SD48 | §6.C.2 C1, C5, C6 |
| R11 Q10 (outside the plan's list) | Field's lookup for an SD6 host's slotted control | SD48: the light-child lookup on the three SD6 tags; no re-collection in the `whenDefined` continuation | §6.C.2 C6 |
| R11 Q11 (outside the plan's list) | WebKit's stale `labels` after an `id` change | SD43: the writer resolves `<label for>` and the ancestor `<label>` itself | §6.F.1 Field hooks |
| R11 Q12 (outside the plan's list) | A method that delivers a restore before the first render | Rule: a first render held behind a promise | §6.F.1 Acceptance; §6.F.3 Acceptance |
| R11 Q13 (outside the plan's list) | The order run's case (ii) and one update with both changes | SD48: run with and without an `await`; the `disabled` restore first within one update | §6.C.2 C1 |
| R11 Q14 (outside the plan's list) | The C5 release-cancel gate's release and means | SD32: slot-change and move releases, any means that leaves no write | §6.C.2 C5 |
| R11 Q15 (outside the plan's list) | The scope of C5's frame deferral | SD32: every recompute, deferred and coalesced | §6.C.2 C5 |

---

## 11. Open Questions

### 11.1 Resolved (Miguel, 2026-11-30)

Miguel resolved the draft's questions on 2026-11-30, with his approval of SD1–SD25; he approved SD26–SD42 and the SD5
consequence on
2026-12-02, SD43, SD44, SD45 and the SD6 consequences on 2026-12-03, SD46, SD47 and SD48 on 2026-12-04, and SD48's fork 1 and five SD48 consequences on 2026-12-09, and the consequences each row's Origin records, and the main
session corrected SD40's mechanism and added consequences to SD6, SD9, SD29, SD35 and SD43 on 2026-12-03, and to SD6,
SD27, SD28, SD44, SD45 and SD46 on 2026-12-04, and to SD6, SD32, SD42, SD43 and SD48 on 2026-12-09. None is open, and
none was open when the spec was approved on 2026-12-16. The items are Q1–Q3, renumbered from
`docs/context/01-z34.md` Q1, Q3 and Q4, so they are not read as the research notes R1–R3.

- **Q1 DateInput's "Empty".** `@zag-js/date-input` 1.49.0 announces a fixed English "Empty" with no translation hook
  (R5 §2.5), and MANIFESTO Out of Scope treats dependency locale data as not bundled i18n only when the consumer can
  override it (`:66`). Resolved as (b): DateInput replaces the announcement with consumer text. Since 2026-12-02 it does
  so by overriding the machine's `announceSegmentValue` action, with the region created in its shadow root (§10 SD39;
  §6.C.2 C4). If the override does not take effect, the fallback is (a): DateInput accepts the string until upstream
  adds a `translations` key (plan §10.1), and the C4 row routes an Out of Scope sentence for `docs/MANIFESTO.md:66` back
  as a document change (§11.2 item 12). Option (c), holding DateInput until upstream adds the key, was not taken.
- **Q2 PasswordInput and restore.** Resolved as covered. PasswordInput follows the native `<input type="password">`
  and does not restore (§6.F.1 Restore; §6.C.2 C2). Plan §2.3 and §7.1 now say so (§11.2 item 11). Note (Miguel,
  2026-12-04): §10 SD46 supersedes the mechanism, a null restore state, which did not stop Chromium and Firefox from
  saving the submission value; the outcome is unchanged, because PasswordInput's control is now the author's native
  password input, which no engine saves or restores.
- **Q3 G1 and G2 before the first wave.** Resolved as accepted. G1 (`web_core` 0.18.0, §12 AM-001) and G2 (the v1.0 catalogs and
  per-version descriptor schemas) run before the first wave, so the first-wave descriptors ship in the same PR on both
  protocol versions (plan §2.4); G3 and G4 (the native-control map and the surface form rule) follow them before the
  first wave, by this row's default of 2026-12-02 (§6.0); G7, the TextField and CheckBox mapping, stays after the first
  wave. The plan §6 diagram now says so, and notes that the O4 baseline landed in Phase 1 row 01-Z14 (§11.2 item 13).

### 11.2 Document changes this spec needs

The main session lands each change whose When column names no row. A change landed in a row's first commit is that
row's `AM-nnn`, written by its accountable owner (§4.0). This branch lands items 10, 11, 13, 15, 16, 18, 19, 20, 24,
26, 28, 29, 30, 31, 33, 34, 36, 37, 38, 39, 40, 41 and 49 and the ARCHITECTURE parts of items 3, 6, 8, 9 and 27 (main
session 2026-12-14, the round 36 and 37 sweeps; items 3 and 6, round 48). A change that waits on a gate names it and
lands before the component spec
that depends on it is approved, or states that none does. A Phase 1 spec change that states what a row ships is that
row's `AM-nnn`, in its first commit, because the Phase 1 spec states the shipped contract (PROCESS §3). PRD, MANIFESTO
and PROCESS changes stay with the main session.

| # | Document and locator | Change | When |
|---|---|---|---|
| 1 | `docs/PROCESS.md:108`, `:187-188` | `:108`: "the phase spec's file-class table (Phase 1 spec §4)" points at this spec's §4.0. `:187-188`: the record comment follows the release-records contract, which this spec carries in §7.1 by citing Phase 1 spec §7.2 | The Phase 2 ledger PR (plan §4.0, §10 step 6) |
| 2 | Phase 1 spec §10 SD6 (`docs/specs/01-spec-core-primitives.md:2389`), §6.G.4 pin rule and test (`:1470`, `:1604`), §8 web_core row (`:2241`), §4.1 manifest and its notes (`:186`, `:209`), §6.P.1 install check (`:633`), each body line that states a `web_core` 0.14.0 behaviour as current (`:1335`, `:1336`, `:1364`, `:1382`, `:1486`, `:1493`, `:1498`, `:1513`, SD54 `:2437`), and each line that states a 0.14.0 thrown code or error form as what the consumer receives (§6.G.4 error form `:1497`, Acceptance `:1584`, `:1586`; SD55 `:2438`) | `@a2ui/web_core` exactly 0.18.0, with R6 §4 item 12's five items as §12 AM-001 settles them; `:209` reads six dependencies; `:1486` reflects the single report, a processing error emitted from the `errorHandler`'s wire message with its `onError` copy dropped and an error raised while nodes resolve emitted from the one `MessageProcessor.model.onError` subscription (AM-001 decision 1, refined 2026-12-16); `:1497`, `:1498`, `:1584`, `:1586` and SD55 state the wire codes, `VALIDATION_FAILED` with `web_core`'s JSON Pointer `path`, and `RECURSION_LIMIT_EXCEEDED` and `CATALOG_NOT_FOUND` in place of the 0.14.0 thrown codes (AM-001 decision 2, refined 2026-12-16); each 0.14.0 behaviour line re-cites 0.18.0 or is marked as the Phase 1 record; `:1472` (R2's spike ran on 0.14.0) stays as record | G1, as Phase 1 spec AM-129, after §12 AM-001 and before any G1 code; R6 round 2 §2.9 is the Phase 1 R1 and R2 probe re-run against 0.18.0 (§6.G.1) |
| 3 | Phase 1 spec §10 SD43, SD45, SD51, SD55, §6.G.2 (`docs/specs/01-spec-core-primitives.md:1380`, `:1391-1393`), §6.G.4 (`:1478`, `:1484`, `:1486`, `:1499`), §4.1 `exports` and its notes (`:179-184`, `:208`, `:211`, `:217-218`); `docs/ARCHITECTURE.md:1711` | The v1_0 basic id beside v0_9 (`:1380`); the versions advertised, accepted and emitted (`:1391-1393`); the v1.0 `line` catalog registered under its own id beside the v0.9 one (`:1484`; §10 SD24); `"1.0"` envelopes (`:1486`); `UNSUPPORTED_MESSAGE` for an element that is an envelope of neither accepted version (`:1499`); the `./catalog.v1_0.json` export, a fifth PRD Appendix D surface once item 27's PRD row lands (`:179-184`, `:208`; §10 SD24); the common types are public through the `v0_9` and `v1_0` barrels, both of which load Lit unbundled, and the G2 probe result for the v1_0 bundler drop (`:211`, `:217-218`, `:1478`; §6.G.2). ARCHITECTURE §17.4 (`:1711`) names both barrels, with the v1_0 drop marked `[INFERENCE]`, in v0.8.32 (round 48; the v0.8.32 revision note and AM-128 extended in place); the PRD `./catalog` row is item 27's | G2's first commit for the Phase 1 spec; the ARCHITECTURE line done in this branch, and its `[INFERENCE]` dropped by the main session once G2's probe passes; no component spec depends on it, because the descriptors' per-version schemas do not rest on the bundler drop (§6.G.2) |
| 4 | Phase 1 spec AM-081 and §6.G.4 Button block | The Button rule becomes the surface form rule for every form participant (§10 SD17) | G4's first commit |
| 5 | Phase 1 spec §6.G.4 | The agent Button disabled while its checks fail | G5's first commit |
| 6 | `docs/ARCHITECTURE.md:391`; `docs/PRD.md:175` | Drop or restate the run-time catch's `[INFERENCE]` and "not yet probed". The `:391` fallback sentence's scope, "…except Input, Textarea and PasswordInput, whose author control keeps its own value (Phase 2 spec §10 SD6, SD46)", landed in v0.8.32 (round 48; the v0.8.32 revision note and AM-128 extended in place) | The scope done in this branch; the rest after F3's gate passes all three run-time cases (§6.F.3); no component spec depends on the wording, because both lines mark the catch unprobed and F3 merges before any machine row (§6.0, step 3) |
| 7 | `docs/ARCHITECTURE.md:398`, `:647` | Drop the live-region override's `[INFERENCE]`, or, if the C4 gate falls back to the move, restore the move's wording and return to Miguel | After C4's gate (before approval, §10 SD39), and before the C4 component spec is approved |
| 8 | `docs/ARCHITECTURE.md:644`, `:1435`, `:1542` | ARCHITECTURE §15.3 names the C1 row and its per-engine gate as the place that states Input's detection (ARCHITECTURE v0.8.31), and says no component claims detection in Firefox or WebKit, which have no automation hook (round 44; §6.C.1); the §16.2 autofill strategy cell says the same (round 47). After C1's gate, `:1435` and §13.3's Input entry (`:644`) state the Chromium result, with the v0.8.x revision note and a Phase 1 spec `AM-nnn` that realigns ARCHITECTURE as AM-128 does (PROCESS §3) | ARCHITECTURE parts done in this branch; the Chromium result after C1's autofill-detection gate (§6.C.2 C1 Gates), in the C1 row; no component spec depends on it, because `:644` and `:1435` already defer to that gate. The PRD part is item 46 |
| 9 | `docs/ARCHITECTURE.md:1502` | §16.2 Number Input says the `FormControl` layer computes the validity and the machine drives stepping (§10 SD3), and names the C14 out-of-range gate (ARCHITECTURE v0.8.31). "The Phase 2 spec confirms the `inputmode` in three engines" becomes the confirmed fact once the C14 `inputmode` gate passes, with the v0.8.x revision note and a Phase 1 spec `AM-nnn` that realigns ARCHITECTURE as AM-128 does (PROCESS §3) | Validity part done in this branch; the `inputmode` part after the C14 `inputmode` gate (§6.C.2 C14 Gates), in the C14 row; no component spec depends on it, because `:1502` already defers to that gate |
| 10 | `docs/ARCHITECTURE.md:14`, `:428`, `:511`, `:614`, `:1637`; `docs/specs/01-spec-core-primitives.md:2625` | Name the Input, Textarea and PasswordInput host shape (SD6, SD46), the validity-change event (SD7), the item tags (SD13), the family host that applies each part's props (SD12) and C1's validity mechanism (§6.C.2 C1), which these lines left to this spec; the v0.8.32 revision note and AM-128 extended in place (main session 2026-12-14) | Done in this branch |
| 11 | `docs/plans/02-plan-essential-forms.md:121`, `:124-125`, `:635-636` | §2.3 and §7.1: state restore follows the native counterpart, so PasswordInput, like a native `<input type="password">`, restores nothing (§11.1 Q2) | Done in this branch |
| 12 | `docs/MANIFESTO.md:66` | An Out of Scope sentence on a dependency string with no override, only if the C4 gate shows DateInput cannot replace "Empty" (§11.1 Q1) | The C4 row routes it back, if needed, after the C4 gate (before approval) and before the C4 component spec is approved |
| 13 | `docs/plans/02-plan-essential-forms.md:614-615` | §6 diagram: G1, G2, G3 and G4 (the `web_core` pin, the v1.0 catalogs, the native-control map and the surface form rule) before the first wave; the O4 baseline landed in Phase 1 row 01-Z14 (§11.1 Q3) | Done in this branch |
| 14 | `docs/PRD.md:139`, `:196`, `:221`, `:1823`, `:1832-1834`, `:1839-1841`; `docs/MANIFESTO.md:33`; `docs/ARCHITECTURE.md:1742-1743` | The renderer and `line-icons/a2ui` leave preview: a PRD revision-log entry with ARCHITECTURE and MANIFESTO aligned (PROCESS §3); `:196` reads "A2UI v0.9.1 and v1.0 through `@a2ui/web_core`" (D25); the Appendix D Declarative tier names A2UI v1.0 beside v0.9.1, and the Status cells of `./a2ui`, `custom-elements.json` and `line-icons/a2ui` leave "Preview" | At the phase exit, G9 or Z1, after G9 merges (§6.G.9); no component spec depends on it |
| 15 | `docs/ARCHITECTURE.md:1270` | §14.8 gains the `user-invalid` row (`data-user-invalid`, `:state(user-invalid)`), with the per-engine `:user-invalid` note (§10 SD4); ARCHITECTURE v0.8.31, whose revision note and row move the live ARCHITECTURE locators of this spec and the plan, realigned in this branch | Done in this branch |
| 16 | `docs/specs/01-spec-core-primitives.md:3`, `:9`, `:2624` | The Status and Source Architecture lines name v0.8.31 and AM-127 (superseded on `:3` and `:9` by item 20), whose row records that the spec cites no ARCHITECTURE line outside §12, so nothing else moves | Done in this branch |
| 17 | `docs/specs/01-spec-core-primitives.md:2170` | §7.5, the Isolation scan row: a tag that is also an event name is matched only in tag contexts (§10 SD26), through an `AM-nnn` with trigger `decision` (Miguel, 2026-12-02) | C1's first commit, because C1 adds the `./input` row; the tag-context `tagPattern` holds whether or not another bundle carries `line-input` yet (§7.5; §10 SD26; main session 2026-12-14) |
| 18 | `docs/plans/02-plan-essential-forms.md:722-723`, `:733-734` | §10.1 adds a tenth action: decide a desktop screen-reader pass for DateInput's live region, its "Empty" replacement and segment values (R5 §6 Q7); since §10 SD39 the action names the region in DateInput's shadow root, not a moved one | Done in this branch |
| 19 | `docs/ARCHITECTURE.md:3`, `:14`, `:1574`, `:1650`, `:1658`, `:1691` | §17.3 adds the native-control map with the Fieldset children and name clause (§10 SD28), the drift-test exception for it, bounded by the §10 SD45 allowlist, and the naming exceptions for CheckBox and the `multipleSelection` × `checkbox` ChoicePicker (§10 SD29); §16.2 names Textarea's own height-only resize (§10 SD32); ARCHITECTURE v0.8.32, whose revision note and field move the live ARCHITECTURE locators of this spec and the plan, realigned in this branch, and whose Date header reads 2026-12-02/16 | Done in this branch |
| 20 | `docs/specs/01-spec-core-primitives.md:3`, `:9`, `:2625` | AM-128: the Status and Source Architecture lines name v0.8.32; that spec cites no ARCHITECTURE line outside §12 | Done in this branch |
| 21 | Phase 1 spec §6.G.1 Fields (`docs/specs/01-spec-core-primitives.md:1317`) and its binding-map row (`:1324`), §6.G.3's walker accessibility rule (`:1417`), §6.G.4's Law 5 reading (`:1481`) and accessibility exception list (`:1526`), and §6.G.5 Contract and Acceptance (`:1615`, `:1625`); `packages/line-genui/src/catalog/tools.ts:145-153` | The descriptor gains the native-control map and the binding map's live-event member (D24); the `nativeControl` `HostNaming` kind joins the exception list, and the walker's `takesAccessibility` takes it as carrying `accessibilityLabel` and `accessibilityDescription`, which the controlled tier applies to the native `<fieldset>`; the G3 tool docs state that a `line_input`, `line_password_input` or `line_textarea` parameter the native-control map binds, and the `disabled`, `<legend>` text, `accessibilityLabel` and `accessibilityDescription` of `line_fieldset`, go on the native element the app creates in the host's slot, and that the app writes the map's fixed attributes on it at creation (`type="password"` and the `autocomplete` token the C2 security review sets, if any); the drift test checks a prop the native-control map binds against a fixed list of the native element's members (§6.G.3; §10 SD28; ARCHITECTURE §17.3 `:1658`); the native-control map binds only the §10 SD45 allowlist, and the drift and schema test fails a descriptor that binds anything else, after Phase 1 spec AM-081; the map's fixed-attributes member holds only PasswordInput's `type="password"` and one `autocomplete` token, which the surface writes once, at creation and before append, and never binds, and the test accepts these fixed values (§10 SD45, SD46); §6.G.4's Law 5 reading says, as ARCHITECTURE §17.4 `:1713` does, that no other code mutates the surface's DOM except the documented Law 5 writes of the components it renders (§7.7; main session 2026-12-14); through an `AM-nnn` with trigger `decision` (Miguel, 2026-12-02; SD45, Miguel 2026-12-03; SD45 and SD46 consequences, 2026-12-04) | G3's first commit |
| 22 | Phase 1 spec §4.6 manifest (`docs/specs/01-spec-core-primitives.md:438-441`) | `@websublime/line-testing` gains `./form-control`, the F1 test element (§4.5), through an `AM-nnn` with trigger `decision` (Miguel's AM-055 precedent, applied by row 01-Z34 on 2026-12-02) | F1's first commit |
| 23 | `docs/ARCHITECTURE.md:1392`, `:1393` | §15.1 assumes machine inputs sit in a shadow root; align the Radio entry of the Checkbox, Radio and Switch row (`:1392`) and the Select entry of the Slider, Select and DateInput row (`:1393`) with the page-tree mechanism the C9 and C11 gates pick for the light-DOM families (§6.F.1 Form value; §10 SD30); whether a component renders its hidden input at all is item 41's | After the C9 item-shape gate and the C11 hidden-`<select>` probe, both before approval, and before the C9 and C11 component specs are approved |
| 24 | `docs/plans/02-plan-essential-forms.md:153-154`, `:620` | §2.4 cites ARCHITECTURE §17.7 (`:1742-1743`) as its only ARCHITECTURE source for the preview; §6 takes P4 out of the exit chain, carried forward to Phase 3 if Playwright 1.66 has not shipped, as `00-Z29` was (plan §1.2) | Done in this branch |
| 25 | Phase 1 spec §6.G.4 (`docs/specs/01-spec-core-primitives.md:1518`, `:1594`) | A v1.0 Text heading marker renders as `<h1>`–`<h5>` without the `markdownRenderer` hook (D28; §6.G.6), through an `AM-nnn` with trigger `decision` | G6's first commit |
| 26 | `docs/plans/02-plan-essential-forms.md:78` | §2.1: Textarea takes its own height-only resize, not the `@zag-js/auto-resize` helper (§10 SD32) | Done in this branch |
| 27 | PRD Appendix D, Packages and subpaths (`docs/PRD.md:1830-1835`); `docs/ARCHITECTURE.md:14`, `:1663`; `docs/specs/01-spec-core-primitives.md:2625` | A PRD row for `@websublime/line-genui/catalog.v1_0.json`, the emitted v1.0 `line` catalog, under the normal policy, and ARCHITECTURE §17.3 names that file beside `catalog.json` (§7.1; §10 SD24); the `./catalog` row (`:1830`) names the `@a2ui/web_core/v0_9` and `@a2ui/web_core/v1_0` barrels it imports, both of which load Lit unbundled, as ARCHITECTURE §17.4 `:1711` does since round 48 (§6.G.2; §11.2 item 3); a PRD revision note, with the live plan and spec locators realigned, and one spec `AM-nnn` (PROCESS §3) | ARCHITECTURE part done in this branch, in place in v0.8.32 with its revision note and AM-128 (main session 2026-12-14); the PRD part in the G2 PR, by the main session |
| 28 | `docs/plans/02-plan-essential-forms.md:62` | §1.2 cites `docs/specs/0002-button.md:357` (was `:356`, the `variant` row), where the `custom-validity` convention sits | Done in this branch |
| 29 | `docs/plans/02-plan-essential-forms.md:117`, `:125`, `:636`, `:686`, `:733-734` | §2.3: `required` wherever the native counterpart honours it (§10 SD3); `:125` cites §11.1 Q2; §7.1's Input and Textarea criterion adds "(rule C4 after upgrade only)", mirrored in §9.1; §8 names DateInput's override of §10 SD39, with the move as its fallback, and §10.1 names the region in DateInput's shadow root | Done in this branch |
| 30 | `docs/ARCHITECTURE.md:14`, `:398`, `:647`; `docs/specs/01-spec-core-primitives.md:2625` | §6 and §13.3: DateInput creates its live region in its shadow root through overrides of the machine's effect and action, with the move as the fallback (§10 SD39); `:398` names the call `createLiveRegion({ level: "assertive", document, root })`; the v0.8.32 revision note and AM-128 extended in place | Done in this branch |
| 31 | `docs/ARCHITECTURE.md:14`, `:1271`, `:1282`; `docs/specs/01-spec-core-primitives.md:2625` | §14.8: the `valid` row's cells read "not reflected (Phase 2 spec §6.F.1)" and the note says only the invalid state is reflected, because the `FormControl` layer and Phase 1 Button reflect only `invalid` (rule C4 `:1637`; `button.ts:344`); Phase 2 adds no `data-valid`; the v0.8.32 revision note and AM-128 extended in place | Done in this branch |
| 32 | Phase 1 spec §6.G.3 and the prop rule (`docs/specs/01-spec-core-primitives.md:1338`, `:1404`), §10 SD47, SD48 (`:2430-2431`); `packages/line-genui/src/catalog/tools.ts:91`, `:161` | The frontend-tool walker gains `string[]` and `number[]` literal kinds (ARCHITECTURE §17.2 rule C1 `:1634` lists both), through an `AM-nnn` with trigger `decision`; today `literalType` throws for any other common type | The first commit of the first row that ships an array prop (C12, or an earlier one) |
| 33 | `docs/plans/02-plan-essential-forms.md:3`, `:33-35`, `:74`, `:75`, `:78`, `:93-94`, `:121-126`, `:135`, `:237`, `:289-291`, `:352`, `:363-366`, `:548-549`, `:553`, `:611`, `:614-615`, `:635`, `:636`, `:642`, `:661`, `:744` | §2.1: PasswordInput's form participation is the author's slotted `<input type="password">`, with a host form-associated for its callbacks only (§10 SD46), and the Input and Textarea rows say the same of their hosts (§10 SD6); §1 fact 1 and §4.0 count ten form participants through `ElementInternals`, with PasswordInput beside Input and Textarea as slotted controls; §2.3 and §7.1: Input, Textarea and PasswordInput prove the contract through the slotted control, and §2.3 and §7.1 put PasswordInput's no-restore clause with that criterion; §2.4 names the `<input type="password">` TextField creates for `<line-password-input>`; §4.5 and §7.3: the forms guide covers PasswordInput's slotted control; §5.3: a claim scoped to macOS WebKit holds on a recorded macOS run (§10 SD41; §7.6); §7.1: "Every story of every Phase 2 component" has a baseline; O1's Resolution, §2.1, §5.6, the D1 row, the §6 intro and diagram and the §11 O1 row name SearchInput as the validating set's text control (§10 SD47); the Status note | Done in this branch |
| 34 | `docs/ARCHITECTURE.md:14`, `:411`, `:419`, `:428`, `:442`, `:513`, `:522`, `:645`, `:769`, `:812`, `:855`, `:1188`, `:1189`, `:1282`, `:1318`, `:1345`, `:1367`, `:1373`, `:1383`, `:1435`, `:1550`, `:1588`, `:1593`, `:1637`, `:1638`, `:1650`, `:1680`; `docs/specs/01-spec-core-primitives.md:2625` | PasswordInput's control is the author's `<input type="password">`, slotted in light DOM (§10 SD46): §7 form participation and native validation, §8 tier, §9 role element, §13.3 entry, §14.4 `reset.input.css` heading and password-reveal comment (the reveal rules marked as serving no Phase 2 component) and, since round 47, `reset.button.css` heading, both headings completed from the §14.7 mapping in round 50, §14.7 mapping (PasswordInput joins the SplitButton row, `common` and `button`), §14.8 `:invalid` note, §14.9 `delegatesFocus`, §14.10 consumer styling, §15.1 tables, §16.2 password managers (`:1550`) and the §16.3 summary (`:1588`, `:1593`), with no saved form state only while hidden, because the reveal returns to `password` on submit, `pagehide` and reset, and release, disconnect and fallback restore the captured `password` (§6.C.2 C2; §10 SD48), §15.3 autofill, §17.2 rules C4 and C5, §17.3 native-control map, with its fixed-attributes member (§10 SD45), and TextField row; §8 also names SearchInput as the validating set's text control (§10 SD47); the v0.8.32 revision note and AM-128 extended in place | Done in this branch |
| 35 | `docs/PRD.md:176`, `:281`; `docs/MANIFESTO.md:53` | Optional alignment: PRD §1.7 and MANIFESTO Law 8 name PasswordInput beside Input and Textarea as a slotted native control that works without JavaScript, and PRD §4.2 names its author `<input type="password">` (§10 SD46). Law 8's "where the underlying native element supports it" already covers it, as for D1 | The next PRD revision |
| 36 | `docs/ARCHITECTURE.md:3`, `:14`, `:1713`; `docs/specs/01-spec-core-primitives.md:2625` | §17.4: "no other code mutates its DOM" becomes "no other code mutates its DOM except the documented Law 5 writes of the components it renders (Phase 2 spec §7.7)", because C1, C2 and C5 write their host-write table entries (§7.7.1) and family hosts write hooks on surface-created elements; the v0.8.32 revision note, its Date header (2026-12-02/16) and AM-128 extended in place | Done in this branch |
| 37 | `docs/plans/01-tasks-core-primitives.md:149` | Ledger row Z34 reads "notes R1–R11 (R11 written under this row, Miguel 2026-12-09)", because the spec now cites R11 (`docs/research/02-research-host-write-lifecycle.md`) | Done in this branch |
| 38 | `docs/ARCHITECTURE.md:14`, `:1650`; `docs/specs/01-spec-core-primitives.md:2625` | §17.3 native-control map: the surface writes a Fieldset node's `accessibility.description`, with its `accessibility.label`, on the native `<fieldset>`, as the `nativeControl` `HostNaming` kind does (§6.G.3); the v0.8.32 revision note and AM-128 extended in place | Done in this branch |
| 39 | `docs/ARCHITECTURE.md:14`, `:1638`; `docs/specs/01-spec-core-primitives.md:2625` | Rule C5 names the Fieldset case: the role element is the author's slotted `<fieldset>`, which the host never writes, so the group's name is the `<legend>` or an attribute on the `<fieldset>`, and the agent paths apply the node's name and description there through the `nativeControl` naming kind (§6.C.2 C7; §6.G.3; D19); the v0.8.32 revision note and AM-128 extended in place (main session 2026-12-14) | Done in this branch |
| 40 | `docs/ARCHITECTURE.md:14`, `:1510`, `:1636`, `:1638`; `docs/plans/02-plan-essential-forms.md:3`, `:562`; `docs/specs/01-spec-core-primitives.md:2625` | Rule C5 names the light-DOM family case: the role element may be the family part that carries the role (§6.C.1; R4 probe P7); §16.2 Select, the rule C3 example and the plan's D10 row no longer say the machine's composed `change` stops at a shadow root, because the `./select` family is light DOM: the family does not render the hidden `<select>` or overrides the machine's `dispatchChangeEvent`, as the C11 gate decides (§6.C.2 C11); the v0.8.32 revision note, the plan's Status note and AM-128 extended in place (main session 2026-12-14) | Done in this branch |
| 41 | `docs/ARCHITECTURE.md:14`, `:224-226`, `:368`, `:411`, `:416`, `:446`, `:450`, `:456-458`, `:470`, `:475`, `:483`, `:502`, `:513`, `:521`, `:907`, `:928`, `:1008`, `:1109`, `:1122`, `:1171`, `:1211`, `:1215`, `:1233`, `:1258`, `:1339`, `:1345`, `:1393`, `:1404`, `:1510`, `:1650`, `:1651`, `:1684`; `docs/specs/01-spec-core-primitives.md:2625` | ARCHITECTURE states in place what it left to this spec: the controls that emulate implicit submission and the fields that block it (§10 SD5); Field never writing `for`, with native `<label for>` activation (§6.C.2 C6); the slotted control's script writes signalling nothing (§6.C.2 C1); `<line-fieldset>`'s `::slotted(fieldset)` restatement, in §14.4 and the §14.7 `wrapped` note, which keeps the sheet on D20's named scenario, the native fieldset of D19 (§6.C.2 C7); no Category 3 rule for the slotted control (§6.C.2 C1); whether Slider, Select or DateInput renders Zag's hidden input, the component spec's choice after a three-engine probe that the machine works without it (§6.C.1; round 38); Select's implicit-anchor placement (§10 SD14); DateTimeInput's value strings (§10 SD25); the Select and Slider fallback sheets point at the component specs (§6.C.1 Fallback); and, since round 42, the prose examples aligned with D1 and this spec: the §2 composition example slots an `<input type="email" name="email" required>` in `<line-input>`, the §6 class tree names the `FormControl` mixin (§10 SD1), §8 says no machine stores a form value or validity, which Input, Textarea and PasswordInput keep on the author's slotted control (§10 SD6, SD46) and a `FormControl` control keeps on the host (§10 SD1–SD3), with a neutral custom-machine example, and the §14.5 sharing example names `<line-search-input>`; and, since round 43, §7 says the three hosts set `formAssociated` too, for its callbacks only (§10 SD6, SD46), the §14.6 and §15.2 class examples extend `FormControl(FormAssociated(LineElement))` (§10 SD1), the §14.10 Category 3 row notes that Input and Textarea carry no label, hint, error or description slots (§6.C.2 C1, C5), and §17.3 fixes at most one `autocomplete` token (§10 SD45); and, since round 51, the §9 intro names Field's §10 SD9 `MutationObserver`, its re-read in a task after the form owner's `reset`, and its tag-name lookup of the slotted native control of `line-input`, `line-password-input` and `line-textarea` (§6.C.2 C6); and, since round 52, the §17.3 live event applies to a value-bearing component that emits `line-input` and is absent for Button, IconButton and Chip (§6.G.3); and, since round 53, §14.8 frames the reflected states as those a machine or the component owns, with a "State" table header (§10 SD1–SD3; §6.F.1); the v0.8.32 revision note and AM-128 extended in place (main session 2026-12-14, 2026-12-15 and 2026-12-16) | Done in this branch |
| 42 | Phase 1 spec §6.G.2 `basic` catalog (`docs/specs/01-spec-core-primitives.md:1385`) and Acceptance (`:1401`) | "Phase 1 maps 10 of 18 basic types" and "holds the 10 Phase 1 types listed above and no other" gain the form types each row maps: TextField and CheckBox (G7), then ChoicePicker, Slider and DateTimeInput (G8), with their value adapters (§10 SD19), as C10's `Image` route amended §6.G.2 (Phase 1 spec AM-021), through an `AM-nnn` with trigger `decision` (D26) | G7's first commit for its two types; G8's first commit for its three |
| 43 | Phase 1 spec §7.7 (`docs/specs/01-spec-core-primitives.md:2205`) | The import map derives from each package's `dist` bare-import closure (§6.P.3; R8 §2.7, §6 item 11) and grows with each Zag machine a C row adds, so "P6 adds the 10 entries … the final map has 24 entries" and "the P6 test fails when a `line-core` export has no entry" become the derived map, its derived count and P3's test, and the docs list the derived map (row D3), through an `AM-nnn` `[INFERENCE: whether the derived closure keeps line-core's per-export entries, such as /mixins/inspector, is unverified]` | P3's first commit |
| 44 | Phase 1 spec §4.6 manifest and its note (`docs/specs/01-spec-core-primitives.md:447`, `:470`) | The `line-testing` `playwright` peer moves with the root range to Playwright 1.66 (§6.P.4), so both lines name the new root range, through an `AM-nnn` | P4's first commit |
| 45 | Phase 1 spec §4.2 (`docs/specs/01-spec-core-primitives.md:313`) | The `src/shared/` inventory gains `src/shared/slotted-control.ts` (C1) and `src/shared/focus-outside.ts` (C11; §10 SD15), as Phase 1 spec AM-002 recorded `src/shared/`, through an `AM-nnn` in each row's first commit | C1's first commit for `slotted-control.ts`; C11's first commit for `focus-outside.ts` |
| 46 | `docs/PRD.md:280` | PRD §4.2 states Input's autofill detection per engine: Chromium as C1's gate finds, none in Firefox or WebKit (§6.C.1; §6.C.2 C1) | After C1's autofill-detection gate, by the main session; no component spec depends on it |
| 47 | Phase 1 spec §4.2 (`docs/specs/01-spec-core-primitives.md:314`) | Only if the C4 component spec finds no direct import of `@internationalized/date`: the `dependencies` rule exempts a package declared only to satisfy a dependency's peer (D22; §6.C.2 C4), through an `AM-nnn` | Decided before the C4 component spec is approved, which records whether C4 imports the package; the AM lands in C4's first commit; no AM if C4 imports the package directly |
| 48 | `docs/ARCHITECTURE.md:1189` | Only if the C3 component spec makes the `clear` part a native `<button>`: the §14.7 SearchInput row adds `button` (§6.C.2 C3), with the v0.8.x revision note and a Phase 1 spec `AM-nnn` that realigns ARCHITECTURE as AM-128 does (PROCESS §3) | Decided in the C3 component spec; the main session lands it before that spec is approved; no change if the part is not a native `<button>` |
| 49 | `docs/plans/02-plan-essential-forms.md:3`, `:281` | §4.4 notes that the spec's C4 row declares `@internationalized/date` (D22; §6.P.2), because P2 folded into C4 on 2026-12-14; the Status note records it | Done in this branch |
| 50 | `docs/ARCHITECTURE.md:1206` | Only if the C15 component spec renders native `<button>` triggers: the §14.7 Editable row adds `button` (§6.C.2 C15), with the v0.8.x revision note and a Phase 1 spec `AM-nnn` that realigns ARCHITECTURE as AM-128 does (PROCESS §3) | Decided in the C15 component spec; the main session lands it before that spec is approved; no change if no trigger is a native `<button>` |
| 51 | `docs/ARCHITECTURE.md:1193` | Only if the C11 component spec renders a native `<input>` search field or a native `<button>` clear trigger in a shadow root: the §14.7 Select row adds `input`, `button` or both (§6.C.2 C11; §10 SD42), with the v0.8.x revision note and a Phase 1 spec `AM-nnn` that realigns ARCHITECTURE as AM-128 does (PROCESS §3) | Decided in the C11 component spec; the main session lands it before that spec is approved; no change if neither is a native element in a shadow root |

---

## 12. Amendments

PROCESS §3 requires that any change to this spec after approval lands as a row here, in the same commit as the change.

| ID | Date | Trigger | Change | Reason | Evidence |
|---|---|---|---|---|---|
| AM-001 | 2026-12-16 | decision — Miguel 2026-12-16, ledger 02-G1; refined by Miguel the same day (the `errorHandler` pairing) | Edits in place. (1) §6.G.1 targets exactly 0.18.0 and restates the five items of R6 §4 item 12 with Miguel's five decisions. Decision 1 replaces item 1's choice between `reportErrorsOnly` with `errorHandler` and dropping one of the session's two paths. As refined, the session pairs `MessageProcessorOptions.errorHandler` with one `MessageProcessor.model.onError` subscription, without `reportErrorsOnly`. It emits each processing error from the wire message the `errorHandler` receives and drops the `onError` copy of it, emits an error raised while nodes resolve from the subscription, and keeps the `catch` in `Session.#apply` only to count applied messages. Decision 2 has `line-a2ui-error` carry the wire codes `web_core` reports, `VALIDATION_FAILED` with `web_core`'s own JSON Pointer `path` included, with `RECURSION_LIMIT_EXCEEDED` and `CATALOG_NOT_FOUND` in place of the 0.14.0 thrown codes, so Phase 1 spec SD55's rejection of a surface-computed path stands. Decision 3 accepts and records as upstream behaviour the resolution-time expression error that `web_core`'s `NodeResolver` reports twice, which involves no rejected message. Decision 4 makes the read `Session.dataModel(fallbackSurfaceId, version)`, which canonicalises `version` to `v0.9.1` or `1.0` and calls `getRendererDataModel(version)`. Decision 5 moves the v1.0 part of the data-model acceptance to §6.G.2, and G1 proves `v0.9` and `v0.9.1` surfaces through the session. (2) §6.G.1 also adds the `limits.ts` alignment with 0.18.0 (a v0.9 `null` write kept, a v0.9 component's own `catalogId` ignored) and its acceptance. It records as upstream behaviour that later rows inherit `checks` passing only on `valid === true` (G5, G7), an invalid numeric string rendering empty with no error (G8) and nested calls bounded only by payload depth 50. It cites its `web_core` sources at 0.18.0, sets R6 round 2's P8 deltas beside R6's, and keeps the catalog-per-surface, `V09_SPEC_FUNCTIONS`, exact-pin (now 0.18.0), nested `openUrl` and R1 and R2 re-run items, the last now evidenced by R6 round 2 §2.9. (3) §6.G.2 gains the moved acceptance. Its function-set sentence (was `:2204`) names `V10_SPEC_FUNCTION_APIS` (14 names) as the v1.0 specification's set in place of `BASIC_FUNCTIONS` (15, with `@index`). Its `web_core` locators re-cite 0.18.0, with `src/resolution/data-context.js:410-420` (was `:408-418`). (4) The `web_core` locators of §6.G.3 (`pattern`), §6.G.8 (the DateTimeInput read path and the SD21 gate) and §10 SD21 re-cite 0.18.0, where each holds. (5) Source Research lists R6 round 2. §3.1, §4.3, the §6.0 diagram, the §8 `web_core` risk row, the §10.2 R6 Q15 row and §11.1 Q3 name 0.18.0. §11.2 item 2 names 0.18.0, Phase 1 spec AM-129, `:209`'s six dependencies, `:1486`'s single report and the wire codes and error form of `:1497`, `:1498`, `:1584`, `:1586` and SD55. (6) Outside this spec, in the same commit, the Phase 2 plan (§5.2, the §5.5 R6 bullet, the §6 diagram, the §8 risk row and its Status note) and the Task cell of ledger row G1. (7) This row. A grep of `docs/specs`, `docs/plans`, the PRD and ARCHITECTURE for `0.16.1` finds amendment rows and §6.G.1's record of R6 round 2's P8 delta over 0.16.1, and no other line. (8) Extended in place on 2026-12-16 by Miguel's refinement of decisions 1 and 2. §6.G.1 item 1 names the `errorHandler` pairing, the codes bullet takes `code` and `path` from the wire message, item 1's acceptance says the `onError` copy raises nothing, and a new gate puts a probe of the pairing on the ten R6 round 2 P2 cases in the row's first code commit, with a failed probe returning the row to Miguel. §11.2 item 2 adds Phase 1 spec `:1497`, the error-form line it had left out | R6 picked 0.16.1 as `latest` on 2026-11-26. On 2026-12-16 the registry lists 0.17.0 (2026-12-01) and 0.18.0 (2026-12-12, `latest`). A real pin edit to 0.18.0 fails the same 18 of 571 `line-genui` tests as R6's version, and R6 round 2 found two more breaks, both in `limits.ts`. Miguel raised 02-G1 from `task` to `decision`, because the exact pin the approved spec fixes changes, and decided the five forks. On 0.18.0, every option in item 1's choice set loses errors or miscounts applied messages. The v1.0 data-model acceptance needs a `"1.0"` surface, which the session rejects until G2. The old `:2204` called a list that holds `@index` the specification's set. The refinement follows from the `onError` payload, which carries `code`, `message`, `surfaceId` and `details` but no `path`, so the single subscription alone could not deliver decision 2's `path` | R6 round 2 (`docs/research/02-research-a2ui-form-types-round2.md`) §2.1 (P1), §2.2 (P2, P3, P4, and its erratum), §2.3 (P5), §2.4 (P6), §2.5 (P7), §2.6 (P9), §2.8 (P8), §2.9 (P12, P13), §2.10 (P14), §4 items 1–8, §5 items 1, 3–6 and 8; `/tmp/g1-probes/logs/p3-raw.json` (P3); npm registry, `npm view @a2ui/web_core time dist-tags`, 2026-12-16 (`latest` 0.18.0); `@a2ui/web_core` 0.18.0 `src/catalogs/basic/v1/functions/basic_functions_api.js:266`, `src/processing/message-processor.js:505-520`, `src/processing/message-error-mapper.js:213-229`; `docs/context/02-g1.md`, Decisions |

---

*End of spec.*
