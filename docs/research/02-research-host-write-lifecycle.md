# Research: Host-write lifecycle, Field forwarding and the label writer in real browsers (R11)

**Row:** `01-Z34` (Phase 2 spec probe R11; Miguel 2026-12-09, option (A): probe before the coherence review continues, `docs/context/01-z34.md:219-223`)
**Date:** 2026-12-09 (every probe ran the same day, §3; the round-29 addendum, §7, ran the same day against `0225e20`)
**Toolchain baseline:** row 01-Z14, as R3: Bun 1.4.5 (bundling only), Playwright 1.65.1 with Chromium 159.0.8154.6, Firefox 159.0 (build 1572) and WebKit 27.2 (build 2388), Lit 3.3.3 and axe-core 4.14.1 through `@axe-core/playwright` 4.14.1, all resolved from the worktree's `node_modules`. The macOS runs used Node 22.23.5, the Linux runs the container's Node 26.13.1 (§3.1).
**Repo sources (at `6d9e1f5`, branch `docs/01-z34-phase2-spec`):** `docs/specs/02-spec-essential-forms.md` §6.F.1 (`:361-640`), §6.F.3 (`:675-707`), §6.C.1 (`:746-908`), §6.C.2 C1 (`:915-1114`), C5 (`:1284-1326`), C6 (`:1328-1438`), C7 (`:1440-1471`), §7.6 (`:2335-2354`), §7.7.1 (`:2381-2403`), §10 SD6, SD9, SD32, SD43, SD44, SD48 (`:2601`, `:2604`, `:2627`, `:2638`, `:2639`, `:2643`); `docs/ARCHITECTURE.md` (v0.8.32) §9 (`:500-524`) and §17.2 rule C5 (`:1638`); `docs/context/01-z34.md` (rounds 21–28, the SD48 rulings); `docs/research/02-research-field-labelling.md` (R3) §2.4, §2.8, §3.3, §3.5; `docs/research/02-research-form-associated-contract.md` (R2) §2.4; `docs/PROCESS.md:20-22`.
**Status:** Evidence. Research carries no rules (`docs/PROCESS.md:20-22`). The prototype implements the spec's rules literally; where the spec left a choice open, the choice is listed as a spec gap in §5, not as a recommendation. Every conflict is left unresolved for the spec and Miguel (§6).

> **TL;DR**
>
> - **Most of the rules hold as written, in six builds** (Chromium, Firefox and WebKit on macOS arm64 and in the Linux container). A throwaway prototype that implements SD48 literally passed every C1 host-write lifecycle phase that applies to C1, (1) to (6) and (8), for all six entries: the name list, `ariaLabel`, `ariaDescription`, the described-by list, `disabled` and custom validity. Phase (7) does not apply, because no C1 entry has a machine source. The label-writer sequence (1)–(5), the F3 fallback flip and the C6 gates also passed: forwarding ends, a Field moved with its control, definition order, removal before definition and nested fieldsets. So did C5 case (a), and cases (b) and (c) outside Linux WebKit. Of 2,658 assertions over the two OSes, 2,571 passed. The 57 FAILs (7 of them the Linux WebKit resizer method gap), 12 operation errors, 6 page errors and 12 N/A are all accounted for in §2 and §4. No Firefox page crashed with the SD27 page split.
> - **Five FAILs are spec gaps, and each reproduces in every build.**
>   - (1) A host `aria-label` set on the F1 element after its first render never reaches the name, because the writer's re-read triggers (`:541-546`) omit it. The name stays "Own Email" where "HostL" is expected; re-reading after every render fixes it.
>   - (2) After a reset through the control's `form` attribute, the host clears `:state(user-invalid)`, but Field's `data-error` stays set. Field listens for `reset` on the host's own form owner, which is `null` (`:1338-1343`, `:1111-1114`).
>   - (3) While the control is barred, a host source change overwrites the author's replacement custom error. The recorded limit names only release (`:1013-1016`).
>   - (4) In the disabled-host case, the recorded limit does not occur. Its occurrence depends on a restore order that the spec does not fix.
>   - (5) The C5 `ResizeObserver` write fires a `ResizeObserver loop completed with undelivered notifications` error event on `window` in all three engines. WebKit also reports it as a page error. This was an added check; no gate asserts it.
> - **One FAIL comes from WebKit itself.** WebKit 27.2's `labels` and `ElementInternals.labels` keep a `<label for>` after the labelled element's `id` changes, while its accessibility tree drops the label. The writer therefore keeps a stale name in WebKit on both macOS and Linux: every run of the F1 case failed, and the C1 case failed in 3 of 8 runs.
> - **Four gate steps cannot fail as written (mutation testing, §3.5).**
>   - Phase (5): "the first host dispatches nothing". Its second host disables the control and sets a custom error, so validity never changes, and a host that keeps its listeners after release passes the step.
>   - The C7 keeps-author-attributes gate reads the slotted native `<fieldset>`, which Field never writes, so a Field that nulls or writes every slotted element passes.
>   - C5 case (a): its only height-only resize comes with the author's own inline write.
>   - The C6 late-definition `disabled` toggles, when Field finds an SD6 host's slotted control through its light-DOM child.
>
>   The empty-capture restore rule can fail only in WebKit, because Chromium and Firefox already clear the list on a bare `setAttribute('', '')`.
> - **Method gaps.**
>   - In Linux WebKit, the CI engine, the Playwright mouse does not operate the native resizer, so C5 (b) and (c) cannot run there.
>   - Phase (5)'s Playwright `fill` times out on the control, which the second host disabled.
>   - No method in the notes reads a description from the Firefox or WebKit accessibility tree, so descriptions there rest on getter read-backs, as the spec prescribes.
>   - A back navigation never delivered a restore before the first render, so the pre-render branch of F1 early restore stays unexercised.
> - **Engine facts that settle `[INFERENCE]` marks in the spec.**
>   - All three engines queue a `MutationObserver` record for a reflection write on an element that already carries the `""` marker, so an author's reflection write is observable.
>   - WebKit keeps the reflected list after a bare `setAttribute('aria-describedby', '')` too.
>   - `validity.customError` does not depend on barring.
>   - `validationMessage` returns the custom message verbatim while `willValidate` is true, and `""` while the control is barred.
>   - A host move and a `moveBefore()` both release and re-adopt with no `slotchange`.
>   - WebKit 27.2 has no `moveBefore`.
>   - The engines write different inline styles when the resizer is dragged (§2.6).
> - **Addendum (round 29, `0225e20`, §7).** I ran the six rules round 29 changed or added, literally as worded, in six builds:
>   - the F1 writer re-read in `updated()`;
>   - the host's capture-phase `reset` listener against Field's non-capture one, with each element defined first;
>   - the phase (8) order run;
>   - Field's SD6 lookup limited to three tags, against a `<line-select>` stand-in;
>   - the F3 flip inside a probe Field and inside `<line-field>`;
>   - C5's release cancelling a pending height frame.
>
>   All 520 assertions passed (Linux WebKit included), and so did repeats of the reset and frame cases (3 runs each, all macOS engines and Linux WebKit). Each rule's mutant failed in six builds. Two gate shapes cannot fail as worded:
>   - **G19.** The order run's case (ii) cannot fail when its two host attribute writes land in one Lit update.
>   - **G20.** C5's release-cancel gate can be met without `cancelAnimationFrame`: a frame callback that checks adoption passes it, and so does a disconnect release.
>
>   **G21** records an ambiguity: which C5 height writes the frame deferral covers.

---

## 1. Question

Miguel ruled on 2026-12-09 that the SD48 host-write lifecycle, Field forwarding, the label writer and the fallback rules are checked in real browsers before the coherence review resumes, because text-only review rounds 20–28 kept finding lifecycle gaps (`docs/context/01-z34.md:219-223`). The spec should then cite observed behaviour.

- **Q1** Does a prototype that implements §6.F.1 (label writer, F1 forwarding and the re-apply after a render), §6.C.2 C1 (SD6 host, SD48 lifecycle over every §7.7.1 entry), C5 (`style.height` and auto-resize), C6 (Field reflection writes, `null` on leave and on disconnect, rewrite on connect, the `whenDefined` wait) and a C7 stand-in pass the gates the spec defines for these rules, in Chromium, Firefox and WebKit on macOS and Linux?
- **Q2** For each gate step: what is the exact operation, the expected value per the spec, and the observed value per engine and OS, and can the step fail if the rule it guards is broken?
- **Q3** Where must an implementer choose because the spec is silent or ambiguous, and where does the spec contradict itself or the platform?

## 2. Findings

Engine and OS abbreviations: Ch, FF and WK are Chromium 159, Firefox 159 and WebKit 27.2. A `-m` suffix means macOS arm64 and `-l` means the Linux container (`mcr.microsoft.com/playwright:v1.65.1-noble`, aarch64). "Six builds" means all six. Scenario identifiers such as `lc-p3-text` refer to §4 and the appendix.

### 2.1 SD48 host-write lifecycle (C1, every §7.7.1 entry it owns)

| Phase (spec `:1073-1110`) | Entries run | Result |
|---|---|---|
| (1) Adoption, no prior author value; first render adopts once | all six | PASS, six builds. The page log shows one adoption per host: connect and the initial `slotchange` see the same control (`lc-p1-noprior`). |
| (1) Adoption with prior author values: a control appended to an already-disabled host; `aria-labelledby=""` and `aria-describedby=""` left by an earlier reflection write | all six | PASS, six builds (`lc-p1-prior`) |
| (2) Override by precedence, and its end when the host value goes or the Field is emptied | all six | PASS, six builds. When the Field is emptied, the author's `aria-labelledby`/`aria-describedby` come back ("AuthTwo", described by "AuthorName"). |
| (3) Author change, then a host source change: `aria-label` and `aria-description` set, then removed | `ariaLabel`, `ariaDescription` | PASS, six builds (`lc-p3-text`): `A1` stands over `H2`, then `H3` after removal; release gives absence |
| (3) Name list and described-by list, author attribute write | both lists | PASS, six builds (`lc-p3-names-attr`): the name list stays stopped through a Field change and resumes on removal; the described-by list re-captures `authd` at the Field change, which release restores |
| (3) Name list and described-by list, author reflection write | both lists | PASS, six builds (`lc-p3-names-refl`): the host's `MutationObserver` saw the `""` → `""` record in every engine; release restores `""` with no element referenced |
| (3) `disabled` | `disabled` | PASS, six builds (`lc-p3-disabled`, `lc-p3-disabled-b`) |
| (3) Custom validity: author call, source change 1, author clear, source change 2 | custom validity | PASS, six builds (`lc-p3-cv`): `A1` stands, then `H3` |
| (4) Release by a slot change | all six | PASS, six builds |
| (5) Host move: remove and insert, and `moveBefore()` | all six | PASS, six builds; `moveBefore` N/A in WK. The log shows a release on disconnect and an adoption on connect for both moves, with no `slotchange`. |
| (5) Control moved into a second host (its own values, disabled, `custom-validity`, inside a Field showing its hint) | all six | Values: PASS, six builds. The second host captured none of the first host's writes. Dispatch check: PASS but **CANNOT FAIL** (§3.5). `fill`: **METHOD GAP** (§2.9). |
| (6) Disconnect | all six | PASS, six builds, read while detached; names read after moving the control out of the removed host |
| (7) Fallback | — | N/A: no C1 entry has a machine source. C2's `type` was out of scope. |
| (8) Barred controls (fieldset-disabled, `readonly`, disabled host), with and without an author custom error | custom validity | PASS, six builds (`lc-p8-barred`) |
| (8) The recorded limit | custom validity | Fieldset-disabled and `readonly`: the author's message is lost, as stated (PASS). Disabled host: not lost, **FAIL** against the statement. Host source change while barred: the author's message is overwritten, **FAIL** (§5 G3, G4). |

- **Marking own writes.** The prototype marks its writes with `takeRecords()`: it hands pending records to the author path, writes, then discards the records its own write produced (appendix A.1). The mutant that drops the marking failed in every build. The facts probe (§2.7) shows why a flag set around the write cannot work: the records arrive after the write's own call stack has unwound.
- **Empty capture.** The restore writes `removeAttribute` and then `setAttribute(…, '')`. With a bare `setAttribute` (mutant `bare-empty-restore`), WebKit kept Field's list, so the control was still named "FL3" in WK-m and WK-l. Chromium and Firefox cleared it either way, so the rule's gate can fail only in WebKit.
- **Precedence.** Every precedence row of §7.7.1 behaved as stated in six builds: an author's `aria-label`/`aria-description` wins, `disabled` is a union, Field replaces an author `aria-labelledby`/`aria-describedby` and gives it back, and an author's custom error wins. For each row, a mutant that breaks it failed in every build (§3.5).
- **A move releases.** A host move and a `moveBefore()` both run `disconnectedCallback` then `connectedCallback` on the Lit host, with no `slotchange`. This settles the `[INFERENCE]` marks at `:977-979` and `:1374-1376`.

### 2.2 The label writer (F1) and C1 labelling

- **F1 writer sequence (1)–(5)** (`:631-640`) on a slotted `<input>`, through the attribute, Playwright and the CDP description: PASS, six builds.
- **F1 Labels outside a Field** (`:586-591`):
  - `<label for=host>` names the role element, and the own name element comes first: "Own Email", with the getter reading `["own","l1"]`.
  - A `for` change, the writer's `""` marker not stopping later writes, and a re-read that finds no labels removing only the writer's list: PASS, six builds.
  - axe-core's `label` rule: 0 violations and 1 passing node, six builds.
  - A host `aria-label` present at the first render ranks before the labels: PASS.
  - A host `aria-label` set after the first render does not rank before the labels: FAIL, six builds (§5 G1). The name stays "Own Email". A repair variant that re-reads after every render passed in Ch-m, FF-m and WK-m.
  - A change of the host's `id` leaves the name stale in WebKit: FAIL in WK-m and WK-l in every run, PASS in Ch and FF (§2.8).
- **C1 labelling and focus** (`:1049-1063`):
  - Without JavaScript and before upgrade, a wrapping `<label>` and a `<label for>` on the input name it and focus it on click: PASS, six builds.
  - After upgrade, `<label for=host>` names and focuses the control, and so do `host.focus()` and Field's label click.
  - A `for` change, and a move into and out of a wrapping `<label>`, update the name; a re-read with no labels leaves the native name.
  - An author `aria-labelledby` or `aria-label` inside a wrapping `<label>` wins.
  - `<label for=input>` composed with `<label for=host>` gave "ForHost ForInput".
  - The host's `aria-label` ranks over the labels and an author `aria-label` wins over the host's.
  - The host's `aria-description` reaches the CDP description and does not replace an author `aria-description`.
  - All of these passed in six builds, except the `id`-change step in WebKit (§2.8).
- **Early restore and labels** (`:608-609`):
  - The definition sat in `<head>` and the page went back with Playwright's `goBack`.
  - `formStateRestoreCallback` arrived after the first render in all six builds, with `rendered: true` in the log.
  - The restored value and the `<label for>` name were correct: PASS.
  - The branch where a restore arrives before the first render never occurred: METHOD GAP (§6 Q12).

### 2.3 Field forwarding (C6)

- **Forwarding ends** (`:1402-1409`). A native `<input>`, the F1 element and `<line-input>` moved out of their Fields lose Field's name and description, and the SD43 or SD6 controls take their `<label for>` name again. When the Field is disconnected with its control, a read while detached finds no Field reference on any of them. PASS, six builds.
- **Field moved with its control** (`:1410-1414`). After removal and re-insertion, all three controls carry Field's name and description again: PASS, six builds. The same holds after `moveBefore()`: PASS in Ch and FF on both OSes, N/A in WK, which has no `Element.prototype.moveBefore`. The `<line-input>` then releases to no `aria-labelledby` and no `aria-describedby`: PASS. Mutant `setter-drop-unadopted` failed only in this gate, which confirms the spec's claim that the C6 move gate's `<line-input>` case proves the stored-list rule.
- **Definition order** (`:1415-1425`), parsed inside Fields and then defined, and with one `appendChild` of a Field holding a defined control. After definition the role element carries the name and description, the host carries no `aria-labelledby`, and Field shows `data-required`, `data-disabled` and `data-filled`. No `line-validity-change` was dispatched. The late `disabled` toggles on the input and on the ancestor fieldset update `data-disabled`. PASS, six builds; the toggles CANNOT FAIL under one lookup choice (§3.5, §5 G14).
- **Removal before definition** (`:1426-1432`), with both runs: PASS, six builds. The detached elements of run 2 are not upgraded by `define`, so their getters are the native ones and return `null`.
- **Nested fieldsets** (`:1433-1434`): PASS, six builds, for a native `<input>` and a `<line-input>`.
- **Firefox crash.** No page crashed in either Firefox build. The page split followed §7.6 (`:2344-2345`): attribute reads, Playwright role and name, and CDP on one page; getter read-backs on a second page.

### 2.4 Fallback flip (F3)

The flip was forced on the F1 element, and its template renders a different `<input>`, so Lit replaces the role element.

- Inside a Field, the new role element (`#fb`) carries Field's name: PASS in Playwright, six builds.
- It carries Field's description: PASS through CDP in Chromium and through the getter read-back on the second page in Firefox and WebKit.
- Outside a Field, it carries its `<label for>` name: PASS, six builds.
- Mutants that skip the writer re-apply or the description re-apply after the render failed in every build.

### 2.5 C1 reset through the `form` attribute

- **Host.** A `<line-input>` outside form `f`, whose input carries `form="f"`, left `:user-invalid` by a user edit, clears its `:state(user-invalid)` after `f.reset()`, after a click on `f`'s reset button, and after the input moves to form `g` and `g.reset()` runs. Read after a task: PASS, six builds. The mutants without the `reset` listener, or without re-resolving the form, failed.
- **Field.** Field's `data-error` stays set after each of the three resets: FAIL, six builds (§5 G2). Field re-reads after "its control's form owner fires `reset`" (`:1341`). Its control is the host, whose form owner (`ElementInternals.form`) is `null` outside `f`.
- **Valid-default variant.** When the reset also changes validity (the default value is valid), the host's `line-validity-change` makes Field re-read, and `data-error` clears: PASS, six builds.

### 2.6 C5 Textarea: `style.height`, auto-resize and the resizer

- **Case (a)** (`:1315-1318`).
  - `textarea.style.height = '200px'` stands through the `ResizeObserver` callback it causes.
  - A container width change resumes the host, re-capturing `200px`, and refits the content.
  - Release restores `200px` and leaves no own property.
  - PASS, six builds.
- **Case (b)** (`:1318-1320`), a vertical-only drag with the Playwright mouse. The dragged height stands with an empty `style.width`, a container width change resumes and re-captures it, and release restores it: PASS in Ch-m, FF-m, WK-m, Ch-l and FF-l. METHOD GAP in WK-l (§2.9).
- **Case (c)** (`:1320-1322`), a diagonal drag.
  - The drag writes a px `style.width`, and the dragged height stands through a container width change. The layout width stays 366 px against a 300 px container.
  - A Playwright `fill` resumes the host and re-captures the dragged height, which release restores.
  - PASS in five builds, METHOD GAP in WK-l.
  - This confirms the source reading at `:1303-1308`: the inline px width beats the responsive CSS, so a container resize changes no layout width.
- **Reset** (`:1325-1326`): after `form.reset()` the height matches the reset content, PASS in six builds.
- **ResizeObserver loop error** (added check). In cases (a) and (b), the host's height write inside the `ResizeObserver` callback, at a resume on a width change, made every engine fire `ResizeObserver loop completed with undelivered notifications` on `window`. WebKit also surfaced it as a Playwright `pageerror`. FAIL, every build where the case ran (§5 G6).
- **What each engine writes during a resizer drag** (facts probe, §3.3; the gate fixture gives `width: 100%` through a stylesheet):

| Drag | Ch-m, Ch-l | FF-m | FF-l | WK-m | WK-l |
|---|---|---|---|---|---|
| Vertical-only, intrinsic width | `height` | `width` and `height` | `height` | `margin-top: 0px; margin-bottom: 0px;` and `height` | nothing (the drag did not operate) |
| Vertical-only, `width: 100%` (gate fixture) | `height` | `height` | `height` | margins and `height` | nothing |
| Diagonal | `width` and `height` | `width` and `height` | `width` and `height` | `margin: 0px;`, `width` and `height` | nothing |

  So macOS Firefox writes an inline `width` on a vertical-only drag when the textarea has an intrinsic width (reproduced 3 times). Under the gate's `width: 100%` fixture it did not. WebKit writes inline margins, which the host does not capture and release does not restore. After `style.removeProperty('height')`, an empty `style=""` attribute remains in every engine.
- **Adoption before the first render.** At the first connect, the slotted textarea is not yet in the flat tree, so it has no box: the first content fit gave `NaNpx`. The prototype defers the fit to the first update (§5 G12).

### 2.7 Engine facts the design depends on (facts probe; JSON in the appendix)

| Fact | Ch | FF | WK | Spec locator it settles |
|---|---|---|---|---|
| A reflection write on an element that already has `aria-labelledby=""` queues a `MutationObserver` record | yes | yes | yes | `:992-997` `[INFERENCE]` (an author's reflection write is observable) |
| `ariaLabelledByElements = null` when the attribute is absent queues a record | no | no | no | marking: nothing to discard |
| `setAttribute` with the same value queues a record | yes | yes | yes | marking |
| Getter length after a bare `setAttribute('aria-labelledby'\|'aria-describedby', '')` that follows a reflection write | 0 | `null` | **1** | `:986-988`; §7.7.1 described-by `[INFERENCE: R3 §3.5 probed aria-labelledby only]`: WebKit keeps both |
| Getter length after `removeAttribute` then `setAttribute(…, '')` | 0 | `null` | 0 | `:986-988` |
| `Element.prototype.moveBefore` | yes | yes | no | `:1410-1411` |
| `validity.customError` with a custom error on a disabled, `readonly` or fieldset-disabled input | true | true | true | `:980`, `:1004-1005`: the read order before `disabled` applies changes nothing observable |
| `validationMessage` while barred | `""` | `""` | `""` | `:1009-1010` |
| `validationMessage` while `willValidate` | the message verbatim | same | same | `:1016-1018` `[INFERENCE]` settled |
| `'ariaDescription' in ElementInternals.prototype` | true | true | false | — (as R3 §3.3) |

Identical on macOS and Linux, except the drags (§2.6).

### 2.8 WebKit `labels` after an `id` change

The facts are:

- In WK-m and WK-l, after `<x-f id="a">` (form-associated) and `<input id="n">` change their `id`, `internals.labels.length` and `input.labels.length` stay 1.
- In Ch and FF they drop to 0.
- A change of the label's `for` updates `labels` in all three engines.
- WebKit's own accessibility tree drops the label for the native input: the inspector protocol `DOM.getAccessibilityPropertiesForNode` (R3 §2.4) returned `label: "LN"` before the change and `""` after it.

So the stale value is in the `labels` NodeList, not in WebKit's accessibility. The writer composes its list from `labels`, so it writes a stale list.

| Case | Runs | Result |
|---|---|---|
| `f1-labels` step 3 (F1 element, host `id` change) | WK-m 7 of 7 (two full suites, three repeats, one repair-variant run and one development run); WK-l 2 of 2 | FAIL every run |
| `lab-post` steps 10–11 (C1 host, `id` change) | WK-m 1 of 6; WK-l 2 of 2 | FAIL in 3 of 8 runs |

Ch and FF passed both cases in every run.

### 2.9 Linux and macOS, and the method gaps

The two OSes gave the same verdict on every assertion except these:

- **WK-l resizer.** The Playwright mouse never operated the native resizer in WK-l: no inline write, and the size stayed unchanged, both in the facts probe and in the gate. C5 (b) and (c) therefore cannot run in the engine CI uses (§7.6 `:2340`). This settles the `[INFERENCE]` at `:1323-1324`: the mouse works in five builds, not in Linux WebKit.
- **WebKit `id` change.** As described in §2.8.
- **FF-m vertical drag.** As described in §2.6.

The other method gaps:

- **Phase (5) `fill`.** The second host disables the moved control, so Playwright's `fill` times out on its "enabled" actionability check (1.5 s) in every build.
- **Descriptions outside Chromium.** No Firefox or WebKit accessibility-tree method was run for descriptions, so they rest on the spec's getter read-back (R3 §2.4).
- **Detached controls.** Playwright cannot compute a name on a detached control. After phase (6) and the C6 disconnect, the read used attributes and getters while the control was detached. For the names, the control was then appended outside any host.
- **Early restore.** No restore arrived before the first render (§2.2).

## 3. Probes and method

### 3.1 Environment

| | macOS | Linux |
|---|---|---|
| Host | macOS 27.2.1 (26B131), arm64 | `docker run --rm --cpus 4 --memory 4g -e PLAYWRIGHT_BROWSERS_PATH=/ms-playwright` on `mcr.microsoft.com/playwright:v1.65.1-noble` (image `sha256:1507cbfc550a…`, arm64), started with `HOME=/Users/ramosmig`; scratch dir mounted read-write; worktree mounted read-only at its own path so the scratch `node_modules` symlink resolves |
| Node | 22.23.5 (`/tmp/node-v22.23.5-darwin-arm64`, re-downloaded because macOS had purged the binary; SHA-256 `e7131995…6742f3d` matched `SHASUMS256.txt`) | 26.13.1 (container) |
| Browsers | `~/Library/Caches/ms-playwright` chromium-1255, firefox-1572, webkit-2388 | the image's `/ms-playwright` |
| Playwright | 1.65.1 JS from the worktree through a `node_modules` symlink in `/tmp/z34-r11-probe` | same |

- **Bundles.** Bun 1.4.5 (`bun-darwin-aarch64`, re-downloaded from the `bun-v1.4.5` GitHub release with `HOME=/tmp/emptyhome`) bundled Lit 3.3.3 and the prototype into one IIFE script, `www/proto.js`. A classic script let the early-restore case define the F1 element in `<head>`, before the parser creates it.
- **Serving.** Pages were served through `context.route('http://probe.test/**')`, with no server and no `Cache-Control` header.
- **Scope of the probe.** Nothing was installed into the repo. Every probe file lived in `/tmp/z34-r11-probe/` and was deleted after this note was written (§3.6).

### 3.2 The prototype (literal to the spec; excerpts in the appendix)

- **`label-writer.js`** (§6.F.1 `:373-379`, Field hooks `:514-548`):
  - The name list is Field's list when present; otherwise the own name elements, then `labels`, then the extra labels.
  - The author-name rule: a non-empty `aria-labelledby`, or an `aria-label` the writer did not write. The `""` marker never counts.
  - In slotted mode, the writer owns capture at adoption and at each resume, the stop on an author record, the resumes, and a release that restores exactly (absence, and `""` restored as remove then set).
- **F1 test element `test-fc`.** A form-associated Lit element with `delegatesFocus`.
  - Its shadow root holds an optional own name element (`own-label`) and the role `<input data-role>`.
  - The `ariaLabelledByElements` and `ariaDescribedByElements` overrides store both lists.
  - Lit renders the host's `aria-label` and `aria-description` on the role element (rule C5).
  - The writer re-reads on connect, from a root `MutationObserver` (`for`, `id`, child list), and in `updated()` whenever the role element is created or replaced. The description is re-applied there too.
  - `forceFallback()` flips to a template with another `<input>`.
- **C1 host `line-input`.** Form-associated, with a root part and `prefix`, default and `suffix` slots.
  - Adoption and release follow `:975-991`; the trigger logic is in appendix A.2.
  - A `MutationObserver` watches the control's attributes; records not marked as the host's own go to each entry's author path.
  - All six entries are implemented, custom validity per `:1003-1018`.
  - The host listens for `reset` on `control.form` and re-resolves it on a `form` attribute change; it re-reads `user-invalid` on `change`, `focusout`, a capture-phase `invalid` and after resets. It fires `line-validity-change` on validity changes.
  - The forwarding setters store Field's lists and write nothing until adoption.
  - Release ends the listeners and the observers.
  - `value`, `validity`, `validationMessage`, `required` and `readOnly` read through to the control; `form` is `internals.form`; `focus()` focuses the control; a label activation click on the host focuses the control.
- **C5-like `line-textarea`.** Only the `style.height` entry, with `auto-resize`.
  - The content fit (`height: auto`, then `scrollHeight`) is recomputed on `input`, on a component `value` write, on `formResetCallback`, on the `reset` listener, and on a `ResizeObserver` width change.
  - An inline `style` write the host did not mark stops the entry.
  - A `ResizeObserver` callback whose inline `width`, or non-host inline `height`, differs from the value seen at the previous callback counts as part of the author change (§5 G7). Content and layout-width changes resume with re-capture.
- **C6 `line-field`.** Light-DOM Field with `label`, default, `hint` and `error` slots.
  - It writes both lists on its slotted controls, the error only while shown, and `null` for an empty list (§5 G13).
  - It writes `null` on a control that leaves the default slot and on its own disconnect, only to elements it wrote to.
  - On its own connect it writes again.
  - For an undefined custom element it waits for `whenDefined`; the continuation is guarded (still slotted, Field connected), re-reads the full state and re-collects the SD9 targets.
  - It classifies a control by `'validity' in c` after definition.
  - The SD9 `MutationObserver` watches `disabled` on the state target and on its ancestor fieldsets, plus `data-disabled` on a control that matches neither `:disabled` nor `:enabled`.
  - It reflects `data-disabled`, `data-required`, `data-filled` and `data-error`.
  - It re-reads in a task after `invalid` and after `reset` on `control.form`.
  - A label click calls `control.focus()`.
- **C7 stand-in `line-fieldset`.** It slots a native `<fieldset>`, reflects `data-disabled` from `fieldset.matches(':disabled')` through an SD9-style observer, and has no `validity`.

### 3.3 Observation methods and the Firefox split

Every scenario ran twice per engine on fresh pages (`run.mjs`):

1. The **aria pass**: attribute and property reads, Playwright role and name, CDP in Chromium.
2. The **reflect pass**: the operations again, then main-world getter read-backs of `ariaLabelledByElements` and `ariaDescribedByElements`, through the open shadow root for the F1 role element.

The split is what §7.6 (`:2344-2345`) requires for Firefox. It was applied in every engine, so the method is the same everywhere.

| Method | Used for | Notes |
|---|---|---|
| Attribute reads (`getAttribute`) | every attribute entry; the C7 gate | main world, aria pass |
| Property reads | `disabled`, `validity.customError`, `willValidate`, `validationMessage`, `:state()`, `:user-invalid`, `data-*`, `style.height`, own property names, `document.activeElement` | `validationMessage` asserted where the step leaves the control unbarred |
| Playwright role and name | names, three engines | `locator.ariaSnapshot()`, parsed for the name; the same `roleUtils.ts` computation as `toHaveAccessibleName` and `getByRole` (R3 §2.4) |
| Chromium CDP `Accessibility.getPartialAXTree` (`Runtime.evaluate` → `objectId`) | name and description in Chromium | as R3 §3.3 |
| Getter read-back on the second page | described-by lists in Firefox and WebKit, and in Chromium too; the F1 role lists; removal before definition | element ids, or `null` |
| axe-core `label` rule | F1 `<label for=host>` | own page with no role locator (`f1-axe`) |
| Page log and event listeners | adoption and release counts, stops, resumes, `ResizeObserver` entries, `line-*` events, window `error` events | `__log` and `__ev` in the page |
| Facts probe (`facts.mjs`) | §2.7 and the drag table | separate page per engine and OS |
| WebKit inspector protocol (`DOM.getAccessibilityPropertiesForNode`, R3 §2.4 private path) | one read for §2.8 | WK-m only |

**Settling.** After each operation the runner waited two animation frames and two `setTimeout(0)` tasks, plus 20–50 ms for steps that read "after a task".

**Engine matrix.**

| Run | Ch | FF | WK |
|---|---|---|---|
| macOS full suite (42 scenarios, 1,357 assertions) | ✓ | ✓ | ✓ |
| Linux full suite (1,355 assertions) | ✓ | ✓ | ✓ (CI engine) |
| macOS mutants (35 variants) | ✓ | ✓ | ✓ |
| Linux mutants (35 variants) | — | — | ✓ |
| Facts probe | ✓ m/l | ✓ m/l | ✓ m/l |

**Scenarios and checks beyond the literal gate text.** Each was added to make a step observable or to show what a spec gap does:

- `lc-p5-ctlmove-enabled`: phase (5) with a second host that does not disable the control.
- `reset-form-attr-valid-default`: the form-attribute reset with a valid default value.
- The static host `aria-label` step in `f1-labels`.
- `lc-p8-limit`: the recorded limit, plus a source change while barred.
- The `#lfs[aria-labelledby]` and `#lfs2` reads in the C7 cases, with author attributes on the `<line-fieldset>` host.
- The window `error` check in C5.
- `c7-disabled`: the SD9 `data-disabled` path.

They are marked "(variant)" or "(info)" in §4.

### 3.4 Results by verdict

| | Ch-m | FF-m | WK-m | Ch-l | FF-l | WK-l |
|---|---|---|---|---|---|---|
| PASS | 465 | 419 | 405 | 465 | 419 | 398 |
| FAIL | 8 | 8 | 9 | 8 | 8 | 16 (7 of them in C5 (b) and (c), a method gap) |
| OP ERROR (`fill` on the disabled control, both passes) | 2 | 2 | 2 | 2 | 2 | 2 |
| PAGE ERROR (`ResizeObserver` loop) | 0 | 0 | 4 | 0 | 0 | 2 |
| N/A (no `moveBefore`) | 0 | 0 | 6 | 0 | 0 | 6 |

Firefox runs fewer assertions than Chromium because the CDP checks are Chromium-only. WebKit has fewer still because its `moveBefore` steps are N/A.

### 3.5 Mutation testing

Each variant breaks one rule through a switch in the prototype (`?mut=<name>`). It runs on the scenarios that gate that rule, and its verdicts are compared with the baseline run of the same build. A variant is **killed** when an assertion that passed in the baseline fails.

| Mutant | Rule or entry broken | Ch-m | FF-m | WK-m | WK-l | First check that failed |
|---|---|---|---|---|---|---|
| `adopt-twice` | adoption once per assignment (first render re-adopts, capturing own writes) | killed | killed | killed | killed | `lc-p1-noprior` (0): adoptions of `#h-nl` 2, expected 1; (1): `#c-al[aria-label]` `"H1"`, expected `null` |
| `no-restore-text` | `ariaLabel`/`ariaDescription` restore | killed | killed | killed | killed | `lc-p1-noprior` (3): `#c-al[aria-label]` `"H5"`, expected `null` |
| `no-restore-name` | name list restore | killed | killed | killed | killed | `lc-p1-noprior` (3): `#c-nl[aria-labelledby]` `""`, expected `null` |
| `bare-empty-restore` | empty capture restored with a bare `setAttribute(…, '')` | **survived** | **survived** | killed | killed | `lc-p1-prior` (4): name `"FL3"`, expected `""`; getter `["fl3"]` |
| `text-host-wins` | author `aria-label`/`aria-description` wins | killed | killed | killed | killed | `lc-p1-prior` (0): `#c-al2[aria-label]` `"H1"`, expected `"A0"` |
| `no-resume-text` | `aria-label`/`aria-description` resume on a host source change | killed | killed | killed | killed | `lc-p3-text` (3): `#c[aria-label]` `null`, expected `"H3"` |
| `no-stop` | stop on an observed author change | killed | killed | killed | killed | `lc-p3-text` (2): `"H2"`, expected `"A1"`; `lc-p3-names-attr` (2): name `"FL2"`, expected `"AuthorName"` |
| `no-mark` | marking of own writes | killed | killed | killed | killed | `lc-p1-noprior` (1): `#c-al[aria-label]` `"H1"`, expected `null` |
| `empty-is-author` | writer reads its own `""` marker as an author name | killed | killed | killed | killed | `f1-labels` (1): name `""`, expected `"Own"` |
| `no-remove-writer-list` | a re-read with no labels removes the writer list | killed | killed | killed | killed | `lab-post` (4): name `"LabelHost"`, expected `""` |
| `no-control-labels` | C1 extra labels (`control.labels`) | killed | killed | killed | killed | `lab-post` (9): name `"ForHost"`, expected both labels |
| `setter-drop-unadopted` | forwarding setters store Field's list while unadopted | killed | killed | killed | killed | `c6-move-reinsert` (0): name of `#ic` `""`, expected `"LC"` |
| `no-restore-dby` | described-by list restore | killed | killed | killed | killed | `lc-p3-names-attr` (4): `#c[aria-describedby]` `""`, expected `"authd"` |
| `no-restore-disabled` | `disabled` restore | killed | killed | killed | killed | `lc-p1-noprior` (3): `#c-dis.disabled` true, expected false |
| `disabled-no-union` | `disabled` union | killed | killed | killed | killed | `lc-p1-prior` (0): `#c-dis2.disabled` false, expected true |
| `cv-host-wins` | an author custom error wins | killed | killed | killed | killed | `lc-p1-prior` (0): message `"HostErr"`, expected `"AuthErr"` |
| `cv-release-always` | release clears only the host's own write | killed | killed | killed | killed | `lc-p1-prior` (4): `customError` false, expected true |
| `release-keeps-listeners` | release ends listeners and observers | killed **only by the variant** | same | same | same | `lc-p5-ctlmove-enabled` (1): `["line-validity-change","line-validity-change"]` on the first host. The literal gate `lc-p5-ctlmove` (4) **passed with the mutant** in all four builds |
| `no-form-reset-listener` | `reset` listener on `control.form` | killed | killed | killed | killed | `reset-form-attr` (1): `:state(user-invalid)` true, expected false |
| `no-form-reresolve` | re-resolve on a `form` attribute change | killed | killed | killed | killed | `reset-form-attr` (4) |
| `f1-no-render-reapply` | writer re-applies after a render replaces the role element | killed | killed | killed | killed | `f3-flip` (1): name `""`, expected `"FLabel"` |
| `f1-desc-no-reapply` | described-by re-applies after the flip | killed | killed | killed | killed | `f3-flip` (1): CDP description `""`, expected `"FHint"`; getter `null` |
| `field-no-null` | `null` on leave and on disconnect | killed | killed | killed | killed | `c6-ends-move-out` (1): name of `#na` `"LA"`, expected `""` |
| `field-null-all` | `null` only on elements Field wrote to | killed **only by the variant** | same | same | same | `c7-keep-moved` (1): `#lfs2[aria-labelledby]` `null`, expected `"ga"`. The literal reads of `#fsg` **passed with the mutant** in all four builds |
| `field-write-no-validity` | no reflection write on an element without `validity` | killed **only by added reads** | same | same | same | `c7-keep-moved` (0): `#lfs[aria-labelledby]` `""`, expected `null`. The literal reads of `#fsg` **passed** |
| `field-no-defined-wait` | write on a custom element only once `:defined` | killed | killed | killed | killed | `c6-deforder` (0): name `""`, expected `"L1"`; `data-required` false |
| `field-no-guard` | `whenDefined` continuation guard | killed | killed | killed | killed | `c6-removal-moved` (0): `#i2[aria-labelledby]` `""`, expected `null` |
| `field-no-reread` | continuation re-reads the full state | killed | killed | killed | killed | `c6-deforder` (0): `#f1 data-required` false |
| `field-no-recollect` | continuation re-collects the SD9 targets | **survived** | **survived** | **survived** | **survived** | — (Field's light-child lookup finds the input before definition, so the targets are already right) |
| `field-target-defined-only` + `field-no-recollect` | the same, with a lookup that needs definition | killed | killed | killed | killed | `c6-deforder` (1): `#f7 data-disabled` false, expected true. The variant alone passed every step |
| `field-no-connect-rewrite` | Field writes both lists again on its own connect | killed | killed | killed | killed | `c6-move-reinsert` (0): name of `#na` `""`, expected `"LA"` |
| `c5-height-resumes` | a height-only RO callback is not a source change, with the inline-write association kept | **survived** | **survived** | **survived** | **survived** | — (every height-only callback in the gate comes with an author inline write) |
| `c5-any-ro-resumes` | every RO callback is treated as a source change | killed | killed | killed | killed | `c5-a` (1): `style.height` `"40px"`, expected `"200px"` |
| `c5-ignore-author-inline` | a size change with a non-host inline write is part of the author change | killed | killed | killed | **survived** | `c5-c` (1): dragged height replaced by the fit (WK-l: the drag did not operate) |
| `no-restore-height` | `style.height` restore | killed | killed | killed | killed | `c5-a` (4) |

The four survivals and the three kills that came only from added reads are the **CANNOT FAIL** steps in §4 and §5.

### 3.6 Files and clean-up

These lived in `/tmp/z34-r11-probe/` and were deleted after this note was written:

- `harness.mjs`, `facts.mjs`, `run.mjs`, `scenarios.mjs`, `mutants.mjs`, `summarize.mjs`, `muttable.mjs`;
- `src/{mut,label-writer,form-control,slotted-control,field,index}.js` and `www/{lit,proto}.js`;
- the results files `results-mac.json` (564 KB) and `results-linux.json` (576 KB), the 70 mutant result files, `mutants-{mac,linux}.json` and `facts-{darwin,linux}.json`.

The results JSON is too large to quote. §4 condenses it step by step, and the appendix quotes the facts JSON whole, compacted.

## 4. Results table per gate step

**Legend.**

- Columns: Ch-m, FF-m, WK-m (macOS); Ch-l, FF-l, WK-l (Linux).
- "Step" is the scenario and its step index. A step whose operation has no assertion is folded into the next row's operation.
- "Expected" lists every assertion of the step with the spec's value. `null or []` means no element is referenced.
- Verdicts: PASS; FAIL, with the observed value; METHOD GAP; N/A; CANNOT FAIL, for a step that passed with its rule broken (§3.5).

### 4.1 C1 host-write lifecycle

| Step | Operation | Expected | Method | Ch-m | FF-m | WK-m | Ch-l | FF-l | WK-l |
|---|---|---|---|---|---|---|---|---|---|
| lc-p1-noprior (0) | (1) define; the first render adopts each control | adoptions per host = 1 (five hosts); `#c-nl[aria-labelledby]` = `""`, name `"Lab"`; `#c-al[aria-label]` = `"H1"`, `[aria-description]` = `"D1"`, name `"H1"`, CDP {H1, D1}; `#c-dis.disabled` = true; `#c-cv` {customError true, message `"HostErr"`}; `#c-db` `aria-labelledby`/`aria-describedby` = `""`, name `"FL"`, CDP {FL, FH}, getter `["fh"]` | page log; attribute; Playwright; CDP; property; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p1-noprior (1) | (2) the host values go: remove the host `aria-label`, `aria-description`, `disabled`, `custom-validity`; empty the Field | `#c-al` both attributes `null`, name `""`; `#c-dis.disabled` = false; `#c-cv` customError false; `#c-db` both attributes `null`, CDP {"", ""}, getter null or [] | attribute; Playwright; property; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p1-noprior (2) | (2) the host values come back: H5, D5, `disabled`, `HostErr2` | `"H5"`, `"D5"`, true, message `"HostErr2"` | attribute; property | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p1-noprior (3) | (4) release by a slot change (`slot="prefix"`) | every entry back to its capture (absence or false); names `""`; CDP {"", ""} | attribute; Playwright; CDP; property | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p6-disconnect (0) | (6) `host.remove()` for each host; read while detached | every entry back to its capture; `#c-db` getters null or [] | attribute; property; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p6-disconnect (1) | the detached controls appended to `body` (for names) | names `""`; CDP {"", ""} | Playwright; CDP | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p1-prior (0) | (1) define; adoption with author values (`aria-labelledby="auth"`; in a Field; `aria-label="A0"`/`aria-description="AD0"`; author `disabled`; author `AuthErr`; `""` markers from an earlier reflection write) | `"auth"`/"AuthorName"; Field replaces: `""`, "FL2", CDP {FL2, FH2}, getter `["fh2"]`; `"A0"`/`"AD0"`, CDP {A0, AD0}; disabled true; message `"AuthErr"`; `#c-em` `""`/`""`, "FL3", CDP {FL3, FH3}, getter `["fh3"]` | attribute; Playwright; CDP; property; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p1-prior (1) | (1) append a control to the already-disabled host | `#c-dis3.disabled` = true | property | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p1-prior (2) | (2) host `disabled` toggled on then off over an author-disabled control | `#c-dis2.disabled` = true | property | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p1-prior (3) | (2) Field emptied: Field writes `null` | `#c-nlf` `"auth2"`/`"auth"`, name "AuthTwo", CDP {AuthTwo, AuthorName}, getter `["auth"]` | attribute; Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p1-prior (4) | (4) release by a slot change, every control | every capture restored; `#c-em` `""`/`""`, name `""`, CDP {"", ""}, getters null or [] | attribute; Playwright; CDP; property; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p1-prior-disconnect (0) | (6) `host.remove()`; the control is appended elsewhere | while detached `["",""]`; name `""`; CDP {"", ""}; getters null or [] | attribute; Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-text (0) | adopted with H1/D1 | `"H1"`, `"D1"` | attribute | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-text (2) | (3) author `control.setAttribute('aria-label','A1')`, `('aria-description','AD1')`; then the host sets H2/D2 | `"A1"`, `"AD1"`; name `"A1"`; CDP {A1, AD1} | attribute; Playwright; CDP | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-text (3) | (3) the author removes both; then the host sets H3/D3 | `"H3"`, `"D3"`; name `"H3"`; CDP {H3, D3} | attribute; Playwright; CDP | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-text (4) | (4) release | both `null`; name `""` | attribute; Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-text-disconnect (0–1) | (3), then (6) `host.remove()` | `"H3"`, then `null` while detached; name `""` | attribute; Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-names-attr (0) | adopted inside a Field | name "FL"; CDP {FL, FH}; getter `["fh"]` | Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-names-attr (1) | (3) author `setAttribute('aria-labelledby','auth')`, `('aria-describedby','authd')` | `"auth"`; name "AuthorName"; CDP {AuthorName, AuthDesc}; getter `["authd"]` | attribute; Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-names-attr (2) | (3) Field source change: new label, error shown | name list stays the author's ("AuthorName"); described-by resumes: `""`, CDP desc "FH FE", getter `["fh","fe"]` | attribute; Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-names-attr (3) | (3) the author removes `aria-labelledby` | `""`; name "FL2" | attribute; Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-names-attr (4) | (4) release | `aria-labelledby` `null` (re-captured absence); `aria-describedby` `"authd"` (re-captured); CDP desc "AuthDesc"; getter `["authd"]` | attribute; Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-names-refl (0) | (3) author `control.ariaLabelledByElements=[auth]`, `ariaDescribedByElements=[authd]` | `""`; name "AuthorName"; CDP {AuthorName, AuthDesc}; name-list and described-by stops logged; getter `["authd"]` | attribute; Playwright; CDP; page log; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-names-refl (1) | (3) Field source change | name "AuthorName"; CDP desc "FH FE"; getter `["fh","fe"]` | Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-names-refl (2) | (3) author `ariaLabelledByElements = null` | `""`; name "FL2" | attribute; Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-names-refl (3) | (4) release | `aria-labelledby` `null`; `aria-describedby` `""` (the re-captured marker); name `""`; CDP {"", ""}; getter null or [] | attribute; Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-disabled (0–4) | adopted by a disabled host; author `control.disabled=false`; host off (resume, re-capture false); host on; release | true; false; false; true; false | property | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-disabled-b (0–2) | author `disabled=true` (host enabled); host on then off; release | true; true; true | property | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p3-cv (0–5) | adopted with H1; author `setCustomValidity('A1')`; source change 1 (H2); author clears; source change 2 (H3); release | `"H1"`; `"A1"`; `"H3"`; customError false | `validity.customError`, `validationMessage` | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p5-hostmove (0) | (5) host move: `b.append(host)` | `"H1"`, disabled true, customError true; one release on disconnect; 2 adoptions | attribute; property; page log | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p5-hostmove (1) | (5) `a.moveBefore(host, null)` | the same; 3 adoptions | attribute; property; page log | PASS | PASS | N/A | PASS | PASS | N/A |
| lc-p5-hostmove (2) | (4) release: the capture at re-adoption is still the author's absence | `null`, false, false | attribute; property | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p5-ctlmove (1) | (5) the control moves from `#h1` (H1/D1/HE1) into `#h2` (H2/D2, disabled, HE2, in a Field showing its hint) | `"H2"`, `"D2"`, disabled true, customError true; name "FL2"; CDP {FL2, FH2}; getter `["fh2"]` | attribute; property; Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p5-ctlmove (2) | (5) Playwright `fill` on the moved control | operation runs | Playwright | METHOD GAP: `fill` timed out (the control is disabled by `#h2`) | same | same | same | same | same |
| lc-p5-ctlmove (4) | (5) `control.form.reset()`, then `control.toggleAttribute('required')`; read after a task | events on `#h1` = [] | event listener | PASS, **CANNOT FAIL** (`release-keeps-listeners` passes) | same | same | same | same | same |
| lc-p5-ctlmove (5) | (4) release from `#h2` | none of `#h1`'s writes: `aria-label`, `aria-description`, `aria-labelledby`, `aria-describedby` all `null`; disabled false; customError false | attribute; property | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p5-ctlmove-enabled (1) (variant) | (5) second host enabled, no `custom-validity`: `fill`, `form.reset()`, `toggleAttribute('required')` | `line-validity-change` on `#h1` = []; any `line-*` = [] | event listener | PASS (the mutant fails it) | PASS | PASS | PASS | PASS | PASS |
| lc-p8-barred (0) | (8) adopted while barred (fieldset-disabled, `readonly`, disabled host), with and without an author error | customError true in every case | property | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p8-barred (2) | (8) the disabled hosts' `custom-validity` changes to H2; then the controls leave the barred state | host writes: `"HE"`, `"HE"`, `"H2"`; author errors kept: `"AuthErr"` × 3 | `validity.customError`, `validationMessage` | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p8-barred (3) | (8) barred again; release by slot change; unbarred | host-written controls: customError false; author controls: `"AuthErr"` | same | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p8-limit (0) (variant) | the limit, fieldset-disabled: author `A1` replaces the host's message while barred; release while barred; unbar | lost: customError false (as `:1013-1016` states) | same | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p8-limit (1) (variant) | the limit, `readonly`: the same | lost | same | PASS | PASS | PASS | PASS | PASS | PASS |
| lc-p8-limit (2) (variant) | the limit, disabled host: the same | lost (as stated) | same | FAIL: kept, `{customError: true, message: "A1"}` | same | same | same | same | same |
| lc-p8-limit (3) (variant) | disabled host: author `A1` while barred; host source change to H2 while barred; unbar | `"A1"` (an author custom error wins) | same | FAIL: `"H2"` | same | same | same | same | same |

### 4.2 C1 labelling, the F1 label cases and the form-attribute reset

| Step | Operation | Expected | Method | Ch-m | FF-m | WK-m | Ch-l | FF-l | WK-l |
|---|---|---|---|---|---|---|---|---|---|
| lab-nojs (0–2) | JavaScript off: names; click the wrapping label; click `<label for=input>` | "Wrap", "ForCtl"; focus `cw`; focus `cf` | Playwright; `activeElement` | PASS | PASS | PASS | PASS | PASS | PASS |
| lab-preupgrade (0–2) | the same, before upgrade | the same | the same | PASS | PASS | PASS | PASS | PASS | PASS |
| lab-post (0–1) | `<label for=host>`; click it | "LabelHost"; focus `cA` | Playwright; `activeElement` | PASS | PASS | PASS | PASS | PASS | PASS |
| lab-post (2–3) | `host.focus()`; click Field's label | focus `cB`; focus `cB` | `activeElement` | PASS | PASS | PASS | PASS | PASS | PASS |
| lab-post (4–5) | `for` changed away and back | name `""` and `aria-labelledby` `null`; then "LabelHost" | Playwright; attribute | PASS | PASS | PASS | PASS | PASS | PASS |
| lab-post (6–7) | host moved into and out of a wrapping `<label>` | contains "LabelHost" and "Wrapper"; then "LabelHost" | Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| lab-post (8) | author `aria-labelledby` and `aria-label` inside a wrapping `<label>` | "AuthorN", `"an"`; "AuthorL" | Playwright; attribute | PASS | PASS | PASS | PASS | PASS | PASS |
| lab-post (9) | `<label for=input>` plus `<label for=host>` | contains "ForInput" and "ForHost" | Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| lab-post (10) | the host `id` changes away from the label's `for` | `""` | Playwright | PASS | PASS | PASS | PASS | PASS | FAIL: "Gx" (stale `labels`, §2.8) |
| lab-post (11) | the host `id` changes back | "Gx" | Playwright | PASS | PASS | PASS (FAIL `""` in the development run) | PASS | PASS | PASS |
| lab-post (12) | host `aria-label` over the labels; author `aria-label` wins; host `aria-description` | "HostL", CDP {HostL, HostD}; "AuthL" | Playwright; CDP; attribute | PASS | PASS | PASS | PASS | PASS | PASS |
| lab-post (13) | the host `aria-description` does not replace the author's | `"AuthD"`; CDP desc "AuthD" | attribute; CDP | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-labels (0) | `<label for=host>`, with an own name element | "Own Email"; getter `["own","l1"]` | Playwright; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-labels (1–2) | `for` changed away and back | "Own"; "Own Email" | Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-labels (3) | the host `id` changes to `fc1b` | "Own" | Playwright | PASS | PASS | FAIL: "Own Email" | PASS | PASS | FAIL: "Own Email" |
| f1-labels (4) | the host `id` changes back | "Own Email" | Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-labels (5) (variant) | a host `aria-label` present at the first render | "HostStatic"; role `aria-labelledby` `null` | Playwright; attribute | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-labels (6) | `host.setAttribute('aria-label','HostL')` after the first render | "HostL" | Playwright | FAIL: "Own Email" | same | same | same | same | same |
| f1-labels (7) | the host `aria-label` removed | "Own Email" | Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-labels (8) | the `""` marker does not stop later writes: a second label is added | `""`; "Own Email Second" | attribute; Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-labels (9) | a re-read with no labels removes only the writer's list | role `aria-labelledby` `null`; `aria-description` `"x"` kept; name `""` | attribute; Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-axe (0) | axe `label` rule on `<label for=host>` | 0 violations | axe-core 4.14.1 | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-writer-seq (0) | (1) adoption with host H1/D1 | `"H1"`, name H1, `"D1"`, CDP {H1, D1} | attribute; Playwright; CDP | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-writer-seq (1) | (2) host H2/D2 | H2, D2 | the same | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-writer-seq (2) | (3) input A1/AD1, then host H3/D3 | A1, AD1 | the same | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-writer-seq (3) | (4) the input removes both, then host H4/D4 | H4, D4 | the same | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-writer-seq (4) | (5) release: out of the default slot | both `null`; name `""`; CDP {"", ""} | the same | PASS | PASS | PASS | PASS | PASS | PASS |
| f1-early-restore (0–1) | definition in `<head>`; type; navigate away; `goBack` | restore logged; value "typed"; name "EarlyLabel" | page log; property; Playwright | PASS (restore after the first render: the pre-render branch is a METHOD GAP) | same | same | same | same | same |
| reset-form-attr (0) | a user edit leaves the control `:user-invalid` | `:user-invalid` true; host `:state(user-invalid)` true; Field `data-error` true | property; `:state()`; attribute | PASS | PASS | PASS | PASS | PASS | PASS |
| reset-form-attr (1) | `f.reset()`, read after a task | host state false; Field `data-error` false | `:state()`; attribute | FAIL: Field `data-error` true (the host state passes) | same | same | same | same | same |
| reset-form-attr (2) | user edit again | true; true | the same | PASS | PASS | PASS | PASS | PASS | PASS |
| reset-form-attr (3) | click `f`'s reset button, read after a task | false; false | the same | FAIL: Field `data-error` true | same | same | same | same | same |
| reset-form-attr (4) | `form` attribute changed to `g`; edit; `g.reset()` | false; false | the same | FAIL: Field `data-error` true | same | same | same | same | same |
| reset-form-attr-valid-default (0–1) (variant) | default value valid; edit to empty; `f.reset()` | `data-error` true, then false | property | PASS | PASS | PASS | PASS | PASS | PASS |

### 4.3 F3, C5, C6 and C7

| Step | Operation | Expected | Method | Ch-m | FF-m | WK-m | Ch-l | FF-l | WK-l |
|---|---|---|---|---|---|---|---|---|---|
| f3-flip (0) | before the flip | "FLabel"; CDP {FLabel, FHint}; getter `["fhF"]`; outside a Field "GLabel" | Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| f3-flip (1) | forced fallback flip | role is `#fb`; "FLabel"; CDP {FLabel, FHint}; getter `["fhF"]`; "GLabel" | property; Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| c5-a (0) | adopted: the host fits the content | `style.height` equals the fit; `style.width` `""` | inline style read | PASS | PASS | PASS | PASS | PASS | PASS |
| c5-a (1) | (a) `textarea.style.height='200px'`, then its height-only RO callback | `"200px"` stands | property | PASS, **CANNOT FAIL** for a height-only-resumes break (`c5-height-resumes`) | same | same | same | same | same |
| c5-a (3) | container 400 → 300 px | the host resumed and refits; re-capture = `200px` | property; page log | PASS | PASS | PASS | PASS | PASS | PASS |
| c5-a (4) | release | `200px` restored; no own property; (added) no window error | property; window `error` listener | FAIL (added check): `ResizeObserver loop completed with undelivered notifications` | same | same (also a `pageerror`) | same | same | same (also a `pageerror`) |
| c5-b (1) | (b) vertical-only drag (+60 px, same x) | the dragged height stands; `style.width` `""` | property | PASS | PASS | PASS | PASS | PASS | METHOD GAP: the mouse did not operate the resizer |
| c5-b (3) | container 400 → 300 px | the host resumed; re-capture = the dragged height | property; page log | PASS | PASS | PASS | PASS | PASS | METHOD GAP |
| c5-b (4) | release | the dragged height restored; no own property; (added) no window error | property; window `error` | FAIL (added check): RO loop error | same | same (also a `pageerror`) | same | same | METHOD GAP |
| c5-c (1) | (c) diagonal drag | `style.width` px; the dragged height stands | property | PASS | PASS | PASS | PASS | PASS | METHOD GAP |
| c5-c (3) | container 400 → 300 px | the dragged height stands (layout width 366 px) | property; layout | PASS | PASS | PASS | PASS | PASS | METHOD GAP |
| c5-c (4) | Playwright `fill` | the host resumed; re-capture = the dragged height | property; page log | PASS | PASS | PASS | PASS | PASS | METHOD GAP |
| c5-c (5) | release | the dragged height restored; no own property; no window error | property; window `error` | PASS | PASS | PASS | PASS | PASS | METHOD GAP |
| c5-reset (0–1) | type four lines; `form.reset()` | fit; value "one" and the height fits it | property | PASS | PASS | PASS | PASS | PASS | PASS |
| c6-ends-move-out (0) | native, F1 and `<line-input>` inside Fields | "LA", "LB", "LC"; CDP {LA, HA}, {LB, HB}, {LC, HC}; getters `["ha"]`, `["hb"]`, `["hcc"]` | Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| c6-ends-move-out (1) | each control moved to `body` | native: name `""`, no attributes, no description; F1: "ForFC", no description; `<line-input>`: "ForHost", no `aria-describedby`, no description; getters null or [] | Playwright; attribute; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| c6-ends-disconnect (0) | each Field removed with its control; read while detached | native: no attributes; F1 role: no Field label or hint (own name allowed); `<line-input>` control: no attributes, getters null or [] | attribute; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| c6-move-reinsert (0) | Fields removed and re-inserted | as c6-ends-move-out (0) | Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| c6-move-reinsert (1) | `<line-input>`: Field removed, control released into `body` | no `aria-labelledby`/`aria-describedby`; name `""`; getter null or [] | attribute; Playwright; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| c6-move-moveBefore (0–1) | the same with `moveBefore` | the same | the same | PASS | PASS | N/A | PASS | PASS | N/A |
| c6-deforder (0) | parsed inside Fields, then `define('test-fc','line-input')` | "L1", CDP {L1, H1}; "L4", CDP {L4, H4}; hosts with no `aria-labelledby`; `data-required`, `data-disabled`, `data-filled` for each kind; no `line-validity-change`; getters `["h1"]`, `["h4"]` | Playwright; CDP; attribute; property; listener; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| c6-deforder (1–2) | `input.toggleAttribute('disabled')` twice (after a task) | `data-disabled` true, then false | property | PASS, **CANNOT FAIL** with the light-child lookup (`field-no-recollect`) | same | same | same | same | same |
| c6-deforder (3) | `fieldset.toggleAttribute('disabled')` on the ancestor | true | property | PASS | PASS | PASS | PASS | PASS | PASS |
| c6-deforder-append (0) | one `appendChild` per Field holding a defined control | as c6-deforder (0) | as above | PASS | PASS | PASS | PASS | PASS | PASS |
| c6-removal-moved (0) | undefined controls moved to `body`, then defined | no attributes on the hosts or the input; host and F1-role getters null or [] | attribute; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| c6-removal-removed (0) | Fields removed with the undefined controls, then defined | no attributes; getters (native, not upgraded) null or [] | attribute; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| c6-nested-fieldset (0–5) | outer disabled and inner enabled; inner on; outer off; inner off; inner on; outer on and inner off | `data-disabled`: true, true, true, false, true, true (native and `<line-input>`) | property | PASS | PASS | PASS | PASS | PASS | PASS |
| c7-keep-moved (0) | inside a Field | `#fsg[aria-labelledby]` `"ga"`; `#lfs[aria-labelledby]` `null` (added); `#lfs2` `"ga"` (variant) | attribute | PASS | PASS | PASS | PASS | PASS | PASS |
| c7-keep-moved (1) | `<line-fieldset>` moved to `body` | `#fsg` `"ga"`/`"gd"`; `#lfs2` `"ga"`/`"gd"` (variant) | attribute | PASS; the `#fsg` reads **CANNOT FAIL** (`field-null-all`, `field-write-no-validity`) | same | same | same | same | same |
| c7-keep-removed (0–1) | the Field removed | the same | attribute | PASS; `#fsg` **CANNOT FAIL** | same | same | same | same | same |
| c7-disabled (0–2) | slotted fieldset disabled; enabled with the ancestor disabled; ancestor enabled | `<line-fieldset>` and Field `data-disabled`: true, true, false | property | PASS | PASS | PASS | PASS | PASS | PASS |

## 5. Spec gaps and contradictions found

Each item gives the spec locator, the observed behaviour and the prototype's choice where one was needed. They are flagged, not resolved.

1. **G1 — The F1 writer misses a later host `aria-label`.** Locators: `:541-546`, re-read triggers; `:536-537`, the rendered `aria-label` is an author name that ranks before the labels; `:588`, acceptance.
   - The writer re-reads on connect, on `slotchange`, after a render that creates or replaces the role element, and on `for`, `id` and child-list mutations.
   - Setting the host's `aria-label` after the first render re-renders the same role element, so no trigger fires. The writer's `ariaLabelledByElements` list then outranks the new `aria-label`.
   - Observed: "Own Email" instead of "HostL" in six builds. A repair variant that re-reads after every render passed in Ch-m, FF-m and WK-m.
   - The removal of the host `aria-label` has the opposite effect and passes only because the list was never removed.
2. **G2 — Field cannot learn of a reset through the control's `form` attribute for an SD6 host.** Locators: `:1111-1114` (gate) against `:1338-1343` (Field re-reads after its control's form owner fires `reset`).
   - The host's form owner (`internals.form`) is `null` when only the slotted input names `f`.
   - The host clears its state (PASS), but Field's `data-error` stays (FAIL, six builds).
   - The host's `line-validity-change` reaches Field only when the reset also changes validity (valid-default variant, PASS).
   - The spec gives the host no event for a change of `user-invalid` alone, and gives Field no path to the slotted input's form.
3. **G3 — Custom validity: a source change while barred overwrites the author's message.** Locators: `:1007-1012` against the recorded limit at `:1013-1016` and §7.7.1 (`:2398`).
   - While `willValidate` is false, the comparison is `customError` against "the last write was non-empty", so an author message that replaced the host's reads as the host's own.
   - At the next host source change, the host writes over it: `"H2"` replaced `"A1"` in six builds.
   - The recorded limit names only release. The same blindness also loses the author's message at a source change.
4. **G4 — The recorded limit depends on restore order, which the spec does not fix.** Locator: `:1013-1016`.
   - The prototype restores the `disabled` entry before custom validity.
   - When the barring comes from the host's own `disabled`, the control is unbarred by the time custom validity is released. The host can then compare messages, and keeps the author's (six builds).
   - With fieldset-disabled and `readonly`, the limit occurs as stated.
   - Neither the spec nor §7.7.1 orders the restores, so whether a disabled host loses the author message depends on the implementation.
5. **G5 — Phase (5)'s dispatch check cannot fail, and its `fill` cannot run.** Locator: `:1090-1093`.
   - The second host is "disabled, with a `custom-validity`". The disabled control makes Playwright's `fill` time out in every build.
   - The custom error keeps the control invalid through the `fill`, the reset and the `required` toggle. A first host that kept its listeners has no validity change to report, and the mutant passes the step in all four builds.
   - With the second host enabled and without `custom-validity`, the mutant dispatched two `line-validity-change` events.
6. **G6 — The C5 `ResizeObserver` write raises the observer's loop error.** Locators: `:1291-1293` and SD32 (`:2627`), which recompute "on a `ResizeObserver` of the control" with no deferral.
   - Writing `style.height` inside the observer's callback, at a resume on a width change, fires `ResizeObserver loop completed with undelivered notifications` on `window` in all three engines. WebKit also reports it as a page error.
   - Whether an `ErrorEvent` on `window` counts against MANIFESTO Law 9 ("No error reaches the consumer", `:55`) is `[INFERENCE]`, left to the spec.
   - The mutant `c5-ignore-author-inline` produced eight such errors in a single case.
7. **G7 — C5: "arrives together" has no observer-level definition.** Locators: `:1298-1300` and §7.7.1 `style.height` (`:2400`).
   - The `MutationObserver` record (a microtask after the inline write) and the `ResizeObserver` callback (at the next rendering step) arrive separately.
   - The prototype's choice: a `ResizeObserver` callback is part of the author change when the inline `width`, or a non-host inline `height`, differs from the value seen at the previous callback.
   - With this choice (c) passed in five builds; without the association (`c5-ignore-author-inline`) the drag resumed the host at once.
8. **G8 — C5 (a)'s height-only step cannot tell the two C5 rules apart.** Locator: `:1316`.
   - The only height-only resize in case (a) is the one the author's `200px` write causes, so it always arrives with a non-host inline write.
   - A host that treats a height-only callback as a source change, but honours the inline-write association, passes (`c5-height-resumes` survived in four builds).
   - Only a break of both rules fails it (`c5-any-ro-resumes`).
   - No step resizes the height with no inline write (a `rows` or CSS change, for example).
9. **G9 — C5 (b) and (c) cannot run in Linux WebKit, and the drag writes differ by engine.** Locators: `:1318-1324`, with the `[INFERENCE]` at `:1323-1324`; `:1303-1308`.
   - The Playwright mouse never operated the resizer in WK-l, which is CI's engine (§7.6 `:2340`).
   - The engines write different inline styles during a drag:
     - macOS Firefox writes an inline `width` on a vertical-only drag when the textarea's width is intrinsic.
     - WebKit writes inline margins on both drag kinds.
     - After `removeProperty('height')`, an empty `style=""` attribute stays in every engine.
   - The spec's gate fixture (`width: 100%`) avoids the Firefox case.
   - Neither the WebKit margins nor the leftover `style=""` attribute is a host write, so release leaves them, and the spec's "exactly its captured inline `style.height`" (`:1312-1313`) holds only for `height`.
10. **G10 — The C7 keeps-author-attributes gate cannot fail.** Locators: `:1460-1463` against `:1368-1369`; Field writes on its slotted element, which here is the `<line-fieldset>` host.
    - The gate reads the attributes of the native `<fieldset>` inside `<line-fieldset>`, which no Field rule ever writes.
    - A Field that writes `null` on every slotted element, or writes reflection on an element without `validity`, leaves those attributes unchanged and passes (`field-null-all` and `field-write-no-validity`, four builds).
    - Author attributes on the `<line-fieldset>` host, or a read of the host's own attributes, fail both mutants.
11. **G11 — The mechanism for marking own writes is not specified.** Locators: `:376-379`; SD48 (4).
    - `MutationObserver` records are delivered after the write's call stack has unwound, so a flag set around the write cannot mark them.
    - The prototype's choice: hand pending records to the author path, write, then discard the records the write produced with `takeRecords()`.
    - Engine facts this choice relies on: every engine queues a record for a reflection write on an existing `""` marker and for a same-value `setAttribute`, and none for `= null` when the attribute is absent.
12. **G12 — Adoption at the first connect comes before the first render.** Locator: `:975-979`.
    - The default slot does not exist when the host first connects, so the prototype found the control among light children with no `slot` attribute.
    - For C5, the textarea is not in the flat tree at that moment and has no box: the content fit gave `NaNpx` until the fit was deferred to the first update.
    - The spec says neither how connect finds the control nor when C5 first measures.
13. **G13 — What Field writes when it is "emptied" is unspecified.** Locator: phase (2) at `:1079-1080` ("removed or emptied, for which Field writes `null`") against C6 `:1369-1372`, which lists `null` only for a control leaving the slot and for Field's disconnect.
    - The prototype's choice: `null` for any empty list. Phase (2) passed with it.
    - Whether an empty array counts as "Field forwards none" is also unstated.
14. **G14 — How Field finds an SD6 host's slotted control decides whether a gate step can fail.** Locator: `:1352-1355`, which leaves the lookup to the C6 spec.
    - The prototype's choice: a light-DOM child `input`, `textarea` or `select` of a custom-element control. This lookup works before definition, so the `whenDefined` re-collection (`:1365-1367`) is redundant, and the late `disabled` toggles in the definition-order gate cannot fail (`field-no-recollect` survived).
    - With a lookup that needs the defined class, the same gate kills the mutant.
15. **G15 — The name list's resume is undefined when the author's change is itself a removal.** Locators: `:998`; §7.7.1 name list (`:2393`).
    - "Resumes when the author's value is removed" leaves open what happens when the author's change removes the captured `aria-labelledby` while the host writes a list.
    - The prototype's choice: such a removal stops the name list until the next adoption.
    - No gate step exercises it.
16. **G16 — WebKit's `labels` NodeList is stale after an `id` change.** Locators: `:588` and `:1060`.
    - Not a gap in the spec text, but the platform defeats the labels source the spec uses for the writer: `ElementInternals.labels` and `control.labels` (§2.8).
    - Failed in WK-m and WK-l for the F1 element in every run, and intermittently for C1. The accessibility tree itself updates.
17. **G17 — Settled `[INFERENCE]` marks the spec can cite** (§2.7):
    - `:992-997`: author reflection writes are observable.
    - `:986-988` and §7.7.1 described-by: WebKit keeps the list on a bare `setAttribute('aria-describedby', '')`, so remove-then-set is required there; Chromium and Firefox clear it either way.
    - `:1004-1005`: `customError` does not depend on barring, so reading it before `disabled` applies changes nothing.
    - `:1016-1018`: `validationMessage` is verbatim while `willValidate`, and `""` while barred.
    - `:977-979` and `:1374-1376`: a move and `moveBefore()` both disconnect and reconnect, with no `slotchange`.
    - `:1303-1308`: the diagonal drag writes an inline px `width` in five builds, and the container resize then changes no layout width.
    - `:1323-1324`: the Playwright mouse works the resizer in five builds, not in Linux WebKit.
18. **G18 — The early-restore case (`:608-609`, "before the first render") was not reproduced.** With the definition in `<head>` and a Playwright back navigation, the restore arrived after the first render in six builds. The F1 case needs a method that delivers a restore before the first render.

## 6. Open questions

These are for the spec revision and for Miguel. None is decided here.

1. **G1.** Does the F1 writer also re-read when the host's `aria-label` or `aria-description` changes, or after every render? Evidence: §2.2; a repair variant passed in three engines.
2. **G2.** How does Field learn of a reset through a slotted control's `form` attribute?
   - (a) The SD6 host fires an event when its `user-invalid` state changes.
   - (b) Field resolves the form owner through the SD6 slotted control.
   - (c) The host's `form` reads through to the control.
   - Or the gate drops Field's `data-error` for this case.
3. **G3, G4.** Is the source-change loss while barred accepted and recorded beside the release limit, or does the rule change (for example, the host does not write while barred)? Does the spec fix the restore order (`disabled` before custom validity), which removes the loss for a disabled host?
4. **G5.** Should phase (5)'s second host stay "disabled, with a `custom-validity`"? With them, `fill` cannot run and the dispatch check cannot fail. Should the dispatch check move to an enabled second host without `custom-validity`, as in the variant?
5. **G6.** Does C5 defer its height write out of the `ResizeObserver` callback (for example to the next animation frame), or accept the loop `ErrorEvent`? Does Law 9 cover it?
6. **G7, G8.** Does the spec define "arrives together" in observer terms? Does C5 (a) gain a height-only resize with no inline write (a `rows` change, for example), so that "a height-only callback is not a source change" can fail on its own?
7. **G9.** With the Playwright mouse inert on the Linux WebKit resizer, do C5 (b) and (c) run on macOS WebKit under a §7.6 exception (as SD41), or does another method for Linux WebKit need probing (headed, `xdotool`)? Do the WebKit inline margins left by a drag need a sentence?
8. **G10.** Should the C7 gate put the author attributes on the `<line-fieldset>` host, or read the host's own attributes, so the gate can fail?
9. **G11, G12, G13, G15.** Does the spec name:
   - `takeRecords()` marking (G11);
   - the connect-time lookup and C5's first measurement (G12);
   - Field's write for an emptied slot and whether `[]` counts as none (G13);
   - the name-list resume after an author removal (G15)?
10. **G14.** Which lookup does C6 use for an SD6 host's slotted control? If it is the light-DOM child, the `whenDefined` re-collection is redundant, and the late-definition toggle steps need another way to fail.
11. **G16.** With WebKit's `labels` stale after an `id` change, does the `id`-change acceptance stay as a three-engine claim, become a recorded WebKit gap, or does the writer get another labels source (for example a root scan for `label[for=id]`)? Upstream WebKit status was not searched.
12. **G18.** Which method delivers a form-state restore before the first render (for example a render delayed behind a promise, or a definition that runs while the document is still parsing)?

## 7. Addendum (round 29, `0225e20`)

Main asked on 2026-12-09 for an addendum after coherence review round 29. The spec at `0225e20` carries nine `[INFERENCE: pending R11 addendum]` marks:

- **Item 1 (F1 writer re-read):** `:558`, `:610`, and the SD43 row (`:2784`).
- **Item 2 (reset listener phases):** `:974`, `:1205-1206`, `:1461-1462`, and the SD6 row (`:2747`).
- **Item 3 (phase (8) order run):** `:1177-1178`, and the SD48 row (`:2789`).

Main added three items with no mark: item 4 (Field's SD6 lookup), item 5 (the F3 flip) and item 6 (C5's pending height frame). This section executes all six literally as the revised spec words them. The method is the same as §3: a throwaway prototype outside the repo, the aria and reflect pages per engine (the Firefox split of §7.6), and a mutant for every rule.

### 7.1 Method changes from §3

- **Prototype.** A new reduced prototype in `/tmp/z34-r11-probe/`, deleted after this section was written. It has:
  - an F1 element `test-fc`;
  - a C1 host `line-input`, with:
    - adoption and release;
    - Field's stored lists;
    - `user-invalid` read on `change`, `focusout`, a capture-phase `invalid`, and a task after `reset`;
    - the `reset` listener on `control.form`, re-resolved on a `form` attribute change;
    - the `disabled` union entry;
    - custom validity with the round-29 order: restore `disabled` first, then compare, then apply the pending value (`:1057-1064`).
  - a C5 host `line-textarea`, with `style.height`, auto-resize and the frame deferral;
  - a C6 `line-field` written to the round-29 text (`:1452-1503`);
  - a probe Field, `probe-field`, which writes `ariaLabelledByElements` and `ariaDescribedByElements` on its slotted control on connect and on `slotchange`, and nothing else (as R3 §3.2);
  - a `<line-select>` stand-in: a form-associated light-DOM host, `required`, with no value and `setValidity({ valueMissing })`. It sets `:state(user-invalid)` on a capture-phase `invalid` and clears it in `formResetCallback`, and on connect it appends a hidden `<select form="">` as a direct, unslotted light-DOM child, the machine input of a light-DOM family (`:415-421`).
- **Labels.** The F1 writer resolves its labels itself: `<label for>` matched against the host's `id` attribute, plus an ancestor `<label>` without `for`. It reads no `labels` NodeList (`:984`; R11 §5 G16).
- **Choice: frame deferral scope.** The C5 host defers to the next animation frame only the height write a `ResizeObserver` callback causes. Writes caused by `input` and reset stay synchronous (§7.4 G21).
- **Choice: frame callback.** The frame callback keeps the control it was scheduled for in a closure and has no adoption check, so only `cancelAnimationFrame` on release stops its write (§7.4 G20).
- **Builds.** Chromium 159.0.8154.6, Firefox 159.0 (build 1572) and WebKit 27.2 (build 2388), on macOS 27.2.1 arm64 (Node 22.23.5) and in `mcr.microsoft.com/playwright:v1.65.1-noble` on arm64 (Node 26.13.1), with Playwright 1.65.1 and Lit 3.3.3 from the worktree.
- **Repeats.** The reset and frame scenarios ran three more times in every macOS engine and in Linux WebKit.
- **Test harness.** The C5 frame cases release from a second `ResizeObserver`, created after the host's, so its callback runs after the host's callback in the same rendering update. That observer disconnects itself before it releases. Without that disconnect, removing the observed textarea inside its own callback raised the `ResizeObserver` loop error in Chromium; the error came from the test's observer, not the host.

### 7.2 Results per step

Every assertion passed in every build: Ch-m 90/90, FF-m 85/85, WK-m 85/85, Ch-l 90/90, FF-l 85/85, WK-l 85/85. Firefox and WebKit run fewer because the CDP checks are Chromium-only. The repeats were 3 × 120/120 in the macOS engines and 3 × 40/40 in Linux WebKit. There was no FAIL, no METHOD GAP and no page error.

| Step | Operation | Expected | Method | Ch-m | FF-m | WK-m | Ch-l | FF-l | WK-l |
|---|---|---|---|---|---|---|---|---|---|
| **1. F1 writer re-read in `updated()`** (`:550-558`, acceptance `:603-613`) | | | | | | | | | |
| ad-f1-aria (0) | first render; `<label for=fc1>` and an own name element; `fc3` has `aria-label="HostStatic"` at the first render | "Own Email", getter `["own","l1"]`; "HostStatic", role `aria-labelledby` `null` | Playwright; getter; attribute | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-f1-aria (1) | `host.setAttribute('aria-label','HostL'); await host.updateComplete` | read right after `updateComplete`: role `aria-label` `"HostL"`, `aria-labelledby` `null`; name "HostL"; getter null or []; the log shows `updated()` (changed `hostAriaLabel`), then a writer re-read that saw the role's `aria-label` "HostL" | attribute; Playwright; getter; page log | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-f1-aria (2) | `host.removeAttribute('aria-label'); await host.updateComplete` | right after: `aria-label` `null`, `aria-labelledby` `""`; name "Own Email"; getter `["own","l1"]`; re-read after `updated()` | the same | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-f1-aria (3) | `host.setAttribute('aria-description','HD'); await host.updateComplete` | name "Own Email"; CDP description "HD"; re-read after `updated()` | Playwright; CDP; page log | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-f1-aria (4–5) | (extra) host `id` changed away and back, with the writer's own label resolution | "Own", then "Own Email" | Playwright | PASS | PASS | PASS | PASS | PASS | PASS |
| **2. Reset listener phases** (`:970-974`, gate `:1197-1206`, Field `:1452-1462`) | | | | | | | | | |
| ad-reset-input-first (0) | `define('line-input')`, then `define('line-field')` | the host's listener is registered first, in the capture phase | page log | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-reset-input-first (1–5) | edit to `:user-invalid`; `f.reset()`; edit; click `f`'s reset button; `form` → `g`, edit, `g.reset()` | after each reset, read after a task: host `:state(user-invalid)` false and Field `data-error` false; the host's reset task ran before Field's | `:state()`; attribute; page log | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-reset-field-first (0) | `define('line-field')`, then `define('line-input')` | **Field's listener is registered first**; the host's is in the capture phase | page log | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-reset-field-first (1–5) | the same five operations | the same; the host's reset task still runs first | the same | PASS | PASS | PASS | PASS | PASS | PASS |
| **3. Phase (8) order run** (`:1171-1178`) | | | | | | | | | |
| ad-p8-order (0–1) | (1) adopt with the host enabled and `custom-validity="H1"`; (2) `host.setAttribute('disabled','')` | message `"H1"`; control disabled | `validity`; property | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-p8-order (3) | (3) `control.setCustomValidity('A1')`; (i) release by slot change while the host is disabled | control enabled; `A1` kept (`validationMessage` `"A1"`) | property; `validity` | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-p8-order (4) | (3), then (ii) `host.setAttribute('custom-validity','H2')`, `await host.updateComplete`, `host.removeAttribute('disabled')` | `A1` kept | `validity` | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-p8-order (5) | (3), then (ii) with both host writes in one task, no `await` between | `A1` kept | `validity` | PASS, **CANNOT FAIL** (G19) | same | same | same | same | same |
| **4. Field's SD6 lookup limited to three tags** (`:1473-1481`; C11 cross-gate `:1773-1776`) | | | | | | | | | |
| ad-c11-cross (0) | `<line-field>` around a `required` stand-in with no value, inside form `f` | the hidden `<select form="">` is a direct, unslotted light child with no form owner; 0 `FormData` entries | property | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-c11-cross (1) | trusted click on `f`'s submit button | submission blocked; stand-in `:state(user-invalid)`; Field `data-error` | property; `:state()`; attribute | PASS (the step cannot fail for this mutant by construction: the error is read on the host) | same | same | same | same | same |
| ad-c11-cross (2) | `f.reset()`, read after a task | stand-in state false; Field `data-error` false | `:state()`; attribute | PASS | PASS | PASS | PASS | PASS | PASS |
| **5. F3 flip** (`:730-735`; C6 `:1570-1573`) | | | | | | | | | |
| ad-f3-flip (0) | before the flip: the F1 element in `probe-field`, in `line-field`, and outside both with a `<label for>` | names "PLabel", "LLabel", "OLabel"; CDP descriptions "PHint", "LHint"; getters `["ph"]`, `["lh"]` | Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-f3-flip (1) | forced fallback flip on all three | each role element replaced (`#fb`); the same names, descriptions and getters on the new role element | property; Playwright; CDP; getter | PASS | PASS | PASS | PASS | PASS | PASS |
| **6. Release cancels C5's pending height frame** (`:1025-1028`; deferral `:1385-1388`) | | | | | | | | | |
| ad-c5-cancel-slot (0) | container 400 → 250 px; after the host's RO callback schedules its frame, a later RO callback releases by slot change | order: frame scheduled, then release; the release cancelled the frame; no height write from the frame; `style.height` `""` (the captured absence) after two frames; no window error | page log; inline style; window `error` | PASS | PASS | PASS | PASS | PASS | PASS |
| ad-c5-cancel-disconnect (0) | the same, with release by `host.remove()` | the same | the same | PASS (the outcome checks cannot fail: G20) | same | same | same | same | same |
| ad-c5-raf (0) (extra) | container 400 → 250 px, no release | `style.height` is the new content fit, written from the frame; no `ResizeObserver` loop `ErrorEvent` (R11 §2.6 G6, now deferred) | property; page log; window `error` | PASS | PASS | PASS | PASS | PASS | PASS |

### 7.3 Mutation results

"Killed by" lists the assertions that passed in the baseline and failed under the mutant. They are the same in all six builds, except that Chromium's CDP checks add kills for the F3 mutants. Log-only kills are instrumentation and do not count as the gate failing.

| Mutant | Rule broken | Ch-m | FF-m | WK-m | Ch-l | FF-l | WK-l | Killed by |
|---|---|---|---|---|---|---|---|---|
| `f1-mo-reread` | the re-read runs in an attribute `MutationObserver` callback on the host, not in `updated()` | killed | killed | killed | killed | killed | killed | ad-f1-aria (1): name "Own Email" (expected "HostL"); right after `updateComplete`, `aria-labelledby` `""`; getter `["own","l1"]`. (2): name `""` (expected "Own Email"). The callback runs before Lit renders the new `aria-label`, as `:555-556` reasons |
| `host-reset-noncapture` | the host's `reset` listener without capture | killed | killed | killed | killed | killed | killed | ad-reset-field-first (2), (4), (5): Field `data-error` true, and Field's task ran first. In the `<line-input>`-first run only the log check fails, because the host's non-capture listener is registered first and still runs first, as `:1202-1204` foresees |
| `cv-compare-before-restore` | release and `disabled` removal compare custom validity before restoring `disabled` | killed | killed | killed | killed | killed | killed | ad-p8-order (3): customError false (`A1` cleared). (4): message `"H2"`. **(5), the same-task form, passed with the mutant** (G19) |
| `field-lookup-unrestricted` | Field's SD6 lookup applied to any custom element | killed | killed | killed | killed | killed | killed | ad-c11-cross (2): Field `data-error` stays true after `f.reset()`. Field resolved the form owner through the hidden `<select form="">`, whose `form` is `null` |
| `f1-no-render-reapply` | the writer does not re-read after the flip's render | killed | killed | killed | killed | killed | killed | ad-f3-flip (1): names `""` in both Fields and outside |
| `f1-desc-no-reapply` | the described-by list is not re-applied after the flip | killed | killed | killed | killed | killed | killed | ad-f3-flip (1): getters `null`; CDP description `""` in Chromium |
| `c5-no-cancel-raf` | release does not cancel the pending frame | killed | killed | killed | killed | killed | killed | ad-c5-cancel-slot: the frame wrote `style.height` (`"80px"` in WK-m) after the restore, so it reads non-empty. ad-c5-cancel-disconnect: **only the log checks fail**, because the frame's fit on the detached textarea is not a valid length (`NaNpx`), so the write is dropped (G20) |
| `c5-no-cancel-raf-guarded` | no `cancelAnimationFrame`, but the frame callback skips a control the host no longer holds | killed by instrumentation only | same | same | same | same | same | only the log check "release cancelled the frame"; every outcome check passed (G20) |

### 7.4 Spec gaps and contradictions found (continuing §5)

19. **G19 — The order run's case (ii) cannot fail when its two host writes coalesce.** Locator: `:1174-1176`, "(ii) `host.setAttribute('custom-validity', 'H2')` and `host.removeAttribute('disabled')`".
    - The text does not say whether an update separates the two writes. On a Lit host, two attribute writes in one task coalesce into one update, and the outcome depends on the order in which that update handles the two changed properties.
    - The prototype handles `disabled` first. Under `cv-compare-before-restore` it then had no pending value to apply: the source change came later in the same update, after `disabled` was restored, so the comparison could read `A1`.
    - Result: the same-task form passed with the mutant in six builds, while the form with `await host.updateComplete` between the writes killed it in six builds.
    - The spec states neither the separation nor the order within one update.
20. **G20 — The release-cancel rule's outcome cannot tell `cancelAnimationFrame` from a guard, and a disconnect release cannot fail.** Locator: `:1025-1028`.
    - A frame callback that checks whether the host still holds the control writes nothing after the release either: `c5-no-cancel-raf-guarded` passed every outcome check in six builds.
    - After a disconnect, the textarea is detached, so a stale frame's content fit is not a valid length and its write is dropped. The disconnect run's outcome checks therefore passed even with no cancel at all, so only a slot-change release (or a move that keeps the textarea rendered) can fail on outcome.
    - The spec names the mechanism (`cancelAnimationFrame`) but words the gate only as the outcome.
21. **G21 — The scope of the frame deferral is unstated.** Locator: `:1385-1388`.
    - "C5 makes the height write outside the `ResizeObserver` callback, in the next animation frame" can mean only the writes an observer callback causes, or every recompute (`input`, a component `value` write, `formResetCallback`, the `reset` listener).
    - The prototype deferred only observer-caused writes, so the release cancel covers only those frames.
    - If every recompute is deferred, the cancel at `:1027` also covers frames scheduled by `input` and reset. No gate exercises a release between an `input` and its frame.

The nine pending marks, as executed:

- **`:558`, `:610`, SD43 (`:2784`):** the re-read in `updated()` after the render passed in six builds, and the log shows it after `updated()`. The attribute-observer alternative fails in six builds.
- **`:974`, `:1205-1206`, `:1461-1462`, SD6 (`:2747`):** with either definition order, the host's capture-phase task ran first and Field's `data-error` cleared, for `f.reset()`, the reset button and `g.reset()`, in six builds and the repeats. A non-capture host fails the `<line-field>`-first run.
- **`:1177-1178`, SD48 (`:2789`):** cases (i) and (ii) keep `A1` in six builds, and a compare-before-restore host fails both, subject to G19 for (ii).

### 7.5 Open questions (continuing §6)

13. **G19.** Does the order run's case (ii) await `host.updateComplete` between `setAttribute('custom-validity', 'H2')` and `removeAttribute('disabled')`? Or does the spec fix the order in which one update handles a `disabled` removal and a `custom-validity` change?
14. **G20.** Does the C5 gate release by slot change (or by a move that keeps the textarea rendered), so a stale frame's write is observable? Does it also assert the mechanism, for example with a `requestAnimationFrame`/`cancelAnimationFrame` spy, or accept any mechanism that leaves no write after the restore?
15. **G21.** Does C5 defer every height recompute to a frame, or only the one a `ResizeObserver` callback causes? Does the release-cancel gate then add a release between an `input` and its frame?

## Appendix: fixture excerpts and the facts JSON

### A.1 Marking own writes (C1 host)

```js
get marker() {
  return {
    run: (fn) => {
      if (this._mo) this._onRecords(this._mo.takeRecords()); // pending records are author changes
      fn();                                                   // the host's write
      if (this._mo && !M('no-mark')) this._mo.takeRecords();  // discard the records it caused
    },
  };
}
```

### A.2 Exact restore, and adoption once per assignment

```js
export function restoreAttr(el, name, cap) {
  if (!cap || !cap.present) { el.removeAttribute(name); return; }
  if (cap.value === '' && LIST_ATTRS.has(name)) {           // aria-labelledby, aria-describedby
    if (!M('bare-empty-restore')) el.removeAttribute(name);
    el.setAttribute(name, '');
    return;
  }
  el.setAttribute(name, cap.value);
}

_sync(reason) {                     // connect, reconnect and slotchange
  const c = this.findSlotted();     // the slot's assigned elements, or before the first render the unslotted children (G12)
  if (c && c === this.control) return;            // the first render's slotchange sees the adopted control
  if (this.control) this._release(reason);
  if (c) this._adopt(c, reason);
}
```

### A.3 Custom-validity author check (`:1007-1012`)

```js
_cvAuthorError() {
  const c = this.control;
  if (!c.validity.customError) return false;
  if (this.cv.last === '') return true;
  if (c.willValidate) return c.validationMessage !== this.cv.last;
  return false; // barred: customError matches "last write non-empty", so it reads as the host's own (G3)
}
```

### A.4 Field's `whenDefined` wait (`:1360-1368`)

```js
_attach(c, why) {
  if (isCustom(c) && !c.matches(':defined')) {
    customElements.whenDefined(c.localName).then(() => {
      if (!(this.slotted().includes(c) && this.isConnected)) return; // guard
      this._write(c, 'whenDefined');   // classifies by 'validity' in c; null-only-on-written kept in this.wrote
      this._reread('whenDefined');     // required, readOnly, :disabled, value, validity, user-invalid
      this._collect();                 // SD9 targets
    });
    return;
  }
  this._write(c, why);
}
```

### A.5 F1 re-apply after a render (`:541-546`)

```js
updated() {
  const r = this.roleEl;
  if (r !== this._lastRole) {   // a render created or replaced the role element (first render, fallback flip)
    this._lastRole = r;
    this._descWritten = false;
    this.writer.apply();        // name list
    this._applyDesc();          // stored described-by list
  }                             // no re-read on other renders: the literal trigger list (G1)
  this._validate();
}
```

### A.6 C5 `ResizeObserver` (G7)

```js
const authorInline = iw !== this._seenW || (ih !== this._seenH && ih !== this.h.last);
this._seenW = iw; this._seenH = ih;
const prev = this._lastWidth; this._lastWidth = w;
if (prev === null || authorInline) continue;   // part of the author change
if (w !== prev) this._source('width');          // layout width change: resume, re-capturing
```

### A.7 Facts JSON (compacted, both OSes)

```json
{"darwin/chromium":{"version":"159.0.8154.6","moRecordReflectionOnMarker":true,"moRecordNullWhenAbsent":0,"lblAfterBareEmpty":0,"lblAfterRemoveThenEmpty":0,"dbyAfterBareEmpty":0,"dbyAfterRemoveThenEmpty":0,"moveBefore":true,"customErrorDisabled":true,"msgDisabled":"","customErrorReadonly":true,"customErrorFieldsetDisabled":true,"msgWillValidate":"Custom msg","styleAttrAfterRemoveProperty":"","verticalDrag":"height: 90px;","diagonalDrag":"width: 216px; height: 90px;"},
 "darwin/firefox":{"version":"159.0","moRecordReflectionOnMarker":true,"moRecordNullWhenAbsent":0,"lblAfterBareEmpty":null,"lblAfterRemoveThenEmpty":null,"dbyAfterBareEmpty":null,"dbyAfterRemoveThenEmpty":null,"moveBefore":true,"customErrorDisabled":true,"msgDisabled":"","customErrorReadonly":true,"customErrorFieldsetDisabled":true,"msgWillValidate":"Custom msg","styleAttrAfterRemoveProperty":"","verticalDrag":"width: 157px; height: 94px;","diagonalDrag":"width: 197px; height: 94px;"},
 "darwin/webkit":{"version":"27.2","moRecordReflectionOnMarker":true,"moRecordNullWhenAbsent":0,"lblAfterBareEmpty":1,"lblAfterRemoveThenEmpty":0,"dbyAfterBareEmpty":1,"dbyAfterRemoveThenEmpty":0,"moveBefore":false,"customErrorDisabled":true,"msgDisabled":"","customErrorReadonly":true,"customErrorFieldsetDisabled":true,"msgWillValidate":"Custom msg","styleAttrAfterRemoveProperty":"","verticalDrag":"margin-top: 0px; margin-bottom: 0px; height: 86px;","diagonalDrag":"margin: 0px; width: 180px; height: 86px;"},
 "linux/chromium":{"version":"159.0.8154.6","moRecordReflectionOnMarker":true,"moRecordNullWhenAbsent":0,"lblAfterBareEmpty":0,"lblAfterRemoveThenEmpty":0,"dbyAfterBareEmpty":0,"dbyAfterRemoveThenEmpty":0,"moveBefore":true,"customErrorDisabled":true,"msgDisabled":"","customErrorReadonly":true,"customErrorFieldsetDisabled":true,"msgWillValidate":"Custom msg","styleAttrAfterRemoveProperty":"","verticalDrag":"height: 96px;","diagonalDrag":"width: 195px; height: 96px;"},
 "linux/firefox":{"version":"159.0","moRecordReflectionOnMarker":true,"moRecordNullWhenAbsent":0,"lblAfterBareEmpty":null,"lblAfterRemoveThenEmpty":null,"dbyAfterBareEmpty":null,"dbyAfterRemoveThenEmpty":null,"moveBefore":true,"customErrorDisabled":true,"msgDisabled":"","customErrorReadonly":true,"customErrorFieldsetDisabled":true,"msgWillValidate":"Custom msg","styleAttrAfterRemoveProperty":"","verticalDrag":"height: 92px;","diagonalDrag":"width: 168px; height: 92px;"},
 "linux/webkit":{"version":"27.2","moRecordReflectionOnMarker":true,"moRecordNullWhenAbsent":0,"lblAfterBareEmpty":1,"lblAfterRemoveThenEmpty":0,"dbyAfterBareEmpty":1,"dbyAfterRemoveThenEmpty":0,"moveBefore":false,"customErrorDisabled":true,"msgDisabled":"","customErrorReadonly":true,"customErrorFieldsetDisabled":true,"msgWillValidate":"Custom msg","styleAttrAfterRemoveProperty":"","verticalDrag":"","diagonalDrag":""}}
```

The drag values come from the facts page: a textarea with intrinsic width, dragged from its bottom-right corner by +60 px (vertical-only) or +40/+60 px (diagonal). `*AfterBareEmpty` is the getter length after `setAttribute(name, '')` that follows a reflection write; `null` means the getter returned `null`.
