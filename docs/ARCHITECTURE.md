# line://ui — Architecture

**Date:** 2026-12-02/16
**Status:** APPROVED
**Maintenance:** Living document — updated as architectural decisions evolve.
**Source:** Extracted from PRD v0.8.3 §3 (Component Architecture) and §9 (Design System — Layered Package Model). Aligned with Manifesto Laws 2, 6, 7, 10 (revised 2026-05-19).
**Manifesto:** [`docs/MANIFESTO.md`](./MANIFESTO.md)

This document captures the **cross-cutting architectural decisions** that apply to all components. Individual component specifications live in `docs/specs/`. Product requirements live in [`docs/PRD.md`](./PRD.md).

---

## Revision Notes
- **v0.8.32 (2026-12-02/16)** — Aligned with the Phase 2 spec draft, coherence reviews rounds 4 to 6, 8, 11, 15, 16, 18, 19, 20, 21, 22, 23, 24, 25, 31, 35, 36, 37, 38, 42, 43, 44, 47, 48, 50, 51, 52 and 53 (ledger row `01-Z34`, decisions by Miguel on 2026-12-02, 2026-12-03, 2026-12-04 and 2026-12-09, and main-session defaults on 2026-12-03 for the §14.8 `valid` change and the empty Number Input value, on 2026-12-04 for the round 21 to 23 consequences of SD45 and SD46, on 2026-12-09 for the round 25 and round 31 lines, on 2026-12-14 for the round 35 to 38 and 42 to 44 lines, on 2026-12-15 for the round 47, 48, 50, 51 and 52 lines, and on 2026-12-16 for the round 53 lines; record in `docs/context/01-z34.md`). The change is minimal: one §17.3 descriptor field, two §17.3 sentences, one §17.4 sentence, two §16.2 table cells, one §6 sentence, one §13.3 item, one §14.8 table row and note, the PasswordInput lines of rounds 20 to 25, one rule C5 sentence (round 35), the round 36 to 38 lines in §7, §9, §12, §14.4, §14.7, §14.10, §15.1, §16.2, §17.2 and §17.3, the round 42 lines in §2, §6, §8 and §14.5, the round 43 lines in §7, §14.6, §14.10, §15.2 and §17.3, the round 44 line in §15.3, the round 47 lines in §14.4 and §16.2, the round 48 lines in §6 and §17.4, the round 50 lines in §14.4, the round 51 line in §9, the round 52 line in §17.3, and the round 53 lines in §14.8, all extended in place. §17.3 (Descriptors and catalogs) adds the native-control map, through which the surface creates the native control in the slot of Input, Textarea and Fieldset and applies the surface form rule to it, so a `line` catalog node of those components renders with its control; a Fieldset node's children and accessible name go to the native `<fieldset>` (Phase 2 spec §10 SD28). The drift-test sentence adds the native-control map's exception, bounded by the Phase 2 spec §10 SD45 allowlist (Miguel, 2026-12-03), and the Field-wrapping sentence says CheckBox takes its name from its slotted text and a multiple-selection checkbox ChoicePicker from its `<legend>` (Phase 2 spec §6.G.3, §6.G.7, §10 SD29). §16.2's Textarea resize cell says the `auto-resize` prop is the component's own height-only resize, which writes only the `<textarea>`'s height, not a machine (Phase 2 spec §10 SD32), and its NumberInput strategy cell says an empty field submits `""`, because `valueAsNumber` is then `NaN` (Phase 2 spec §6.C.2 C14). §6 (DOM ownership) and §13.3 (DateInput) say DateInput overrides the machine's live-region effect, so the region is created in its own shadow root and never reaches `document.body`, and its segment announcement, so it carries consumer text; the move into the shadow root after start becomes the fallback if the override does not take effect (Phase 2 spec §10 SD39, which supersedes the move of the Z29 review round 1 DateInput ruling). §6 names the call with Zag's assertive level and document, `createLiveRegion({ level: "assertive", document, root })` (round 19). §14.8 (State Reflection) says the `valid` state is not reflected, because the `FormControl` layer and Button reflect only the invalid state, as rule C4 requires; `:valid` still matches natively (Phase 2 spec §6.F.1). Round 20 (Phase 2 spec §10 SD46, Miguel, 2026-12-04): PasswordInput takes the Input shape, so §7, §8, §13.3, §14.4, §14.7, §14.9, §15.1, §16.2, §16.3 and §17.3 name its control as the author's `<input type="password">`, slotted in light DOM, which no engine saves or restores, and the §17.3 native-control map creates it for a `line` catalog node; §8 also names SearchInput as the validating set's text control, by Miguel's revision of plan O1 (Phase 2 spec §10 SD47, 2026-12-04). Round 21 carries SD46 into the §7 participation and validation sentences, the §9 role element, §14.4's password-reveal rules (marked as serving no Phase 2 component), §14.7's mapping (PasswordInput joins the SplitButton row, `common` and `button`), §14.10, §15.3 and rules C4 and C5, and gives the §17.3 native-control map its fixed attributes, PasswordInput's `type="password"` and at most one `autocomplete` token, written once at creation and never bound (Phase 2 spec §10 SD45, SD46). Round 22 names PasswordInput in the §14.8 `:invalid` note, and §15.1, §16.2 and the §16.3 summary say the engine saves no form state for it while hidden, because the reveal returns to `password` on submit, `pagehide`, reset and release (Phase 2 spec §6.C.2 C2); round 23 adds fallback to those triggers; round 24 restates them under the host-write lifecycle rule (Phase 2 spec §10 SD48, Miguel, 2026-12-04): the reveal returns to `password` on submit, `pagehide` and reset, and release and fallback restore the captured `password`; round 25 adds the host's disconnect to release and fallback. Round 25 also rewords §17.4's surface sentence: no other code mutates the surface's DOM except the documented Law 5 writes of the components it renders (Phase 2 spec §7.7, §11.2 item 36). Round 31 adds to the §17.3 native-control map that the surface writes a Fieldset node's `accessibility.description`, with its `accessibility.label`, on the native `<fieldset>` (Phase 2 spec §6.G.3, §11.2 item 38). Round 35 names the Fieldset case in rule C5: the role element is the author's slotted `<fieldset>`, which the host never writes (D19), the name comes from its `<legend>` or an attribute on it, and the agent paths apply the node's name and description there through the `nativeControl` naming kind (Phase 2 spec §6.C.2 C7, §11.2 item 39). Round 36 lands the Phase 2 spec's settled lines: rule C5 adds, in a light-DOM family, the family part that carries the role (Phase 2 spec §6.C.1); §16.2 Select and the rule C3 example say the machine's composed `change` never reaches consumers, because the light-DOM `./select` family does not dispatch it, by not rendering the hidden `<select>` or by overriding the machine's `dispatchChangeEvent`, as the C11 gate decides (Phase 2 spec §6.C.2 C11, §11.2 item 40); §7, §9, §12 and rule C4 name what they left to the Phase 2 spec: the Input, Textarea and PasswordInput hosts are form-associated for their callbacks only (Phase 2 spec §10 SD6, SD46), the validity-change event is `line-validity-change` (SD7), the item tags are `line-radio-group-item` and `line-toggle-group-item` (SD13), the family host applies each part's machine props (SD12), and the host forwards `custom-validity` to its slotted control and reflects the invalid state from it (Phase 2 spec §6.C.2 C1, §11.2 item 10); and §17.3 names `catalog.v1_0.json` beside `catalog.json` (Phase 2 spec §10 SD24, §11.2 item 27). Round 37 states in place the other answers the Phase 2 spec gives: §7 names the controls that emulate implicit submission and the fields that block it (SD5); §9 says Field never writes `for` on an author's `<label>`, which activates natively, and that a script write to the slotted control of Input, Textarea or PasswordInput signals nothing, as for a native control (Phase 2 spec §6.C.2 C1, C6); §14.4 and §14.7 say `<line-fieldset>` restates the `fieldset` rule as `::slotted(fieldset)`, and the Select and Slider fallback sheets point at the component specs (Phase 2 spec §6.C.1, C7); §14.10 says the Category 3 reset gains no rule for the slotted control (C1); §16.2 Select names the implicit-anchor placement (SD14); and §17.3 names DateTimeInput's value strings (SD25) (Phase 2 spec §11.2 item 41). Round 38 says in §15.1 that whether Slider, Select or DateInput renders Zag's hidden input is the component spec's choice, after a three-engine probe that the machine works without it (Phase 2 spec §6.C.1, §11.2 item 41). Round 42 aligns the prose examples with D1 and the Phase 2 spec: the §2 composition example slots an `<input type="email" name="email" required>` in `<line-input>`; the §6 class tree names the `FormControl` mixin (SD1); §8 says no machine stores a form value or validity, which Input, Textarea and PasswordInput keep on the author's slotted control (SD6, SD46) and a `FormControl` control keeps on the host (SD1–SD3), and its custom-machine example becomes a neutral one with no form value, error or validation; and the §14.5 sharing example names `<line-search-input>`, which takes `reset.input.css`, in place of Input, which does not (§14.7) (Phase 2 spec §11.2 item 41). Round 43 says in §7 that the Input, Textarea and PasswordInput hosts set `formAssociated` too, for its callbacks only; the §14.6 and §15.2 class examples extend `FormControl(FormAssociated(LineElement))` (SD1); the §14.10 Category 3 row notes that Input and Textarea carry no label, hint, error or description slots; and the §17.3 native-control map fixes at most one `autocomplete` token (SD45) (Phase 2 spec §11.2 item 41). Round 44 says in §15.3 that neither Firefox nor WebKit has an automation hook, so a component claims autofill detection only where a gate passes and none claims it there (Phase 2 spec §6.C.1, §11.2 item 8). Round 47 names PasswordInput in the §14.4 `reset.button.css` heading, as §14.7 gives it `button` (SD46), and the §16.2 autofill strategy cell says detection holds where a Phase 2 gate passes and none in Firefox or WebKit (§15.3) (Phase 2 spec §11.2 items 8 and 34). Round 48 scopes the §6 graceful-failure sentence: Input, Textarea and PasswordInput are the exception to the fallback template's `setFormValue` wiring, because their author control keeps its own value (SD6, SD46); and §17.4 says the common types come through the `v0_9` and `v1_0` barrels, both of which load Lit unbundled, with the v1_0 bundler drop marked unprobed until the Phase 2 spec's G2 probe (Phase 2 spec §6.G.2, §11.2 items 3 and 6). Round 50 completes the §14.4 `reset.input.css` and `reset.button.css` headings from the §14.7 mapping: Editable, FileUpload and TagInput take `input`, and NumberInput, Chip and AvatarGroup take `button` (Phase 2 spec §11.2 item 34). Round 51 says in the §9 intro that Field also watches `disabled` on the control and its ancestor fieldsets (SD9), re-reads the control's state in a task after its form owner fires `reset`, and reads the slotted native control of `line-input`, `line-password-input` and `line-textarea` by a tag-name match with no import (Phase 2 spec §6.C.2 C6, §11.2 item 41). Round 52 scopes the §17.3 live event to a value-bearing component that emits `line-input`, absent for Button, IconButton and Chip, whose press is the commit (Phase 2 spec §6.G.3, §11.2 item 41). Round 53 says in §14.8 that the reflected states are those a machine or the component owns, not machine state alone, because the `FormControl` layer, or for Input, Textarea and PasswordInput the slotted control, sources `invalid`, `user-invalid`, `disabled`, `required` and `readonly` (Phase 2 spec §10 SD1–SD3, §6.F.1, §11.2 item 41).
- **v0.8.31 (2026-12-02)** — Aligned with the Phase 2 spec draft, coherence review round 1 (ledger row `01-Z34`, decisions by Miguel on 2026-11-30 and 2026-12-02; record in `docs/context/01-z34.md`). The change is minimal: one §14.8 table row and two sentences rewritten in place. §14.8 (State Reflection) adds the `user-invalid` state, the layer's error-after-interaction state, because `:user-invalid` on a form-associated host never matches in Chromium and WebKit and matches from load in Firefox (Phase 2 spec §10 SD4; Phase 2 research R2 §2.2). §15.3 (Autofill Detection) names the Phase 2 spec C1 row and its per-engine gate as the place that states Input's detection. §16.2 (Number Input) says the `FormControl` layer computes the validity and the machine drives stepping (Phase 2 spec §10 SD3); what the machine does to an out-of-range typed value is a Phase 2 spec C14 gate.
- **v0.8.30 (2026-11-27)** — Aligned with PRD v0.8.39 (ledger row `01-Z30`, decision by Miguel on 2026-11-27; record in `docs/context/01-z30.md`; Phase 00 spec AM-092). The change is minimal: four §4 table cells.
  - §4 (CSS Customisation — Dual Layer): the palette-token and role-token rows and the `--line-{hue}-contrast` and `--line-{role}-contrast` naming rows say the contrast token is black or white per hue on step 9, one value for the saturated hues and `light-dark(#000, #fff)` for the six gray hues, where they said a static single value that is never `light-dark()`.
- **v0.8.29 (2026-11-27)** — Aligned with PRD v0.8.38 (ledger row `01-Z29`, decisions D1–D33 by Miguel on 2026-11-27 after the Phase 2 research; record in `docs/context/01-z29.md`). The Phase 2 research notes (`docs/research/02-research-*.md`) contradicted this document in the sections below.
  - §6 (Base Class Architecture): the controller starts a machine in `hostConnected` by default, or after the first render for a component that opts in, as every Phase 2 machine does, with a template that renders every part with its final `id` and `role` first (D8). It catches run-time machine errors as well as start failures, a catch not yet probed, and a fallback template wires its controls to `setFormValue` (D5). A DOM-ownership bullet states the MANIFESTO Law 5 reading, scoped by Miguel at review round 1: property and method writes on an adopted slotted native control, an orchestrator's reflection writes, documented hooks that a host managing `line-*` children (a group or family host, such as ButtonGroup) writes on them, Button's transient submitter, no restructuring of author DOM, nothing on `document.body` (D4). DateInput moves Zag's `body` live region into its own shadow root until upstream offers a `root` or an opt-out.
  - §7 (Form Association Strategy): a control participates through `ElementInternals` or through an author's slotted native control, and Input and Textarea leave the form-associated list (D1, D3). Reset runs each element's `formResetCallback`, and constraint attributes on a host do nothing until the component sets validity (factual, R2 §5 C3 and C4). Emulating implicit submission by the HTML algorithm counts as native semantics (D3).
  - §8 (State Management): PasswordInput is Custom and DateInput is pre-built, which settles both tiers the Phase 2 spec held (D15; Miguel's 2026-11-27 choice of PasswordInput for the O1 validating set, which replaced D16), and the Zag version reads 1.49.0 (factual, R1 X7).
  - §9 (Field Architecture): Field reads native events and `validity` from any control, and a line control emits `line-change`, `line-input` and one validity-change event, with no `line-focus` or `line-blur` (D11). Labelling is element reflection through the control's `ariaLabelledByElements` and `ariaDescribedByElements` (D12), and the label facts are corrected (factual, R3 §6 item 1). For Input and Textarea the role element that receives the forwarded references is the author's slotted control, a write Law 5 allows (D1, D4). `data-error` is the shown error, apart from the control's `data-invalid` (D13).
  - §12 (Bundle Splitting Rule): the slot sentence follows MANIFESTO Law 6, so inseparable slotted sub-components share a family subpath. The tables become examples of the rule and name Radio Group, Toggle Group, Checkbox, Switch, Slider and Number Input (D6; factual, R8 gap 4).
  - §13.1, §13.3, §13.4: Chip's Zag version reads 1.49.0 (factual). Input and Textarea wrap a slotted native control (D1). DateInput is pre-built with editable segments, and it moves Zag's live region off `document.body` (D15, D4). The Phase 4 DatePicker keeps a trigger slot whose default content is its own popup button, and takes DateInput in a field slot (D17).
  - §14.3, §14.4, §14.6, §14.7: `reset.select.css` and `reset.range.css` serve fallback templates, `reset.fieldset.css` serves the native fieldset that `<line-fieldset>` wraps, `reset.textarea.css` leaves the mapping and stays published, the `reset.input.css` heading drops Input and DateInput, and the §14.6 examples and the mapping follow (D19, D20). §14.8 says the slotted control of Input and Textarea carries `:invalid` (D1), states the per-component meanings of `error` (D13), and says `:disabled` also matches a form-associated host inside a disabled light-DOM fieldset (factual, R9). §14.9 names the components that use `delegatesFocus` (D1), and its theme example draws the ring with `--line-focus-ring` instead of step 7 (D30). §14.10 reads `line-number-input` (factual, R8 gap 5) and notes the slotted controls of Input and Textarea (D1).
  - §15 (Native Element Requirements Matrix): Input, Textarea and Fieldset take their native element from the author in light DOM, styled by consumer CSS under the MANIFESTO Law 1 reading and written under the Law 5 reading, and the §15.2 and §15.3 examples move to SearchInput (D1, D19, D4). Checkbox, Radio and Switch keep Zag's hidden native input as the focus and accessible node, with `ElementInternals` for the form (D9). DateInput's segments are spinbutton spans (D15). The autofill trick is observed in Chromium only (factual, R2 C5).
  - §16.2, §16.3 (Unsolvable Browser Limitations): DateInput's segments (D15). Number Input drops `pattern="[0-9]*"`, submits a machine-readable value and renders its steppers as parts (factual, R1 §2.8, R8 gap 6). The `<option>` styling and listbox layer facts are corrected (factual, R4 X3, X4). A native `<select>` in `<line-field>` is Select's no-JavaScript and OS-picker path (D2), and Select's search field carries combobox semantics (D14). The slotted `<textarea>` keeps native resize on by default, and consumer CSS controls it (D1).
  - §17.2 (Agent contract): C3 covers the events a component's code and machine dispatch and lets trusted `input` and `beforeinput` pass (D10). C4 covers Input and Textarea, whose external validity may reach the slotted control through `setCustomValidity()` (D1, D4). C5 names the reflection hand-off and adds the slotted control of Input and Textarea as an element that carries the role and receives the reflected references (D12, D1).
  - §17.3 (Descriptors and catalogs): the binding map gains a live event (D24). Each descriptor derives a schema per protocol version from one declaration, the v1.0 `line` catalog has its own id, the v1.0 basic implementation registers under the v1_0 id, and one session serves both versions (D25). Every Phase 2 form type sits in `<line-field>` (D26). The agent Button is disabled while its checks fail (D27). v1.0 Text heading markers map to headings (D28). A `filterable` single-selection ChoicePicker maps to Select's search (D14). A time-only DateTimeInput uses DateInput's time-only mode (D18), and the A2UI guide's native-picker advice is a documented departure (factual, R5 §5 item 6). ChoicePicker's checkbox fieldset wraps a native `<fieldset>` that the surface creates (D19).
  - §17.4 (Renderer): the Text row names the v1.0 heading markers (D28).
  - Outside this document, `apps/storybook/stories/theming.mdx:144` drops "focus ring" from the step-7 alias (D30).
- **v0.8.28 (2026-11-25)** — Aligned with PRD v0.8.36 (ledger row `01-Z11`, decisions by Miguel at the Phase 2 plan gate on 2026-11-25, forks O3 (b) and O7 (a) of `docs/plans/02-plan-essential-forms.md`). The change is minimal: one §17.3 sentence, one §17.3 table cell and one §17.7 sentence.
  - §17.3 (Descriptors and catalogs) says Phase 2 adds the A2UI v1.0 `line` and `basic` catalogs beside v0.9.1, where it said a v1.0 emitter follows when v1.0 is final; v1.0 went final on 2026-11-11.
  - The §17.3 ChoicePicker row names a `<line-fieldset>` of `<line-checkbox>` elements, where it said "a checkbox group", which no PRD component is.
  - §17.7 (Stability) ties the `line-icons/a2ui` preview to `line-genui/a2ui` targeting the final A2UI v1.0, as the renderer's own preview already was.
- **v0.8.27 (2026-11-11)** — Aligned with Phase 1 spec AM-094 (ledger row `01-C10`, decision by Miguel on 2026-11-11). The change is minimal: two §17.3 sentences. §17.3 (Descriptors and catalogs) adds a URL binding, which runs a prop's URL through the surface's URL policy before it sets an attribute, such as Avatar `src`, and says the drift test checks the attribute it sets (Phase 1 spec AM-094; spec `0009-avatar.md` F10).
- **v0.8.26 (2026-11-10)** — Aligned with Phase 1 spec AM-092 and AM-093 (ledger row `01-C8`, decisions by Miguel on 2026-11-10). The change is minimal: one §14.9 sentence and two §17.3 sentences.
  - §14.9 (Focus Management) says the machine or the component determines when focus is visible, and the §14.4 `reset.common.css` comment says the machine or the component drives `data-focus-visible`. A pre-built machine such as `@zag-js/toggle` tracks no focus, so `<line-chip>` reflects `focus-visible` from its inner button itself (Phase 1 spec AM-093; spec `0008-chip.md` F9).
  - §17.3 (Descriptors and catalogs) adds a text binding, which writes a prop's string as the host's text content so it lands in the default slot, and says the drift test skips it, because it names no manifest member (Phase 1 spec AM-092; spec `0008-chip.md` F6).
- **v0.8.25 (2026-11-09)** — Aligned with component spec `0006-alert.md` AM-006 (ledger row `01-C7`, decision by Miguel on 2026-11-09). The change is minimal: one §5 entry.
  - §5 (CSS Parts Naming Convention) adds `::part(dismiss)`, the wrapper of a consumer-supplied dismiss control, which `<line-alert>` exposes around its `dismiss` slot. It sits beside `::part(close)`, the close button a component renders itself (spec `0006-alert.md` AM-006, sub-decision S9).
- **v0.8.24 (2026-11-09)** — Aligned with component spec `0006-alert.md` (ledger row `01-C7`, decision by Miguel on 2026-11-09). The change is minimal: one §5 entry.
  - §5 (CSS Parts Naming Convention) adds `::part(actions)`, the wrapper of a component's action controls, which `<line-alert>` exposes around its `actions` slot (spec `0006-alert.md` Parts, decision D4).
- **v0.8.23 (2026-11-05)** — Factual correction from component specs `0002-button.md` AM-008 and `0003-icon-button.md` AM-002 (ledger row `01-C5`; the probe ran in chromium, firefox and webkit). The change is minimal: one §14.2 table row, and one §14.8 paragraph, table row and note.
  - §14.2 (Three Layers of Neutralisation) no longer says native pseudo-classes don't work on custom elements: the State reflection row says which ones fall short on the host (§14.8).
  - §14.8 (State Reflection) no longer says native pseudo-classes don't work on custom elements. On the Button and IconButton hosts, `:hover`, `:active` and `:focus` match as on any element, and `:disabled` matches the disabled form-associated `line-button`; `:focus-visible` does not match the host when focus sits on an element in its shadow root, so `data-focus-visible` carries it. The `hovered` row says Button and IconButton reflect no `hovered` state, because `:hover` on the host already works, and a note lists what matches (`packages/line-components/__tests__/integration/state-styling/state-styling.e2e.ts`).
- **v0.8.22 (2026-11-04)** — Aligned with PRD v0.8.30 and Phase 1 spec AM-086 (ledger row `01-G3`, decision by Miguel on 2026-11-04). The change is minimal: one §17.3 list item and one §17.3 sentence.
  - §17.3 (Descriptors and catalogs) adds an optional tool description to the descriptor fields, and says the frontend-tool emitter uses it over the agent-facing description when a descriptor sets it. A descriptor sets it when its agent-facing description names props the tool lacks, because the walker leaves out `ComponentId`, `ChildList` and `Action` props and flattens `accessibility` (Phase 1 spec §6.G.1, §6.G.3, AM-086).
- **v0.8.21 (2026-11-03)** — Aligned with Phase 1 spec AM-072 (ledger row `01-G1`, orchestrator default for Miguel's review at the 01-G1 PR). The change is minimal: one §17.3 sentence.
  - §17.3 (Descriptors and catalogs) says that for a surface-lookup binding the drift test checks the members the lookup entry sets, such as `library`, `name`, `weight` and `mirror`, against the manifest, and not the surface key `iconMap` (Phase 1 spec §6.G.5, AM-072).
- **v0.8.20 (2026-11-03)** — Aligned with Phase 1 spec AM-071 (ledger row `01-G1`, decision by Miguel on 2026-11-03 with an orchestrator default for Miguel's review at the 01-G1 PR). The change is minimal: one §17.3 list item.
  - §17.3 (Descriptors and catalogs) says a binding-map entry may be a surface lookup, such as Icon `name` → `iconMap`, besides prop → property or attribute (Phase 1 spec §6.G.1, §6.G.4, AM-071).
- **v0.8.19 (2026-11-03)** — Aligned with Phase 1 spec AM-070 (ledger row `01-G1`, orchestrator default for Miguel's review at the 01-G1 PR). The change is minimal: one §17.3 sentence.
  - §17.3 (Descriptors and catalogs) says the drift test checks an action-map event the descriptor marks native against a fixed list of DOM event names instead of the manifest, so a misspelt native event still fails (Phase 1 spec §6.G.5, AM-070).
- **v0.8.18 (2026-11-03)** — Aligned with Phase 1 spec AM-067 (ledger row `01-G1`, orchestrator default for Miguel's review at the 01-G1 PR). The change is minimal: one §17.3 bullet.
  - §17.3 (Descriptors and catalogs) says the drift test skips an action-map event the descriptor marks native, such as `click`, because the browser dispatches it and the manifest lists only the component's own events (Phase 1 spec §6.G.1, §6.G.5, AM-067).
- **v0.8.17 (2026-11-03)** — Aligned with PRD v0.8.29 and Phase 1 spec AM-065 (ledger row `01-G1`, decision by Miguel on 2026-11-03).
  - §17.4 (Renderer) says the surface is not built on Lit: no `line-genui` module imports `lit` or the `@experimental` `A2uiLitElement`. The `@a2ui/web_core/v0_9` barrel, the only public path to the common types the descriptors reuse, loads `lit-html` and `lit-element` when it runs unbundled, and a bundler drops both (Phase 1 spec §4.1, §6.G.4, AM-065).
- **v0.8.16 (2026-11-02)** — Aligned with component spec `0014-icon.md` (ledger row `01-C2`, decisions by Miguel on 2026-11-02).
  - §2 (Composition Model) and §11 (Icon System) give every `<line-icon name>` example a `library` and drop `size="xs"`. A `name` without `library` renders the neutral C8 state, because `line-icons` picks no default set, and `<line-icon>` has no `size` attribute (spec `0014-icon.md` decisions D2, D3; Phase 1 spec §6.C.3, §10 SD15). The §2 Field example names the Lucide glyph `circle-alert`, the current name of `alert-circle`.
  - §5 (CSS Parts Naming Convention) adds `::part(svg)`, the root `<svg>` of a graphic a component injects, which `<line-icon>` exposes (spec `0014-icon.md` Parts).
  - §11 (Icon System) says that `<line-icon>` is decorative by default and becomes an `img` when the author names it with `aria-label` or `aria-labelledby`, and that its size comes from `--line-icon-size`, default `1em` (spec `0014-icon.md` decisions D1, D2).
- **v0.8.15 (2026-10-27)** — Aligned with component spec `0002-button.md` (ledger row `01-C1`, decisions by Miguel on 2026-10-27).
  - §13.1 (Button Ecosystem) gives Button a `loading` slot inside `::part(loading)`, rendered only while loading, the reflected `variant` enum `default | primary | borderless`, and form submission through a temporary native submit button, so `name`, `value` and the `form*` overrides behave natively (spec `0002-button.md` Open Questions 2, 4, 5).
  - §4 (CSS Customisation) names the height token `--line-button-height`, because Button has no size variant (spec `0002-button.md` CSS custom properties).
  - §5 (CSS Parts Naming Convention) adds `::part(loading)`, the wrapper of a component's loading content, which §13.1 and §13.5 already name.
  - §7 (Form Association Strategy) says that Enter on a focused `<line-button type="submit">` submits, and that implicit submission from a text field never picks a custom element as the form's default button (WICG/webcomponents#814).
  - §14.9 (Focus Management) says an interactive component draws a default ring on `::part(root)` under `[data-focus-visible]` through its `--line-{component}-focus-ring` token, which defaults to `var(--line-focus-ring, 2px solid currentColor)`, because `line-themes` ships no focus-ring rule and WCAG 2.4.7 needs a visible indicator. Themes and consumers override the token or the part.
  - §17.2 rule C6 lets a semantic variant change the defaults of the component's own `--line-{component}-*` tokens on `:host`, and nothing else; the variant adds no other CSS rule, and consumers override the tokens or `::part()` (PRD v0.8.28; Phase 1 spec AM-056; decision by Miguel on 2026-10-27). §4 says that `<line-button variant="primary">` resolves its surface through the accent role, and its override example re-binds only the primary surface.
- **v0.8.14 (2026-10-27)** — Aligned with Phase 1 spec AM-052 (ledger row `01-C24`, decision by Miguel on 2026-10-27).
  - §6 (Base Class — LineElement) says the controller hands the component's props function to the machine at start and signals each host update with `updateProps({})`, so the machine reads the live function and the update cost stays flat on Zag 1.47.0 (Phase 1 spec §6.C.7, §10 SD18, AM-052).
  - §8 (State Management) and §13.1 (Button Ecosystem) name Zag 1.47.0, the Phase 1 floor (Phase 1 spec §10 SD11, SD30, AM-052).
- **v0.8.13 (2026-10-26)** — Aligned with PRD v0.8.27 and Phase 1 spec AM-050 (ledger row `01-C23`, decision by Miguel on 2026-10-26).
  - §12 (Bundle Splitting Rule, shared runtime) says each library build also keeps the package's own name external, so every bare specifier in `dist/` is declared or is a self-reference through the package's `exports`. `@websublime/line-core/mixins/form-associated` re-exports `FormAssociated` from the `line-core` root that way, so the jsDelivr `+esm` path, which inlines relative imports into each URL, keeps one `INTERNALS` Symbol (Phase 1 spec §6.C.2, §7.7, §10 SD2, AM-050).
- **v0.8.12 (2026-10-21)** — Aligned with PRD v0.8.26, with coherence review rounds 30 and 31 (ledger row `00-Z48`).
  - §17.3 (Descriptors and catalogs) gives Text inside a Button a `<span>`, as Phase 1 spec §10 SD59 sets (Phase 1 spec AM-040; finding L3R30-03).
  - §12 (Bundle Splitting Rule, the side-effect contract) cites Phase 1 spec §4, §4.3–§4.5, §10 SD4, SD5 on the sentence about the manifests that keep `"sideEffects"`, and Phase 1 spec §7.5, §10 SD4 on the harness sentence (Phase 1 spec AM-040, AM-041; findings L3R30-07, L3R31-08).
  - §17.5 (Transports), A2A Outbound: the recipe sends a DataPart with `[action]` or `[error]`, so a surface error leaves A2A as an array, as an action does (Phase 1 spec §6.G.7, §10 SD66, AM-041; finding L3R31-03).
- **v0.8.11 (2026-10-21)** — Aligned with PRD v0.8.25, with coherence review rounds 23 and 24 (ledger row `00-Z48`).
  - §14.8 (State Reflection) writes the host attribute in the `reflectState` snippet with ``toggleAttribute(`data-${name}`, active)``, so a kebab-case state such as `focus-visible` from the state table maps verbatim. `this.dataset['focus-visible'] = ''` throws `SyntaxError` in Chromium (Phase 1 spec §6.C.2, AM-032; finding L3R23-09). The snippet keeps the guard on `states` (`states?.add`, `states?.delete`) that the `FormAssociated` override had (`packages/line-core/src/mixins/form-associated.ts:135`), so the data attribute is still set where internals have no custom states (`packages/line-core/__tests__/form-associated.test.ts:134-141`; Phase 1 spec AM-034; findings L2R24-04, L3R24-03).
  - §10 (Component File Structure) gives the path `packages/line-components/src/dialog/`, the package that Phase 1 spec §5 names (Phase 1 spec AM-032; finding L3R23-15).
  - §14.4 (Reset Module Contents) says that every component declares `reset.common.css` and that `LineElement` does not inject it, as §14.6 and `packages/line-core/src/line-element.ts:12-13` state (Phase 1 spec AM-032; finding L3R23-15).
  - §5 (CSS Parts Naming Convention) no longer gives "chip dismiss" as the `::part(remove)` example, because Chip carries no remove button (PRD v0.8.19; Phase 1 spec AM-032; finding L3R23-15).
  - §14.3 (Modular CSS Reset) and §14.5 (Build Pipeline, the code comment and the Source row) give the path `packages/line-core/src/styles/`, the package that Phase 1 spec §5 names (Phase 1 spec AM-034; finding L3R24-04).
- **v0.8.10 (2026-10-20)** — Aligned with PRD v0.8.24, with coherence review rounds 5–12 (ledger row `00-Z48`, round-7 decision by Miguel on 2026-10-20).
  - §17.1 (Layers) says `line-components` is a peer loaded lazily through descriptor `load()`, and `line-icons` is a peer for the `A2uiIconMap` and `A2uiIconName` types only (`import type`; the shipped `.d.ts` references `@websublime/line-icons/a2ui`), never loaded at run time. The peer stays (Phase 1 spec §10 SD9, AM-008, AM-009; finding L3R5-01).
  - §11 (Icon System) says the global slot is created on first access (`setIconRegistry`, the `LineIcon.registry` getter or setter, or a `<line-icon>` connect), never at module load, so `define()` stays the only module-top side effect of `./icon` and the root defines and creates nothing (§12). The event on the slot's `events` target is `line-icon-registry-change` (Law 2 prefix), because it is a cross-copy, cross-version contract (Phase 1 spec AM-010; findings L3R5-02, L3R5-03).
  - §17.4 (Renderer) defines `A2uiIconName` as the union of the 59 A2UI v0.9.1 `Icon.name` enum values, kept in `packages/line-icons/src/a2ui/` and exported from `./a2ui` beside `A2uiIconEntry`, `A2uiIconMap` and `a2uiIconMap` (R10 §2.1, P2; R1 §2.6; Phase 1 spec AM-010; finding L3R5-04).
  - §17.7 (Stability) names the `A2uiIconName`, `A2uiIconEntry` and `A2uiIconMap` types and the `a2uiIconMap` helper as what feeds the preview property `iconMap` (Phase 1 spec AM-011; finding L3R6-03).
  - §17.4 (Renderer), Accessibility row: the surface's live region announces the values of the attributes `live-update-text` and `live-error-text` (properties `liveUpdateText`, `liveErrorText`), whose defaults are "Content updated." and "Some content could not be shown."; the consumer localises through them (MANIFESTO Out of Scope; R2 §2.8 for the live region; R2 §6 Q3, `docs/research/assets/01-r2/spike/README.md:110, :116-117` and `docs/research/assets/01-r2/spike/src/surface-base.ts:7-8` for the two strings; Phase 1 spec AM-013, AM-015, AM-016; findings L3R7-01, L2R9-01, L2R10-01).
  - §17.5 (Transports) says Phase 1 ships recipes for AG-UI, A2A, MCP and SSE and none for WebSocket or `fetch`-stream JSONL (PRD §7.3 item 8; Phase 1 spec AM-012; finding L3R7-03).
  - §17.4 (Renderer) says the surface extends `HTMLElement`, not `LineElement`, and imports no `line-core` module that loads `lit` at run time (Phase 1 spec AM-012, AM-014; findings L3R7-04, L3R8-02).
  - §17.4 (Renderer) cites Phase 1 spec AM-012 and AM-014 for the surface base-class sentence (Phase 1 spec AM-015; findings L3R9-03, L2R9-03).
  - §17.3 (Descriptors and catalogs) says the drift test reads the `line-components` `custom-elements.json`, the manifest that the package build emits (Phase 1 spec §10 SD26, AM-018; finding L3R12-05).
- **v0.8.9 (2026-10-20)** — Aligned with PRD v0.8.23, with coherence review round 4 (ledger row `00-Z48`).
  - §11 (Icon System) says the global slot `globalThis[Symbol.for('line.icon-registry')]` holds `{ registry, events }`, where `events` is an `EventTarget`. `setIconRegistry` and the `LineIcon.registry` setter write `registry` and dispatch `change` on `events`; every `<line-icon>` copy subscribes through the slot while connected and resolves again on `change`, so an element that connects before the registry is set still renders (Phase 1 spec AM-008).
  - §17.3 (Descriptors and catalogs) and §17.4 (Renderer) give the `iconMap` shape: `A2uiIconMap`, a null-prototype frozen object keyed by A2UI name, which the surface reads with `Object.hasOwn`. Setting or replacing `iconMap` projects every Icon node of the surface again (Phase 1 spec AM-008).
  - §17.7 (Stability) says `@websublime/line-icons/a2ui` follows the preview status of `line-genui/a2ui` until A2UI v1.0, because its type and helper feed the preview property `iconMap` (Phase 1 spec AM-008).
- **v0.8.8 (2026-10-20)** — Aligned with PRD v0.8.22, with coherence review round 3 (ledger row `00-Z48`, decisions by Miguel on 2026-10-20).
  - §11 (Icon System) stores the registry at `globalThis[Symbol.for('line.icon-registry')]`, so every copy of `src/shared/icon-registry.ts`, such as separate jsDelivr `+esm` bundles, reads and writes one place. It gives `<line-icon>` a boolean `mirror` attribute that flips the glyph under `:dir(rtl)`, types `options` as `{ weight?: string }`, and says that setting the registry makes connected `<line-icon>` instances resolve again (Phase 1 spec AM-006, decision D-G).
  - §17.3 (Descriptors and catalogs) and §17.4 (Renderer) say the surface maps A2UI icon names through its `iconMap` property, which the consumer fills with `a2uiIconMap(set, { library })` from `line-icons/a2ui`. Only a name absent from `iconMap`, or `iconMap` unset, raises `line-a2ui-error`; a resolver rejection leaves `<line-icon>` neutral with no surface error (Phase 1 spec AM-006, decision D-M).
  - §17.6 (MCP Apps) says one shipped rule reads, on `html`, a primitive the bridge sets, not that it is the only `html` rule that reads primitives (`packages/line-tokens/src/focus-ring.css:16`, `:19`; Phase 1 spec AM-005).
  - §17.8 (Deferred and rejected) says a later phase spec takes up server-side A2UI, because the Phase 1 spec lists it as a non-goal (Phase 1 spec §2, AM-005).
- **v0.8.7 (2026-10-20)** — Aligned with PRD v0.8.21, with coherence review round 2 (ledger row `00-Z48`, decisions by Miguel on 2026-10-20).
  - §11 (Icon System) gives `<line-icon>` a `weight` attribute, which it passes as `options.weight` to `resolve(library, name, options?)`. The registry lives in the shared module `src/shared/icon-registry.ts`; the consumer sets it once with `setIconRegistry(registry)` or `LineIcon.registry`, and `line-genui` never writes it. The `LineIconRegistry` type is exported from the `line-components` root `"."` (Phase 1 spec AM-004, decisions D-W and D-R).
  - §12 (Bundle Splitting Rule) says only `line-components` and `line-genui` omit the `sideEffects` field; the other packages keep theirs (Phase 1 spec §4.3–§4.5, §10 SD4, SD5).
  - §14.8 (State Reflection) says axe's WCCG lookup misses the internals because of the Symbol description and the prototype accessor, not because the Symbol is plain (R8 §2.4; Phase 1 spec AM-004).
  - §17.4 (Renderer) limits the Law 5 reading to the "Lit owns DOM" clause (Phase 1 spec §6.G.4, AM-004).
  - §17.6 (MCP Apps) says the bridge redeclares `--line-focus-ring` on `body` (`packages/line-tokens/src/focus-ring.css:19`; Phase 1 spec AM-004).
- **v0.8.6 (2026-10-20)** — Aligned with PRD v0.8.20, with the Phase 1 coherence review (ledger row `00-Z48`, decisions by Miguel on 2026-10-20).
  - §6 (Base Class — LineElement) shows that `FormAssociated` reuses the `LineElement` internals and only sets `formAssociated` (Phase 1 spec §10 SD19, task C23).
  - §11 (Icon System) says `<line-icon>` takes its registry through the static hook `LineIcon.registry`, which the consumer sets. Any object with `resolve(library, name)` fits, such as the `line-icons` `IconRegistry`, so `line-components` gains no edge to `line-icons` (Phase 1 spec AM-002).
  - §12 (Bundle Splitting Rule) and §13.1 (Button Ecosystem) state the rules the Phase 1 spec decided for `sideEffects`, the build externals and the IconButton name check (Phase 1 spec §10 SD2, SD4, SD36). §13.1 places the shared Button machine in `src/shared/button-machine.ts` (Phase 1 spec AM-002).
  - §14.7 (Reset Module to Component Mapping) gives Presence the `common` module only.
  - §14.8 (State Reflection) says subclasses reach the internals through a Symbol key exported by `line-core`, over an ES `#private` field (Phase 1 spec §10 SD19 as amended by AM-002).
  - §17.3 to §17.6 state the decided rules for the basic catalog id, the provider serialisation, `svgPath`, the AG-UI error, `validationConfig`, the A2A shapes, the View delivery and the bridge primitives (Phase 1 spec §10 SD17, SD33, SD43, SD48, SD52, SD54, SD65, SD66, SD68). §17.4 says a missing child stays hidden until it arrives, and records that Law 5 governs `line-components` components, not the `line-genui` surface (Phase 1 spec AM-002).
  - §17.9 (Phase 1 spec answers) replaces the four open questions with the answers of Phase 1 spec §10 SD19, SD44, SD38 and SD62.
- **v0.8.5 (2026-10-20)** — Aligned with PRD v0.8.19, with corrections from the Phase 1 spec work (ledger row `00-Z46`, decisions by Miguel on 2026-10-20).
  - §13.1 (Button Ecosystem) separates the two meanings of "pressed". The machine models the press itself as `active`, `pressed` is an opt-in toggle with `aria-pressed`, and `loading` and `disabled` are props that the machine's guards read (R7 §2.4, R8 §2.2).
  - §13.1 (Button Ecosystem) records the machines the Phase 1 spec picks. ButtonGroup runs on a custom roving-focus machine, and Chip on the pre-built `@zag-js/toggle` 1.46.0 machine.
  - §14.7 (Reset Module to Component Mapping) gives Chip and AvatarGroup the `common` and `button` modules, because each renders an inner native `<button>` (Phase 1 spec §10).
  - §14.8 (State Reflection) says `LineElement` attaches `ElementInternals` for every component behind a protected `internals` accessor that `FormAssociated` reuses, so every component reflects `:state()` (R8 §2.5).
  - §17.4 (Renderer) corrects the error path. A missing child stays a pending placeholder until it arrives and raises no error. An unknown type reaches the surface as a resolver error. Whether a cycle rejects its message or reaches the resolver depends on the `validationConfig` preset, which the Phase 1 spec sets (R1 §2.5.2, §2.7).
  - §17.6 (MCP Apps) states when line://ui works unchanged in a View. The lazy component chunks must be inlined into the View, or load from a CDN origin that the View declares (R5 §2.2, §5.2).
- **v0.8.4 (2026-10-20)** — Aligned with PRD v0.8.18 (ledger row `00-Z45`, decisions by Miguel on 2026-10-19 (projection technique) and 2026-10-20 (D1–D8)).
  - §6 (Base Class — LineElement) says a component declares its tier by composing a `LineMachineController`, draws the controller outside the `LineElement` tree, lists what `line-core/machine` re-exports, and adds that the controller calls `updateProps` on every host update.
  - §8 (State Management) corrects the computed-state and controller wording, adds `initialState` to the Input example, and notes the pre-built PasswordInput and DateInput machines.
  - §9 (Field Architecture) records that a host ID reference does not reach an inner native element in Firefox or Safari, and leaves the labelling mechanism to the Field spec.
  - §12 (Bundle Splitting Rule) says isolation comes from having no barrel, leaves the `sideEffects` value to the Phase 1 spec, and keeps `@websublime/*` external in the library builds.
  - §13.1 (Button Ecosystem) drops "TypeScript enforced" for IconButton, makes ButtonGroup a toolbar with roving focus, and adds Chip as a toggle button.
  - §13.6 (Editable) names the `@zag-js/editable` states. §14.7 gives Chip its own reset row, which the Phase 1 spec settles. §14.8 gives the `:state()` support range.
  - §17.3 (Descriptors and catalogs) sets the catalog validation, names the basic catalog id in full, limits the flat-schema rule to frontend-tool parameters, corrects the form-association note, and leaves `svgPath` to the spec.
  - §17.4 (Renderer) states the projection technique, the error path and the focus rule.
  - §17.5 (Transports) states the A2A payload shapes upstream uses and leaves the accepted shape to the spec, splits the SSE framing, and says how recipes pin the middleware. §17.6 (MCP Apps) names the bridge targets.
- **v0.8.3 (2026-10-13)** — Aligned with PRD v0.8.17 (ledger row `00-Z27`, decision by Miguel on 2026-10-13).
  - §17.4 (Renderer) says the Phase 1 research stage decides the projection technique before the spec.
- **v0.8.2 (2026-10-12)** — Aligned with PRD v0.8.15 (ledger row `00-Z17`, decision by Miguel on 2026-10-12).
  - §17.2 (Agent contract) gains rule C9. A value-bearing or compound component names exactly one commit event, and the rule defines a compound component. The contract now has rules C1–C9.
  - §17.3 (Descriptors and catalogs) points the binding map's commit event at rule C9.
  - §6 (Base Class — LineElement) rewrites the HTMX paragraph. Components work with htmx through native paths, a Playwright harness guards them, and `LineHtmxElement` is deferred past 1.0.
  - §17.8 (Deferred and rejected) rewords the trigger for server-side A2UI → `<line-*>` HTML, because the H1 spike reported on 2026-10-12.
- **v0.8.1 (2026-10-07)** — Aligned with PRD v0.8.6 (ledger row `00-Z11`, decision by Miguel on 2026-10-07).
  - §17 (Agent-Driven UI) added. It covers the layers, the agent contract (rules C1–C8) that every component spec states, descriptors and catalogs, the light-DOM `<line-a2ui-surface>` renderer, transports, the MCP Apps theming bridge, the preview policy, and the deferred items. Evidence lives in `docs/research/00-research-generative-ui.md`.
  - §12 (Bundle Splitting Rule) gains a note that `line-genui` loads component subpaths lazily.
  - §9 (Field Architecture) gains the `line-input` live-edit event that §17.2 rule C3 defines.
- **v0.8.0 (2026-05-19)** — Realigned with PRD v0.8.3 and the revised Manifesto.
  - §4 (CSS Customisation — Dual Layer) rewritten to reflect the layered design system: components now consume **role-namespaced** tokens (`--line-accent-*`, `--line-gray-*`, `--line-success/warning/danger/info-*`) plus the **9 named aliases per role** (`-surface`, `-bg`, `-bg-hover`, `-bg-active`, `-border`, `-solid`, `-solid-hover`, `-text-low`, `-text`) and the sibling **`--line-{role}-contrast`** static token. References to v0.7 single-colour semantic globals (`--line-background`, `--line-solid-background`, `--line-primary-*` as direct hue tokens) removed.
  - §6 (Base Class — LineElement) — Zag.js lifecycle now integrates via the first-party `LineMachineController` (Lit `ReactiveController` exported from `@websublime/line-core/machine`), which wraps `@zag-js/vanilla` primitives. Phase 0 builds this adapter; components never import `@zag-js/vanilla` directly. See PRD v0.8.3 revision note and §2.1.
  - §11 (Icon System) — clarified that `@websublime/line-icons` is **orthogonal to the design system**: it is a separate, optional library. Components consume icons via **slots**; consumers may use `line-icons`, Lucide, Phosphor, Iconoir, or any other library.
  - §12 (Bundle Splitting Rule) — restated under the **umbrella package model**: a single `@websublime/line-components` package with per-component subpath exports, `customElements.define()` as the sole side-effect, declared via the `sideEffects` field. Not per-component packages.
  - Throughout: replaced class-based theming (`.line-schema-X`) with attribute-based theming (`[data-accent]` / `[data-gray]`); replaced the v0.7 28-palette set with Radix Colors 3.x 31 hues; replaced "inverted dark scale" wording with the Radix invariant **semantic-by-step** (step N has the same role in light and dark; pixel values differ).
  - Section headings whose anchors are referenced from PRD §3 are **not renamed** (see §2, §3, §4, §5, §7, §8, §9, §12 below).
- **v0.7.0 (2026-03-12)** — Initial extraction from PRD v0.7.0 §3 (Component Architecture). Superseded in design-system surface area by v0.8.0.

---

## 1. Component Anatomy

```
┌──────────────────────────────────────────────┐
│  <line-dialog>                               │
│                                              │
│  ┌─────────────┐   ┌──────────────────────┐  │
│  │  Zag.js     │   │  Lit                 │  │
│  │  Machine    │──▶│  Shadow DOM          │  │
│  │             │   │                      │  │
│  │  - State    │   │  <div part="overlay">│  │
│  │  - A11y     │   │  <div part="content">│  │
│  │  - Keyboard │   │  <slot>              │  │
│  │  - Focus    │   │  <slot name="title"> │  │
│  └─────────────┘   └──────────────────────┘  │
│                                              │
│  CSS Parts exposed:                          │
│  ::part(overlay) ::part(content)             │
│  ::part(title) ::part(close)                 │
│                                              │
│  Inspector metadata (feature flag):          │
│  version, docs link, scope, qa              │
└──────────────────────────────────────────────┘
```

**Flow:** Zag.js manages all logic (state, transitions, a11y, keyboard, focus trapping) → Lit renders shadow DOM with `part` attributes on every relevant element → Consumer styles via `::part()` or by consuming role/alias variables (`--line-accent-*`, `--line-{role}-bg`, …) exposed by the layered design system (`line-tokens` + `line-colors` + `line-themes`, optionally with `line-schemas` / `line-utils`).

---

## 2. Composition Model

**Hybrid approach:**

- **Simple components** (button, badge, avatar, toggle) — Single custom element with slots. No benefit in fragmenting.
- **Complex components** (dialog, combobox, menu, tabs, accordion) — Composable sub-components. Each sub-component exposes its own `::part()` selectors. The consumer decides what to render and where.

**Simple component example:**

```html
<line-button>
  <line-icon slot="prefix" library="lucide" name="check"></line-icon>
  Save
</line-button>
```

**Complex component example (Radix-style):**

```html
<line-dialog>
  <line-dialog-trigger>
    <button>Open</button>
  </line-dialog-trigger>
  <line-dialog-content>
    <line-dialog-title>Title</line-dialog-title>
    <line-dialog-close></line-dialog-close>
    <p>Content</p>
  </line-dialog-content>
</line-dialog>
```

**Composition via slot (Field + Input):**

```html
<line-field>
  <span slot="label">
    Email <line-icon library="lucide" name="info"></line-icon>
  </span>
  <line-input>
    <line-icon slot="prefix" library="lucide" name="mail"></line-icon><input type="email" name="email" required>
  </line-input>
  <span slot="hint">We use your email for login</span>
  <span slot="error">
    <line-icon library="lucide" name="circle-alert"></line-icon>
    Invalid email address
  </span>
</line-field>
```

The Field does not import the Input. The Input does not know the Field exists. Both work standalone. Connected via `<slot>` and events.

---

## 3. Slot vs Internal Part — Decision Rule

Components expose **slots** for content the consumer controls, and **internal parts** for elements the component must coordinate with its state machine.

| Who controls the action? | Approach | Examples |
|--------------------------|----------|----------|
| Consumer decides content and behaviour | **Slot** | prefix, suffix icons; label, hint, error text |
| Component needs to coordinate state/action | **Internal part** | password toggle, clear button, increment/decrement steppers |

A prefix icon is a slot — the component doesn't know or care what it is. A password visibility toggle is an internal part — the component must toggle the input `type` between "password" and "text" when clicked. A clear button is an internal part — it must call `CLEAR` on the machine.

---

## 4. CSS Customisation — Dual Layer

Two surfaces, one strategy. Use **CSS custom properties** for token-level adjustments. Use **`::part()`** for total visual control. Both ship by default on every styleable zone (Manifesto Principle 4).

**Layer 1: Custom properties — Quick adjustments**

Custom properties form three concentric tiers (full cascade documented in PRD §9.11). Components consume from each tier; consumers override at any tier.

| Tier | Origin | Examples |
|------|--------|----------|
| **Foundation tokens** | `@websublime/line-tokens` (L0) | `--line-size-3`, `--line-radius-2`, `--line-shadow-3`, `--line-easing-out`, `--line-z-overlay`, `--line-motion-fast` |
| **Palette tokens** | `@websublime/line-colors` (L1) | `--line-amber-1..12`, `--line-amber-contrast`, `--line-slate-1..12`, … (31 hues × 12 steps; `light-dark()` per step; `--line-{hue}-contrast` is black or white on step 9: one value for the 25 saturated hues, `light-dark(#000, #fff)` for the six gray hues) |
| **Role tokens (numeric)** | `@websublime/line-themes` (L3) | `--line-accent-1..12`, `--line-gray-1..12`, `--line-success-1..12`, `--line-warning-1..12`, `--line-danger-1..12`, `--line-info-1..12`, plus the sibling `--line-{role}-contrast` (one per role; a `var()` of the active hue's contrast token, so it follows that hue's value in each mode) |
| **Role aliases (named)** | `@websublime/line-themes` (L3) | `--line-{role}-surface` (step 2), `-bg` (step 3), `-bg-hover` (step 4), `-bg-active` (step 5), `-border` (step 7), `-solid` (step 9), `-solid-hover` (step 10), `-text-low` (step 11), `-text` (step 12) — 9 aliases × 6 roles = 54 alias variables |
| **Component tokens** | Defined inside `:host` by each component | `--line-button-radius`, `--line-button-bg`, `--line-button-color`, … (always `--line-{component}-{prop}`) |

```css
/* Adjust component tokens on the host element */
line-button {
  --line-button-radius: var(--line-radius-round);
  --line-button-height: 3rem;
  --line-button-font-size: var(--line-font-size-3);
}

/* Re-bind the primary surface to a different role: */
line-button[variant="primary"] {
  --line-button-bg: var(--line-danger-solid);
  --line-button-color: var(--line-danger-contrast);
}
```

**Components consume role/alias tokens, never hue tokens directly.** A `<line-button variant="primary">` resolves its surface as `var(--line-accent-solid)` (or `var(--line-accent-9)` in numeric form) plus `var(--line-accent-contrast)` for the foreground. The hue currently bound to the `accent` role is determined by `data-accent` on an ancestor (default: `indigo`). This is the single rule that makes attribute-based theming work — see [PRD §9.4 (Theme Application)](./PRD.md) for the full design rationale.

**Layer 2: `::part()` — Total control over internal elements**

```css
line-button::part(root) {
  background: linear-gradient(135deg, pink, purple);
  border: none;
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
```

Component tokens follow the `--line-{component}-{prop}` convention. Consumers override these for quick adjustments. `::part()` provides total control for consumers who want absolute customisation. Complementary, not redundant.

**Token naming conventions (Manifesto Law 2):**

| Prefix | Layer | Examples |
|--------|-------|----------|
| `--line-{family}-{step}` | Foundation tokens (`line-tokens`) | `--line-radius-2`, `--line-size-3`, `--line-shadow-2` |
| `--line-{hue}-{step}` | Palette tokens (`line-colors`) | `--line-blue-9`, `--line-slate-12`, `--line-amber-3` |
| `--line-{hue}-contrast` | Palette contrast tokens (`line-colors`) | `--line-blue-contrast` (`#000`), `--line-indigo-contrast` (`#fff`), `--line-slate-contrast` (`light-dark(#000, #fff)`) |
| `--line-{role}-{step}` | Role tokens (`line-themes`) | `--line-accent-9`, `--line-gray-3`, `--line-danger-2` |
| `--line-{role}-{alias}` | Role aliases (`line-themes`) | `--line-accent-solid`, `--line-gray-bg-hover`, `--line-danger-text` |
| `--line-{role}-contrast` | Role contrast token (`line-themes`) | `--line-accent-contrast` (resolves through the active hue) |
| `--line-{component}-{prop}` | Component tokens | `--line-button-radius`, `--line-input-padding-x` |

All public custom properties we author are `--line-*` prefixed. Standard HTML hooks (`data-accent`, `data-gray`, ARIA attributes, etc.) follow web conventions and are exempt (Manifesto Law 2).

**Theme application is attribute-based (no class-based theming).** Themes are not entities — a theme is the `(accent, gray)` pair selected via two independent attributes on any element:

```html
<html data-accent="indigo">                              <!-- default accent + auto-paired slate -->
<html data-accent="amber" data-gray="slate">             <!-- explicit accent + explicit gray -->
<section data-accent="violet">…</section>                <!-- scoped theming nests naturally -->
```

Because `accent` and `gray` namespaces are independent, multiple colour contexts can coexist on the same page without conflict. Semantic roles (`success`, `warning`, `danger`, `info`) are **fixed at `:root`** and never re-skinned by theme choice — a red error and a green success are usability invariants.

**Light/dark via `light-dark()`** — palette tokens (`line-colors`) are mono-declaration; the active value is chosen by the computed `color-scheme` property. Each step has a **fixed semantic function** identical in light and dark (step 1 is always app background; step 9 is always solid brand; step 12 is always high-contrast text). The pixel values differ between modes; the role of step N never changes (Radix invariant — see PRD §9.2).

---

## 5. CSS Parts Naming Convention

```css
::part(root)        /* Main container */
::part(trigger)     /* Activating element */
::part(content)     /* Content area */
::part(overlay)     /* Backdrop/overlay */
::part(title)       /* Title */
::part(description) /* Description */
::part(close)       /* Close button */
::part(dismiss)     /* Dismiss control wrapper (e.g., alert dismiss slot) */
::part(icon)        /* Icon */
::part(indicator)   /* State indicator */
::part(separator)   /* Separator */
::part(item)        /* Item in lists */
::part(label)       /* Label */
::part(input)       /* Internal input */
::part(toggle)      /* Toggle element (e.g., password visibility) */
::part(clear)       /* Clear/dismiss button */
::part(increment)   /* Increment stepper */
::part(decrement)   /* Decrement stepper */
::part(remove)      /* Remove button (e.g., dismiss of a removable item) */
::part(loading)     /* Loading content wrapper (e.g., button spinner and text) */
::part(svg)         /* Root <svg> of an injected graphic (e.g., an icon glyph) */
::part(overflow)    /* Overflow indicator (e.g., avatar group +N) */
::part(actions)     /* Actions wrapper (e.g., alert follow-up buttons) */
```

Short, semantic names reused across components. A developer who learns the parts of one component already knows others.

---

## 6. Base Class — LineElement

**Note:** The current codebase uses `ComponentElement` with `ComponentMixin`. The refactoring to `LineElement` is a Phase 0 task (PRD §7.2).

```
LitElement
  └── LineElement (refactored base class)
        ├── Inspector mixin (feature flag via localStorage)
        ├── Metadata mixin (version, docs, qa)
        ├── Direction mixin (LTR/RTL)
        └── FormAssociated mixin (opt-in formAssociated; reuses LineElement internals)
              ├── FormControl mixin (the Phase 2 form layer on FormAssociated; Phase 2 spec §10 SD1)
              ├── Pre-built machine components — compose a `LineMachineController`
              │     ├── LineDialog (uses @zag-js/dialog)
              │     └── ...
              ├── Custom machine components — compose a `LineMachineController`
              │     ├── LineInput (uses custom createMachine)
              │     └── ...
              └── Static components (no machine)
                    ├── LineBadge
                    └── ...

LineMachineController — Lit `ReactiveController`, exported from `@websublime/line-core/machine`, wraps `@zag-js/vanilla`
```

A component declares its tier by composing a `LineMachineController` with a pre-built Zag.js machine or a custom `createMachine()` result, or by composing none (static). `LineElement` holds no machine. Each component owns its controller, and static components carry no machine overhead.

`LineElement` attaches `ElementInternals` for every component (§14.8). The `FormAssociated` mixin reuses those internals and sets `formAssociated` (Phase 1 spec §10 SD19, task C23).

**Zag.js integration is via the first-party `LineMachineController` adapter** (Lit `ReactiveController` exported from `@websublime/line-core/machine`). The adapter wraps the framework-agnostic `@zag-js/vanilla` package (`VanillaMachine`, `normalizeProps`, `spreadProps`, `mergeProps`) and provides:

- **Lit-aware reactivity.** `host.requestUpdate()` is called on each machine state transition, so Lit re-renders deterministically.
- **Lifecycle management.** By default the machine starts in `hostConnected` (subscribes to state). A component can opt in to a start after its first render instead, and every Phase 2 machine does, because Zag's start effects query the shadow root, which is empty before the first render; the slider thumb then stays hidden and the checkbox press tracking never binds. The later start fixed both only with a template that renders every part with its final `id` and `role` before the machine starts, so an opted-in component's first render meets that condition (Phase 2 research R1 §2.2, §5 item 2). Phase 1 components keep the default, which is revisited at the Phase 2 exit. The machine stops in `hostDisconnected` (unsubscribes). No manual `connectedCallback`/`disconnectedCallback` plumbing in component subclasses.
- **Host props into the machine.** The controller hands the component's props function to the machine at start and calls `updateProps({})` on every host update. The empty patch adds no props source and still notifies the machine, so it re-reads the live function. A component declares its machine props as a function of its properties, so controlled props and prop `watch` effects follow host property changes.
- **Graceful failure (Manifesto Law 9).** If the machine fails to start, or an action, an effect or a props update throws at run time, the controller flags fallback mode and the component renders a static state. A form control's fallback template wires its controls to `setFormValue`, so the form value matches what the fallback shows, except Input, Textarea and PasswordInput, whose author control keeps its own value (Phase 2 spec §10 SD6, SD46). No uncaught error propagates. [INFERENCE: the run-time catch is not probed. Zag runs actions in a microtask of `send`, outside the controller's `try` around start (Phase 2 research R1 §2.10, §7 Q4), so the Phase 2 spec probes where the controller can catch them.]
- **DOM ownership (Manifesto Law 5).** Machine effects inside the component's own tree, such as Zag writing `checked`, `value` or focus on an element of its shadow root, belong to the component's reactive cycle. On author-supplied light DOM a component writes only in these ways:
  - it sets standard properties and calls standard methods on a native control it adopts from its slot, such as `value`, `setCustomValidity()`, ARIA reflection properties and the height that auto-resize sets (§15.1);
  - an orchestrator such as Field sets ARIA reflection properties on the control it orchestrates (§9);
  - a host that manages `line-*` children (a group or family host) writes documented hooks on them, such as ButtonGroup's roving `tabindex` and position;
  - Button creates a transient native submitter in the author's form and removes it in the same task.

  No component restructures author DOM, and no component or machine effect appends a node to `document.body`. `@zag-js/date-input` 1.49.0 appends a `role="alert"` live region to `document.body` per instance by default. DateInput overrides the machine's `setupLiveRegion` effect, so the region is created in its own shadow root from the start (`createLiveRegion({ level: "assertive", document, root })`), and its `announceSegmentValue` action, so the announcement carries consumer text (Phase 2 spec §10 SD39) [INFERENCE: the override path is read from source; a Phase 2 spec probe gate]. If the override does not take effect, DateInput falls back to moving that region into its own shadow root right after the machine starts (§13.3).
- **Single import surface.** Re-exports `normalizeProps`, `spreadProps`, `mergeProps`, `VanillaMachine` and the type `Attrs` from `@zag-js/vanilla`, so component authors import from one place: `@websublime/line-core/machine`. It leaves out `toStyleString`, which `@zag-js/vanilla` has exported since 1.44.0. **No component imports `@zag-js/vanilla` directly** — the adapter is the single point of maintenance for Zag API changes. Note: `bindable` is **not** re-exported because `@zag-js/vanilla` does not publicly export it. It is an internal Zag helper accessed inside machine configs via the `context({ bindable })` callback (see §8 example).

There is **no first-party Lit adapter in Zag's monorepo** (`packages/frameworks/` contains only `preact`, `react`, `solid`, `svelte`, `vanilla`, `vue`) — `LineMachineController` is the line://ui adapter, authored in Phase 0 (PRD §7.2).

**Failure mode (Manifesto Principle 9 / Law 9):** if a machine fails to initialise or run, the component renders in a static fallback state and never throws an uncaught error at the consumer.

**HTMX through native paths.** Components work with htmx through native paths. These paths are host-level `hx-*` attributes, `hx-*` attributes on slotted light-DOM children, a form-associated value inside an htmx form, and the §17.2 rule C9 commit event as `hx-trigger`. A Playwright harness guards those paths on htmx 2 and htmx 4 in chromium, firefox and webkit (PRD Appendix A). A host-level `click` trigger on a compound host fires for every click inside its shadow root, as the H1 `hostNative` check showed. Consumers therefore trigger on the commit event. The H1 spike ended exploratory on 2026-10-12. `LineHtmxElement` is deferred as a nice-to-have after 1.0, and `packages/line-core/__experimental__/htmx/` stays as an unbuilt reference. The evidence lives in `docs/retrospective/00-phase-00-retro.md`. No component in this document depends on an HTMX adapter.

---

## 7. Form Association Strategy

Form controls participate in native HTML `<form>` elements in one of two ways (MANIFESTO Law 7). Input, Textarea and PasswordInput take an author's native `<input>`, `<textarea>` or `<input type="password">`, slotted in light DOM, as their control (Phase 2 spec §10 SD46). That control is the only form participant, with or without JavaScript (§15.1). Every other form control participates through `ElementInternals` (`static formAssociated = true`, through the opt-in `FormAssociated` mixin in the base class); the hosts of Input, Textarea and PasswordInput set it too, for its callbacks only (below).

**What the platform provides to a form-associated element:**

- A focused `<line-button type="submit">` submits its form on Enter or Space. Implicit submission (Enter in a text field) never picks a custom element as the form's default button, because the platform considers only native submit buttons (WICG/webcomponents#814; spec `0002-button.md`)
- Enter in a form-associated text control submits nothing by itself, because implicit submission does not cross the shadow boundary. A control may reproduce the HTML implicit-submission algorithm, which clicks the form's default button, and that emulation counts as native semantics (MANIFESTO Law 7). SearchInput, NumberInput and DateInput run it on Enter, and Editable never does, because Enter commits its edit. The default button is the form's first native submit button, which the emulation clicks when it is enabled and leaves alone when it is disabled; with none, it calls `requestSubmit()` when the form owns at most one blocking field, counting native text-like inputs, the slotted controls of Input and PasswordInput among them, and the emulating controls (Phase 2 spec §10 SD5; Phase 2 research R2 §2.5, §4 item 5, §6 Q7)
- `<line-search-input name="q">` appears in `FormData` through `setFormValue()`
- `form.reset()` and `<line-button type="reset">` run each element's `formResetCallback`. The platform resets nothing inside a shadow root, so the component resets its value, its inner control and its state there (Phase 2 research R2 §2.3)
- Constraint attributes (`required`, `pattern`, `minlength`) on a form-associated host do nothing by themselves. The component computes its validity and sets it through `setValidity()` with an anchor (R2 §2.1). The slotted native control of Input, Textarea and PasswordInput validates natively
- `:invalid`/`:valid` CSS pseudo-classes work
- `form.checkValidity()` and `form.reportValidity()` work

**What line://ui does NOT provide:**

- No `<line-form>` wrapper component. Each framework has its own form management solutions. Nice-to-have post-1.0.
- No cross-field validation orchestration. This is application-level logic.

**Form-associated components:** Button, SearchInput, DateInput, Select, Checkbox, RadioGroup, Switch, NumberInput, Editable, ToggleGroup, Slider, Combobox, DatePicker, TimePicker, ColorPicker, PinInput, Rating, RangeSlider, FileUpload, TagInput, MentionInput, SearchField. Input, Textarea and PasswordInput are not on the list, because their slotted native control is the form participant; a host that submitted a value of its own would submit it twice (Phase 2 research R7 §2.3), and for PasswordInput the engine would also save that value in its form state, which it never does for a native password input (Phase 2 spec §10 SD46). Their hosts set `formAssociated` for its callbacks only, without a form value (Phase 2 spec §10 SD6, SD46; R7 §7 Q2).

---

## 8. State Management — Unified via Zag.js

**Three tiers of state management:**

| Tier | What | When to use | Examples |
|------|------|-------------|----------|
| **Pre-built machine** | Uses existing `@zag-js/*` package | Complex components where Zag.js provides a production-ready machine | Dialog, Select, Combobox, Tabs, Accordion |
| **Custom machine** | Uses `createMachine()` from `@zag-js/core` | Interactive components with states where no pre-built machine exists | Input, Textarea, Field, Tag Input, Search Field |
| **Static** | No machine | Purely presentational components with zero interaction state | Badge, Separator, Skeleton, VisuallyHidden, Center |

PasswordInput runs a custom machine: Miguel settled its tier on 2026-11-27 (ledger row `01-Z29`), when he made it the form-associated text control of the Phase 2 validating set, so `@zag-js/password-input` 1.49.0 is not used. Since 2026-12-04 its control is the author's slotted `<input type="password">`, and the machine holds only the visibility (Phase 2 spec §10 SD46); SearchInput then became the validating set's text control (Phase 2 spec §10 SD47). DateInput is pre-built on `@zag-js/date-input` 1.49.0 (§13.3).

**Why custom machines for "simple" components like Input:**

Components like Input, Textarea, and Field have rich interaction states: focus/blur, error/invalid, disabled, readonly, empty/filled, loading, required. With a custom Zag.js machine, every interactive component gets: explicit state transitions, computed states (derived on read; the vanilla adapter does not memoize them), controlled/uncontrolled values via `bindable` where the machine drives a value, guards preventing invalid transitions, watch for reactive side effects, and inspector integration. The machine never stores a form value or validity: Input, Textarea and PasswordInput keep both on the author's slotted control (Phase 2 spec §10 SD6, SD46), and a `FormControl` control keeps them on the host, where the layer computes validity and the machine only drives the value (Phase 2 spec §10 SD1–SD3). Controlled props and prop `watch` effects follow the host because the machine reads its props through a function and the controller passes every host update to it (§6).

**Lifecycle and integration.** Both pre-built and custom machines are wired into the component via `LineMachineController` (see §6). The component creates the machine config (or imports a pre-built one), instantiates the controller in its constructor (`#ctrl = new LineMachineController(this, { machine, props })`, with `props` a function of the host properties), and the controller handles `subscribe / start / stop / updateProps / requestUpdate` automatically. Component code never imports `@zag-js/vanilla` directly.

**Custom machine example (illustrative; not a form control, see above):**

```typescript
import { createMachine } from '@zag-js/core';
import { LineMachineController, normalizeProps, spreadProps } from '@websublime/line-core/machine';

const machine = createMachine<ExampleSchema>({
  props({ props }) {
    return { disabled: false, readOnly: false, ...props }
  },
  initialState() {
    return "idle"
  },
  context({ prop, bindable }) {
    return {
      value: bindable(() => ({
        defaultValue: prop("defaultValue") ?? "",
        value: prop("value"),
        onChange(value) { prop("onChange")?.({ value }) }
      })),
      highlighted: bindable(() => ({ defaultValue: false })),
    }
  },
  computed: {
    isEmpty({ context }) { return context.get("value") === "" },
    isHighlighted({ context }) { return context.get("highlighted") },
  },
  states: {
    idle: {
      on: { FOCUS: { target: "focused" } }
    },
    focused: {
      on: {
        BLUR: { target: "idle", actions: ["clearHighlight"] },
        CHANGE: { actions: ["setValue"] },
      }
    }
  }
})
```

**Collections for item-based components:**

Zag.js provides `ListCollection` and `TreeCollection` from `@zag-js/collection`. These provide navigation, search, filtering, reordering, and disabled item support. Collections are immutable.

- **Pre-built machines using collections:** Select, Combobox, Menu, Tree View
- **Custom machines + collections:** Tag Input, List View, Kanban Board, Search Field

---

## 9. Field Architecture

The Field is the orchestrator that connects labels, hints, errors, and required indicators to any form control, native or line. It does not import any specific control — it uses `<slot>`, native events and the control's `validity`. It also watches `disabled` on the control and its ancestor fieldsets through a `MutationObserver`, re-reads the control's state in a task after its form owner fires `reset`, and, for `line-input`, `line-password-input` and `line-textarea`, matched by tag name with no import, reads the host's slotted native control (Phase 2 spec §6.C.2 C6, §10 SD9).

**Slots:** `label` (free content), `default` (the form control), `hint` (help text), `error` (error message — visible in error state).

**Host data attributes:** `data-focused`, `data-filled`, `data-error`, `data-disabled`, `data-readonly`, `data-required`. `data-error` reflects a shown error, which is the explicit `error` prop or the control invalid after interaction. The control's own `data-invalid` reflects its validity (§17.2 C4, §14.8), and the two differ before the first interaction; a consumer reaches the control's state from the Field through `:has()` (Phase 2 research R3 §2.7).

**State detection priority:**
1. Explicit props — `<line-field error>` overrides everything
2. Native events from the control, for any control — `focusin` and `focusout` for focus, `input` and `line-change` or the native `change` for value, and `invalid` in the capture phase for validity, with a re-read of `control.validity` after each (Phase 2 research R3 §2.5)
3. The validity-change event of a line control, for a validity change that no user event signals, such as external `custom-validity` or A2UI checks: `line-validity-change`, with `detail: { valid, message }` (Phase 2 spec §10 SD7; R3 §7 Q5)

**Label connection:** element reflection. The Field writes `control.ariaLabelledByElements` (the slotted label) and `control.ariaDescribedByElements` (the hint, and the error while it is shown) on the slotted control. A native control uses them as is. A line control overrides both accessors and forwards them to the element that carries its role (§17.2 C5); for Input, Textarea and PasswordInput (Phase 2 spec §10 SD46) that element is the author's slotted control, a reflection-property write that MANIFESTO Law 5 allows (§6). Its rendering, Lit or Zag `spreadProps`, never writes `aria-labelledby` or `aria-describedby` on that element, because writing or removing the attribute clears the reflected elements (Phase 2 research R3 §2.3, §5 items 1–2). ID references do not cross the shadow boundary. An `aria-labelledby` ID on the child host names a `generic` host and leaves an inner role element unnamed in Chromium, Firefox and Safari. A host role through `ElementInternals` names the host and leaves an inner native element unnamed. Reference target ships only in Chromium and forwards only references that point at the host, such as `<label for>`, not an `aria-labelledby` written on the host (R3 §6 item 1). The Field forwards clicks on any other label content to `.focus()` on the control and never writes `for` on an author's `<label>` (MANIFESTO Law 5, §6); an author `<label for>` activates natively, through `delegatesFocus` or the Input, Textarea and PasswordInput host, and names the control through Field's references or the label writer (Phase 2 spec §6.C.2 C6, §10 SD43; R3 §7 Q3).

**Required indicator:** `::part(indicator)` — consumer/theme styles it. Uses the shared `indicator` part name from §5 (semantic: "state indicator").

**Floating label:** NOT built in. `data-focused` and `data-filled` enable it via pure CSS. Pattern documented in Storybook.

**Field-compatible controls:** any control, native or line, that the Field reads through the native events and `validity` above and focuses with `.focus()`. A line control also:
1. Emits `line-change` on commit and `line-input` with `detail.value` on every live edit (§17.2, rules C3 and C9)
2. Emits the validity-change event when its validity changes without a user event. For Input, Textarea and PasswordInput, a script write to the slotted control's `value` or a direct `setCustomValidity()` on it signals nothing, as for a native control (Phase 2 spec §6.C.2 C1)
3. Overrides `ariaLabelledByElements` and `ariaDescribedByElements` and forwards them to its role element, which for Input, Textarea and PasswordInput is the author's slotted control (§6, MANIFESTO Law 5; Phase 2 spec §10 SD46)

`line-focus` and `line-blur` are not part of the contract, because `focusin` and `focusout` cross the shadow boundary and carry the same information (R3 §2.5). `change` does not cross it, which is why a line control emits `line-change`.

---

## 10. Component File Structure

```
packages/line-components/src/dialog/
├── dialog.ts              ← <line-dialog> root
├── dialog-trigger.ts      ← <line-dialog-trigger>
├── dialog-content.ts      ← <line-dialog-content>
├── dialog-title.ts        ← <line-dialog-title>
├── dialog-close.ts        ← <line-dialog-close>
├── dialog.types.ts        ← Types/interfaces
└── index.ts               ← Public exports
```

---

## 11. Icon System

Icons are **orthogonal to the design system.** `@websublime/line-icons` is a separate, optional icon library that shares the line://ui brand and naming conventions but is **not** one of the five design-system packages (`line-tokens`, `line-colors`, `line-schemas`, `line-themes`, `line-utils`). This mirrors the Radix Themes / `@radix-ui/react-icons` split (PRD §6.1, §9.1).

**Components consume icons via `<slot>`, not by importing an icon library** (Manifesto Law 4: composition over inheritance, slots over props for content). A `<line-button>` does not import `<line-icon>`; it exposes a `prefix` slot that the consumer fills with whatever icon element they prefer — `<line-icon>`, a Lucide SVG, a Phosphor component, an Iconoir tag, a raw inline `<svg>`, or anything else.

```html
<line-button>
  <line-icon slot="prefix" library="lucide" name="check"></line-icon>
  Save
</line-button>

<line-button>
  <svg slot="prefix" viewBox="0 0 24 24"><!-- raw SVG --></svg>
  Save
</line-button>
```

**`<line-icon>` (when used) is an abstract wrapper with an agnostic registry:**

```html
<line-icon name="check" library="phosphor"></line-icon>
<line-icon name="arrow-right" library="lucide"></line-icon>
<line-icon src="/my-icons/custom.svg"></line-icon>
```

- `line-icon` reads its **registry** from a shared module, `src/shared/icon-registry.ts`. The module keeps a slot at `globalThis[Symbol.for('line.icon-registry')]` that holds `{ registry, events }`, where `events` is an `EventTarget`. The module creates the slot on first access (`setIconRegistry`, the `LineIcon.registry` getter or setter, or a `<line-icon>` connect), never at module load, so `define()` stays the only module-top side effect of `./icon` and the root defines and creates nothing (§12; Phase 1 spec AM-010). Every copy, such as separate jsDelivr `+esm` bundles or another version, reads and writes one place (Phase 1 spec AM-006, decision D-G; AM-008). The consumer sets it with `setIconRegistry(registry)` exported from the `line-components` root `"."` (which defines no element, §12) or through the static hook `LineIcon.registry`; both write `registry` in that slot and dispatch a `line-icon-registry-change` event on `events`. The event name carries the Law 2 prefix, because it is a cross-copy, cross-version contract (Phase 1 spec AM-010). Every `<line-icon>` copy subscribes to `events` through the slot when it connects, unsubscribes when it disconnects, and resolves again on `line-icon-registry-change`, so an element that connects before the registry is set still renders (Phase 1 spec AM-008). The registry is any object that satisfies `LineIconRegistry`, `resolve(library: string, name: string, options?: { weight?: string }): Promise<string | SVGElement>`, such as the `line-icons` `IconRegistry`. `<line-icon>` has a `weight` attribute, which it passes as `options.weight`, and a boolean `mirror` attribute; with `mirror` set, its own CSS flips the glyph under `:dir(rtl)`. On the agent path the surface sets `weight` and `mirror` from its `iconMap` entry (§17.4). `line-components` defines and exports the `LineIconRegistry` type from its root, so it gains no edge to `line-icons`. `line-genui` never writes the registry; its docs show the consumer line (Phase 1 spec §10 SD15, AM-004, AM-006).
- Each library is a resolver: given a name, returns the SVG.
- Zero icons bundled in `line-icons` core — the consumer brings their own resolver (Lucide, Phosphor, Iconoir, `@radix-ui/react-icons`, custom).
- `name` resolves only together with `library`. `line-icons` picks no default set, so a `name` without `library` renders the neutral C8 state (§17.2), as does a `library` the registry does not know (Phase 1 spec §6.C.3, §10 SD15, SD92).
- `<line-icon>` is decorative by default and hides itself from assistive technology. A host `aria-label` or `aria-labelledby` makes it an `img` with that name. Its size comes from the `--line-icon-size` custom property, default `1em`, and its colour from `currentColor`; it has no `size` attribute (spec `0014-icon.md`).
- Dependency direction is one-way: `line-icons → line-tokens` is permitted (icons reuse icon-size / sizing tokens); the inverse is forbidden.

---

## 12. Bundle Splitting Rule

> Sub-components of a family share a single entrypoint. Independently usable components have separate entrypoints. A component belongs to a family when it requires its parent to function. Slotted sub-components that cannot work without their parent share the family's entrypoint; an independently usable component placed in another component's slot, such as ButtonGroup's buttons or AvatarGroup's avatars, keeps its own entrypoint (MANIFESTO Law 6).

**Umbrella package, not per-component packages (Manifesto Law 6).** All components ship inside a single `@websublime/line-components` package with **one version and one changelog**. Each component family or independent component is exposed as a **subpath export** in `package.json` — `@websublime/line-components/button`, `@websublime/line-components/dialog`, etc. There is no central barrel that imports every component; the root `"."` export is intentionally minimal (types and shared utilities only). This is **not** a Lerna-style "one package per component" layout — the umbrella keeps a single source of truth while subpath exports preserve tree-shaking and bundle isolation.

**Side-effect contract.** Each component file calls `customElements.define()` at module top — this is the **only** side-effect. Importing one component never imports or executes another. There is no barrel, so a consumer that imports one subpath pulls in only that subpath's module graph, and unused subpaths never enter the bundle. The `"sideEffects"` field does not provide this isolation, because listing a file keeps it in the bundle and an entry-file list drops registrations whose `define()` sits in a shared chunk. `line-components` and `line-genui` therefore omit the field and use the default Rolldown chunks; the other packages keep theirs (Phase 1 spec §4, §4.3–§4.5, §10 SD4, SD5). A registration harness, an isolation scan and one esbuild consumer bundle verify the split on the packed tarball (Phase 1 spec §7.5, §10 SD4).

**Shared runtime stays external.** The library builds keep `@websublime/*` external, so a consumer that imports `line-core` and a component gets one `LineElement` class. A copy of `line-core` inlined into `line-components` would give two classes, and `instanceof` would fail. Each build derives `external` from its manifest's `dependencies` and `peerDependencies`, plus the package's own name, so every bare specifier in `dist/` is declared or is a self-reference through the package's `exports` (Phase 1 spec §10 SD2, AM-050).

```js
// Consumer imports surgically — registers only what is used
import '@websublime/line-components/button';
import '@websublime/line-components/field';
import '@websublime/line-components/input';
```

A button must not drag in a dialog.

**Examples of families (single entrypoint).** The rule decides every component; these rows illustrate it. The Phase 2 families (`./select`, `./radio-group`, `./toggle-group`) are light-DOM families: their sub-components are elements that the consumer authors inside the family host, so every ID reference stays in one tree (Phase 2 research R4 §2.5, R8 §2.2).

| Entrypoint | Registers |
|------------|-----------|
| `./dialog` | line-dialog, line-dialog-trigger, line-dialog-content, line-dialog-title, line-dialog-close |
| `./tabs` | line-tabs, line-tab-list, line-tab-trigger, line-tab-content |
| `./accordion` | line-accordion, line-accordion-item, line-accordion-trigger, line-accordion-content |
| `./menu` | line-menu, line-menu-trigger, line-menu-content, line-menu-item, line-menu-separator |
| `./select` | line-select, line-select-trigger, line-select-content, line-select-item, line-select-group |
| `./combobox` | line-combobox, line-combobox-input, line-combobox-content, line-combobox-item |
| `./popover` | line-popover, line-popover-trigger, line-popover-content |
| `./tooltip` | line-tooltip, line-tooltip-trigger, line-tooltip-content |
| `./toast` | line-toast, line-toast-group |
| `./menubar` | line-menubar, line-menubar-menu, line-menubar-trigger, line-menubar-content, line-menubar-item |
| `./radio-group` | line-radio-group and its item tag |
| `./toggle-group` | line-toggle-group and its item tag |

The Radio Group and Toggle Group item tags are `line-radio-group-item` and `line-toggle-group-item` (Phase 2 spec §10 SD13; R8 §6 item 2), and the family host applies each part's machine props to its `line-*` parts (Phase 2 spec §10 SD12; R4 §6 Q5). A radio in an item's own shadow root does not join its group (R1 §2.9, probe P3), so the Radio Group spec is approved only after its item shape passes that probe.

**Examples of independent entrypoints:** `./button`, `./icon-button`, `./button-group`, `./split-button`, `./input`, `./password-input`, `./search-input`, `./date-input`, `./textarea`, `./field`, `./fieldset`, `./checkbox`, `./switch`, `./slider`, `./number-input`, `./editable`, `./icon`, `./alert`, `./chip`, `./avatar`, `./avatar-group`, `./presence`, `./spinner`.

**There is no convenience "import everything" barrel.** Consumers explicitly import the subpaths they need. The root `"."` export is intentionally minimal (types and shared utilities only). This enforces bundle isolation by construction (Manifesto Law 6) — no consumer can accidentally drag in the full catalogue with a single import.

**`line-genui` keeps the rule.** `@websublime/line-genui` loads component subpaths lazily from its catalog, through one `import()` per descriptor on the first sight of a type, and never defines component tags eagerly (§17.4).

---

## 13. Detailed Component Decisions

Architectural decisions for specific components that were debated and resolved. These inform the individual `docs/specs/` files but are documented here because they establish patterns reused across the catalogue.

### 13.1 Button Ecosystem

- **Button** — Custom machine, `formAssociated: true`, supports `type="submit|reset|button"`, slots: prefix/suffix/default/loading. The machine models the press itself as `idle → active`. `pressed` is an opt-in toggle that sets `aria-pressed`. `loading` and `disabled` are props that the machine's guards read. All four reflect as `data-*` attributes and `:state()` (§14.8). Loading state is headless (state only, no bundled spinner); the `loading` slot inside `::part(loading)` renders only while loading. `variant` is a reflected enum, `default | primary | borderless`. A submit activation clicks a temporary native submit button in the form, so `name`, `value` and the `form*` overrides behave natively (spec `0002-button.md`).
- **IconButton** — Separate component, `aria-label` required, same machine as Button. The shared machine lives in `packages/line-components/src/shared/button-machine.ts`, which Button and IconButton both import. Law 4 does not cover it because it is not a component (Phase 1 spec AM-002). TypeScript cannot check the name in markup or on elements the A2UI surface creates by tag at run time. The descriptor therefore requires the name, the surface rejects a nameless node, and the axe gate covers hand-written markup (Phase 1 spec §10 SD36).
- **ButtonGroup** — `role="toolbar"` with roving focus (APG Toolbar). Arrow keys move between the buttons, and the group is one Tab stop. A custom roving-focus machine drives it, because `@zag-js/toolbar` ships only pre-release versions (`latest` and `next` are 2.0.0-next.x on 2026-10-20). Border collapse, slot-based (does NOT import Button).
- **SplitButton** — Custom, Phase 3 (depends on Button + Menu), bundles both internally.
- **ToggleButton** — NOT a separate component; use ToggleGroup with single item or Button with `pressed` state.
- **Chip** — A toggle button with `aria-pressed`, Phase 1. It runs on the pre-built `@zag-js/toggle` 1.49.0 machine and carries no remove button.

### 13.2 Avatar Group

- **Avatar** — Static, slots: default/fallback/status, parts: root/image/fallback.
- **AvatarGroup** — Custom machine (NOT static), states: `collapsed ↔ expanded ↔ overflow_open`. Hover expands, click on overflow opens popover. Props: max, size, spacing.

### 13.3 Input Decomposition

- **Input** — Custom machine around an author's native `<input>`, slotted in light DOM, which stays the form control (§7, §15.1). Slots: prefix/suffix and the control. Detects autofill where the Phase 2 spec verifies it (§15.3).
- **PasswordInput** — Separate. Custom machine around an author's native `<input type="password">`, slotted in light DOM, which stays the form control (§7, §15.1; Phase 2 spec §10 SD46). Internal `toggle` part (not slot) because it must coordinate the adopted control's `type` toggle.
- **SearchInput** — Separate. Internal `clear` part (not slot) because it must call `CLEAR` on machine.
- **DateInput** — Separate, Phase 2, pre-built on `@zag-js/date-input`: locale-aware editable segments (`role="spinbutton"`), with a time-only mode for the A2UI DateTimeInput (§17.3). No popup. Different from DatePicker (Phase 4). The machine appends its live region to `document.body` by default, so DateInput overrides the machine's live-region effect to create the region in its own shadow root, and its segment announcement to carry consumer text (§6, MANIFESTO Law 5; Phase 2 spec §10 SD39). The override is a probe gate of the Phase 2 spec [INFERENCE: unprobed]; if it does not take effect, DateInput moves the region into its shadow root right after start, and the row goes back to Miguel. An upstream `root` option or opt-out would replace the override.
- **Textarea** — Separate, Custom machine around an author's native `<textarea>`, slotted in light DOM, which stays the form control (§7, §15.1). Auto-resize.

### 13.4 DateInput vs DatePicker

- **DateInput** (Phase 2) — editable spinbutton segments, segment navigation, no popup, `formAssociated`.
- **DatePicker** (Phase 4) — calendar popup via Zag.js. It keeps a trigger slot whose default content is its own popup button, as in Zag's date picker, and takes DateInput in a field slot (Phase 2 research R5 §2.7). A consumer still supplies any trigger through the slot (MANIFESTO principle 3).
- Composition: `<line-date-picker>` holds `<line-date-input>` in its field slot and, unless the consumer slots a trigger, renders its own popup button. The Phase 4 spec names the slots.

### 13.5 Spinner

- Static, no machine. CSS-only. Parts: root. Props: size, speed, label.
- Button's `::part(loading)` is independent — Spinner is composed via slot when needed.

### 13.6 Editable

- Pre-built (`@zag-js/editable`). Click-to-edit inline text.
- Machine: preview → edit → preview (`@zag-js/editable` states). Escape reverts.
- All sub-components are internal parts (not slots) — must coordinate read↔edit transition.
- `formAssociated: true`.

### 13.7 Menubar

- Custom machine coordinating N `@zag-js/menu` instances.
- Tracks `activeMenuIndex`, hover-to-open when sibling open, arrow key nav between triggers.
- Different from NavigationMenu (site nav) — Menubar is desktop-app chrome.
- Family entrypoint.

---

## 14. Browser Defaults Neutralisation

### 14.1 The Problem

Browsers impose default styles, pseudo-classes, and behaviours on native HTML elements. These defaults differ across Chrome (Blink), Safari (WebKit), and Firefox (Gecko).

line://ui must neutralise ALL of these defaults so that every component renders identically across browsers, with zero visual opinion. The consumer or theme controls everything.

### 14.2 Three Layers of Neutralisation

| Layer | What it solves | Who is responsible |
|-------|---------------|-------------------|
| **Shadow DOM isolation** | Document-level styles (body margins, heading sizes, link colours) do NOT leak into components | Automatic — Shadow DOM provides this |
| **Internal CSS reset** | Native elements INSIDE shadow DOM (`<input>`, `<button>`, `<textarea>`) still receive browser defaults. Must be neutralised. | Modular reset sheets, each component imports only what it needs |
| **State reflection** | Native pseudo-classes cover only part of a component's state: `:hover`, `:active` and `:focus` match the host, but `:focus-visible` does not when focus sits inside the shadow root, `:disabled` matches only a form-associated host, and states the machine owns, such as pressed or loading, have no native pseudo-class (§14.8). Those must be replicated via host attributes and `CustomStateSet`. | Zag.js machine + `LineElement` base class |

**Two distinct reset systems** — these serve **different DOM contexts** and must not be confused:

| System | Lives in | DOM context | When applied | Documented in |
|---|---|---|---|---|
| **Shadow-DOM internal resets** | `@websublime/line-core/styles/reset.*.css` (modular, per-element category) | Inside each component's shadow root, on the native elements it renders (`<input>`, `<button>`, etc.) | Automatic via `static styles` on each component | §14.3–§14.7 |
| **Light-DOM consumer reset** | `@websublime/line-tokens/reset` (single file, opt-in subpath) | Outside components — on slotted content (`<h2 slot="title">`, `<p>`), or anywhere in the consumer's light DOM | Manual — consumer `@import`s it once at the top of their app CSS | §14.10 |

The shadow-DOM resets are **internal infrastructure** — components carry them automatically, and a consumer never imports them. The light-DOM reset is an **optional convenience** for consumers who want a baseline on the surrounding page; consumers using their own reset (`normalize.css`, modern resets) skip it. Both apply zero opinion — they neutralise defaults without introducing colour, spacing, or typography.

### 14.3 Modular CSS Reset — Zero Overhead Per Component

**Principle: a component never carries CSS for elements it doesn't render.** A `<line-badge>` has no `<input>` — it must not carry input resets. A `<line-slider>` has no `<textarea>` — it must not carry textarea resets.

The reset system is split into independent CSS files. Each file targets a specific category of native elements. Components import only the modules they need.

**File structure:**

```
packages/line-core/src/styles/
├── reset.common.css       ← ALL components get this (minimal)
├── reset.input.css        ← Components with <input> in shadow DOM
├── reset.button.css       ← Components with <button> in shadow DOM
├── reset.textarea.css     ← A <textarea> in shadow DOM (no Phase 2 component; published)
├── reset.select.css       ← A <select> in a fallback template (§6)
├── reset.range.css        ← An <input type="range"> in a fallback template (§6)
├── reset.progress.css     ← Progress/meter components
├── reset.summary.css      ← Details/summary components
├── reset.fieldset.css     ← The native fieldset/legend that <line-fieldset> wraps
├── reset.table.css        ← Table components
├── reset.scrollbar.css    ← Scroll area components
└── index.ts               ← Exports all modules as CSSStyleSheet objects
```

### 14.4 Reset Module Contents

#### `reset.common.css` — Every component

The minimum shared baseline. Every component declares it; `LineElement` does not inject it (§14.6).

```css
/* Box model */
*, *::before, *::after {
  box-sizing: border-box;
}

/* Focus — removed from all internal elements.
 * The machine or the component drives data-focus-visible on host.
 * Consumer/theme styles focus via ::part() or --line-focus-ring-* */
*:focus {
  outline: none;
}

/* Selection — inherit, don't impose */
::selection {
  background: var(--line-selection-bg, Highlight);
  color: var(--line-selection-color, HighlightText);
}

/* Images/SVGs — block display, constrained */
img, svg {
  display: block;
  max-width: 100%;
}

/* Anchor reset */
a {
  color: inherit;
  text-decoration: none;
}

/* Hidden attribute must always win */
[hidden] {
  display: none !important;
}
```

#### `reset.input.css` — SearchInput, NumberInput, Combobox, Editable, FileUpload, TagInput

```css
input {
  appearance: none;
  -webkit-appearance: none;
  font: inherit;
  color: inherit;
  letter-spacing: inherit;
  word-spacing: inherit;
  background: transparent;
  border: 0;
  border-radius: 0;
  -webkit-border-radius: 0;
  padding: 0;
  margin: 0;
  outline: none;
  width: 100%;
}

/* Number spinner arrows */
input[type="number"]::-webkit-inner-spin-button,
input[type="number"]::-webkit-outer-spin-button {
  -webkit-appearance: none;
  margin: 0;
}
input[type="number"] {
  -moz-appearance: textfield;
}

/* Search cancel button */
input[type="search"]::-webkit-search-cancel-button,
input[type="search"]::-webkit-search-decoration {
  -webkit-appearance: none;
}

/* Date/time picker indicators */
input[type="date"]::-webkit-calendar-picker-indicator,
input[type="time"]::-webkit-calendar-picker-indicator,
input[type="datetime-local"]::-webkit-calendar-picker-indicator {
  display: none;
}

/* Password reveal icon (Edge/Chrome). Since Phase 2 spec §10 SD46 no Phase 2 component renders a password input in a shadow root, so these rules serve no Phase 2 component */
input[type="password"]::-ms-reveal,
input[type="password"]::-webkit-credentials-auto-fill-button {
  display: none;
}

/* File input button */
input[type="file"]::file-selector-button {
  font: inherit;
  color: inherit;
  background: transparent;
  border: 0;
  padding: 0;
  cursor: pointer;
}

/* Placeholder */
::placeholder {
  color: inherit;
  opacity: 0.5;
}

/* Autofill detection via animation trick */
@keyframes line-autofill-start { from { --line-autofill: 1; } }
@keyframes line-autofill-cancel { from { --line-autofill: 1; } }

input:-webkit-autofill {
  animation-name: line-autofill-start;
}
input:not(:-webkit-autofill) {
  animation-name: line-autofill-cancel;
}

/* Autofill background neutralisation */
input:-webkit-autofill,
input:-webkit-autofill:hover,
input:-webkit-autofill:focus {
  -webkit-text-fill-color: inherit;
  -webkit-box-shadow: 0 0 0px 1000px transparent inset;
  transition: background-color 5000s ease-in-out 0s;
}
```

#### `reset.button.css` — Button, IconButton, SplitButton, PasswordInput, NumberInput, Chip, AvatarGroup

```css
button {
  appearance: none;
  -webkit-appearance: none;
  font: inherit;
  color: inherit;
  letter-spacing: inherit;
  background: transparent;
  border: 0;
  border-radius: 0;
  padding: 0;
  margin: 0;
  outline: none;
  cursor: pointer;
  line-height: inherit;
}

button:disabled {
  cursor: not-allowed;
}
```

#### `reset.textarea.css` — a `<textarea>` in a shadow root (no Phase 2 component)

```css
textarea {
  appearance: none;
  -webkit-appearance: none;
  font: inherit;
  color: inherit;
  letter-spacing: inherit;
  word-spacing: inherit;
  background: transparent;
  border: 0;
  border-radius: 0;
  padding: 0;
  margin: 0;
  outline: none;
  resize: none;
  width: 100%;
}

textarea::placeholder {
  color: inherit;
  opacity: 0.5;
}
```

#### `reset.select.css` — a `<select>` in a fallback template

`<line-select>` renders no native `<select>`, and a `<select>` in a shadow root never submits, so its value reaches the form only through the host's `setFormValue` (Phase 2 research R4 §2.1). The sheet serves a fallback template (§6) that renders a `<select>` and forwards its value through `setFormValue`. Whether Select's fallback renders one is left to the component spec (Phase 2 spec §6.C.1 Fallback).

```css
select {
  appearance: none;
  -webkit-appearance: none;
  font: inherit;
  color: inherit;
  background: transparent;
  background-image: none;
  border: 0;
  border-radius: 0;
  padding: 0;
  margin: 0;
  outline: none;
  width: 100%;
}
```

#### `reset.range.css` — an `<input type="range">` in a fallback template

`<line-slider>` renders no range input: Zag's slider keeps a hidden text input for its form wiring only (Phase 2 research R1 §2.3). The sheet serves a fallback template (§6) that renders an `<input type="range">` and forwards its value through `setFormValue`. Whether the Slider fallback renders one is left to the component spec (Phase 2 spec §6.C.1 Fallback).

```css
input[type="range"] {
  appearance: none;
  -webkit-appearance: none;
  background: transparent;
  border: 0;
  padding: 0;
  margin: 0;
  outline: none;
  width: 100%;
}

input[type="range"]::-webkit-slider-thumb {
  -webkit-appearance: none;
}

input[type="range"]::-moz-range-thumb {
  border: 0;
  background: transparent;
}

input[type="range"]::-webkit-slider-runnable-track {
  background: transparent;
}

input[type="range"]::-moz-range-track {
  background: transparent;
}
```

#### `reset.progress.css` — Progress, ProgressRing, Gauge/Meter

```css
progress, meter {
  appearance: none;
  -webkit-appearance: none;
  -moz-appearance: none;
  border: 0;
  background: transparent;
  width: 100%;
}

/* Progress — WebKit */
progress::-webkit-progress-bar { background: transparent; }
progress::-webkit-progress-value { background: transparent; }

/* Progress — Gecko */
progress::-moz-progress-bar { background: transparent; }

/* Meter — WebKit */
meter::-webkit-meter-bar { background: transparent; border: 0; }
meter::-webkit-meter-optimum-value { background: transparent; }
meter::-webkit-meter-suboptimum-value { background: transparent; }
meter::-webkit-meter-even-less-good-value { background: transparent; }

/* Meter — Gecko */
meter::-moz-meter-bar { background: transparent; }
```

#### `reset.summary.css` — Accordion, Collapsible

```css
summary {
  list-style: none;
  cursor: pointer;
}

summary::-webkit-details-marker {
  display: none;
}

summary::marker {
  content: '';
}
```

#### `reset.fieldset.css` — the native fieldset that `<line-fieldset>` wraps

`<line-fieldset>` wraps an authored native `<fieldset>` and its `<legend>` in light DOM (§15.1), where a shadow-root sheet does not reach. The sheet's bare `fieldset` and `legend` selectors reach nothing slotted, so `<line-fieldset>` restates the `fieldset` rule as `::slotted(fieldset)` in its own styles, and a slotted `<legend>` takes consumer CSS (Phase 2 spec §6.C.2 C7; Phase 2 research R9 §6 Q2).

```css
fieldset {
  border: 0;
  padding: 0;
  margin: 0;
  min-width: 0;
}

legend {
  padding: 0;
}
```

#### `reset.table.css` — Table, DataGrid

```css
table {
  border-collapse: collapse;
  border-spacing: 0;
  width: 100%;
}

th, td {
  padding: 0;
  text-align: inherit;
  font-weight: inherit;
}
```

#### `reset.scrollbar.css` — ScrollArea

```css
/* Standard properties (Firefox + Chrome 121+) */
:host {
  scrollbar-width: thin;
  scrollbar-color: transparent transparent;
}

/* WebKit (Chrome < 121, Safari) */
::-webkit-scrollbar {
  width: var(--line-scrollbar-size, 8px);
  height: var(--line-scrollbar-size, 8px);
}

::-webkit-scrollbar-track {
  background: transparent;
}

::-webkit-scrollbar-thumb {
  background: transparent;
  border-radius: var(--line-scrollbar-radius, 4px);
}
```

### 14.5 Build Pipeline — CSS Files to Shared `CSSStyleSheet` Objects

The `.css` files are real, standalone, editable files in the repository. At build time, Vite inlines them as strings. The core package exports them as singleton `CSSStyleSheet` objects.

```typescript
// packages/line-core/src/styles/index.ts
import commonCSS from './reset.common.css?inline';
import inputCSS from './reset.input.css?inline';
import buttonCSS from './reset.button.css?inline';
import textareaCSS from './reset.textarea.css?inline';
import selectCSS from './reset.select.css?inline';
import rangeCSS from './reset.range.css?inline';
import progressCSS from './reset.progress.css?inline';
import summaryCSS from './reset.summary.css?inline';
import fieldsetCSS from './reset.fieldset.css?inline';
import tableCSS from './reset.table.css?inline';
import scrollbarCSS from './reset.scrollbar.css?inline';

function createSheet(css: string): CSSStyleSheet {
  const sheet = new CSSStyleSheet();
  sheet.replaceSync(css);
  return sheet;
}

export const commonReset = createSheet(commonCSS);
export const inputReset = createSheet(inputCSS);
export const buttonReset = createSheet(buttonCSS);
export const textareaReset = createSheet(textareaCSS);
export const selectReset = createSheet(selectCSS);
export const rangeReset = createSheet(rangeCSS);
export const progressReset = createSheet(progressCSS);
export const summaryReset = createSheet(summaryCSS);
export const fieldsetReset = createSheet(fieldsetCSS);
export const tableReset = createSheet(tableCSS);
export const scrollbarReset = createSheet(scrollbarCSS);
```

**How it works at each stage:**

| Stage | What happens |
|-------|-------------|
| **Source** | Real `.css` files in `packages/line-core/src/styles/`. Editable, lintable, reviewable. |
| **Build** | Vite `?inline` reads each CSS file and embeds it as a JavaScript string constant. Tree-shaking removes unused modules. |
| **Runtime** | `createSheet()` runs once per module (singleton). Creates a `CSSStyleSheet` object in memory. |
| **Adoption** | Components declare resets in `static styles`. Lit merges them with component-specific styles into `adoptedStyleSheets`. |
| **Instances** | 1000 `<line-search-input>` instances share the same `inputReset` object by reference. Zero duplication. |

**Browser support for `adoptedStyleSheets`:** Chrome 73+, Firefox 101+, Safari 16.4+. All within line://ui's target (latest 2 stable).

### 14.6 Component Usage

Each component declares exactly which reset modules it needs:

```typescript
// line-search-input.ts — needs common + input resets
import { commonReset, inputReset } from '@websublime/line-core/styles';
import { css } from 'lit';

class LineSearchInput extends FormControl(FormAssociated(LineElement)) {
  static styles = [commonReset, inputReset, css`
    :host { display: inline-flex; }
    /* component-specific styles */
  `];
}
```

```typescript
// line-badge.ts — needs common only (no native form elements)
import { commonReset } from '@websublime/line-core/styles';
import { css } from 'lit';

class LineBadge extends LineElement {
  static styles = [commonReset, css`
    :host { display: inline-flex; }
  `];
}
```

```typescript
// line-accordion.ts — needs common + summary resets
import { commonReset, summaryReset } from '@websublime/line-core/styles';
import { css } from 'lit';

class LineAccordion extends LineElement {
  static styles = [commonReset, summaryReset, css`
    :host { display: block; }
  `];
}
```

```typescript
// line-table.ts — needs common + table resets
import { commonReset, tableReset } from '@websublime/line-core/styles';
import { css } from 'lit';

class LineTable extends LineElement {
  static styles = [commonReset, tableReset, css`
    :host { display: block; }
  `];
}
```

```typescript
// line-slider.ts — common, plus range for a fallback template that renders <input type="range"> (§14.4)
import { commonReset, rangeReset } from '@websublime/line-core/styles';
import { css } from 'lit';

class LineSlider extends FormControl(FormAssociated(LineElement)) {
  static styles = [commonReset, rangeReset, css`
    :host { display: block; }
  `];
}
```

**The `commonReset` is NOT injected automatically by `LineElement`.** Each component explicitly declares it. This keeps the base class clean and makes dependencies visible in the component source. If a future component genuinely needs zero reset (e.g., a wrapper that renders nothing), it can omit it.

### 14.7 Reset Module to Component Mapping

Which modules each component category uses:

| Component | `common` | `input` | `button` | `textarea` | `select` | `range` | `progress` | `summary` | `fieldset` | `table` | `scrollbar` |
|-----------|:--------:|:-------:|:--------:|:----------:|:--------:|:-------:|:----------:|:---------:|:----------:|:-------:|:-----------:|
| Button, IconButton | x | | x | | | | | | | | |
| ButtonGroup | x | | | | | | | | | | |
| SplitButton, PasswordInput (`button` for its `toggle` part; Phase 2 spec §10 SD46) | x | | x | | | | | | | | |
| SearchInput | x | x | | | | | | | | | |
| Input, DateInput | x | | | | | | | | | | |
| NumberInput | x | x | x | | | | | | | | |
| Textarea | x | | | | | | | | | | |
| Select | x | | | | fallback | | | | | | |
| Combobox | x | x | | | | | | | | | |
| Slider, RangeSlider | x | | | | | fallback | | | | | |
| Field | x | | | | | | | | | | |
| Fieldset | x | | | | | | | | wrapped | | |
| Checkbox, Radio, Switch | x | | | | | | | | | | |
| Accordion, Collapsible | x | | | | | | | x | | | |
| Progress, Gauge/Meter | x | | | | | | x | | | | |
| Table, DataGrid | x | | | | | | | | | x | |
| ScrollArea | x | | | | | | | | | | x |
| Chip, AvatarGroup | x | | x | | | | | | | | |
| Badge, Alert, Avatar, Separator, Skeleton, Spinner, Card, Empty State, Presence, all Static | x | | | | | | | | | | |
| Dialog, Sheet, Popover, Tooltip, Toast | x | | | | | | | | | | |
| Editable | x | x | | | | | | | | | |
| FileUpload | x | x | | | | | | | | | |
| TagInput | x | x | | | | | | | | | |
| Rating | x | | | | | | | | | | |

`fallback` marks a sheet that serves only the component's fallback template (§6), when that template renders the native element. `wrapped` marks the native `<fieldset>` that `<line-fieldset>` wraps in light DOM, which the component styles by restating the sheet's `fieldset` rule as `::slotted(fieldset)` (§14.4; Phase 2 spec §6.C.2 C7). No Phase 2 component has a `<textarea>` in its shadow root, so `reset.textarea.css` leaves the mapping and stays published.

### 14.8 State Reflection — Pseudo-Class Equivalents

Some native pseudo-classes match a component host and some do not. On the host, `:hover`, `:active` and `:focus` match as on any element, and `:disabled` matches a disabled form-associated host such as `line-button` but not one that is not form-associated, such as `line-icon-button`. `:focus-visible` does not match the host when the focused element is in its shadow root. Probed for Button and IconButton in chromium, firefox and webkit (`packages/line-components/__tests__/integration/state-styling/state-styling.e2e.ts`). For the states a machine or the component owns, line://ui provides two parallel APIs:

**API 1: Host data attributes** (works everywhere, simple CSS selectors)

```css
line-input[data-focused] { /* focused state */ }
line-input[data-disabled] { /* disabled state */ }
line-input[data-invalid] { /* invalid state */ }
```

**API 2: `CustomStateSet` via `ElementInternals`** (modern, `:state()` pseudo-class)

```css
line-input:state(focused) { /* focused state */ }
line-input:state(disabled) { /* disabled state */ }
line-input:state(invalid) { /* invalid state */ }
```

**Both APIs reflect the same state simultaneously.** `LineElement` attaches `ElementInternals` for every component and keeps it in an ES `#private` field. Subclasses reach it through a Symbol key that `line-core` exports, and the `FormAssociated` mixin reuses it. The key is a plain `Symbol(...)`, not `Symbol.for`. The key's description is `line.internals`, not `internals` or `privateInternals`, and the accessor lives on the prototype, so axe's WCCG lookup does not find it (R8 §2.4; Phase 1 spec §10 SD19 as amended by AM-002 and AM-004, task C23). The base class handles the wiring:

```typescript
// In @websublime/line-core
export const INTERNALS = Symbol('line.internals');

// In LineElement
#internals = this.attachInternals();

protected get [INTERNALS](): ElementInternals {
  return this.#internals;
}

protected reflectState(name: string, active: boolean) {
  // Data attribute (universal); toggleAttribute keeps a kebab-case name such as focus-visible verbatim
  this.toggleAttribute(`data-${name}`, active);

  // CustomStateSet (modern); the guard keeps the data attribute working where internals have no states
  if (active) this.#internals.states?.add(name);
  else this.#internals.states?.delete(name);
}
```

**Complete state mapping:**

| State | Host attribute | CustomStateSet | Replaces native |
|---------------|---------------|---------------|-----------------|
| focused | `data-focused` | `:state(focused)` | `:focus` |
| focus-visible | `data-focus-visible` | `:state(focus-visible)` | `:focus-visible` |
| hovered | `data-hovered` | `:state(hovered)` | `:hover` (Button and IconButton reflect no `hovered`: `:hover` matches their host, see the note below) |
| active | `data-active` | `:state(active)` | `:active` |
| disabled | `data-disabled` | `:state(disabled)` | `:disabled` |
| readonly | `data-readonly` | `:state(readonly)` | `:read-only` |
| required | `data-required` | `:state(required)` | `:required` |
| checked | `data-checked` | `:state(checked)` | `:checked` |
| indeterminate | `data-indeterminate` | `:state(indeterminate)` | `:indeterminate` |
| invalid | `data-invalid` | `:state(invalid)` | `:invalid` (also works natively via `setValidity()`) |
| user-invalid | `data-user-invalid` | `:state(user-invalid)` | `:user-invalid` (on a form-associated host Chromium and WebKit never match it and Firefox matches it from load, so the component sets this state: invalid after a user edit and `focusout`, or after an `invalid` event; Phase 2 spec §10 SD4; Phase 2 research R2 §2.2) |
| valid | not reflected (Phase 2 spec §6.F.1) | not reflected (Phase 2 spec §6.F.1) | `:valid` (works natively via `setValidity()`) |
| empty | `data-empty` | `:state(empty)` | `:placeholder-shown` |
| filled | `data-filled` | `:state(filled)` | -- |
| loading | `data-loading` | `:state(loading)` | -- |
| pressed | `data-pressed` | `:state(pressed)` | -- |
| expanded | `data-expanded` | `:state(expanded)` | `:open` |
| editing | `data-editing` | `:state(editing)` | -- |
| error | `data-error` | `:state(error)` | -- |
| autofill | `data-autofill` | `:state(autofill)` | `:-webkit-autofill` |
| open | `data-open` | `:state(open)` | `:open` |

**Note on `:valid` / `:invalid`:** These two are special — they work natively on form-associated custom elements via `ElementInternals.setValidity()`. We reflect only the invalid state, as a data attribute and CustomStateSet (rule C4; Phase 2 spec §6.F.1), and the native pseudo-classes work for both. A consumer can use EITHER `line-search-input:invalid` OR `line-search-input[data-invalid]` OR `line-search-input:state(invalid)`. On Input, Textarea and PasswordInput, the slotted native control carries `:invalid` (§7; Phase 2 spec §10 SD46).

**Note on `error`:** its meaning is per component. On Field it is a shown validation error, which is the explicit `error` prop or the control invalid after interaction (§9). On Avatar it is an image load failure (spec `0009-avatar.md`). A control's validity is the `invalid` state.

**Note on `:hover`, `:active`, `:focus` and `:disabled`:** these match the host natively, so a consumer styles hover with `line-button:hover::part(root)` and no `data-hovered` exists on Button or IconButton. `:active` follows the browser's own active state; `data-active` follows the machine's press, by pointer or by Enter or Space. `:disabled` matches a form-associated host with `disabled` and a form-associated host inside a disabled light-DOM `fieldset` (Phase 2 research R9 §2.1); `data-disabled` covers every component. `:focus` matches the host while its inner control has focus, but `:focus-visible` does not, so keyboard focus is `data-focus-visible` (§14.9).

**Note on `:state()` browser support:** Chrome 125+, Firefox 126+, Safari 17.4+. Chrome 90–124 support only the older `:--foo` syntax. line://ui's latest-2 browser target (PRD §1.7) lies inside the `:state()` range. The `data-*` attributes provide a universal fallback that works everywhere.

### 14.9 Focus Management

Focus is the most visible cross-browser inconsistency. line://ui standardises it:

**Internal elements:** All `outline: none` via `reset.common.css`. No browser focus ring leaks through.

**Host element:** The machine or the component determines when focus is visible (keyboard vs pointer). `data-focus-visible` is set on the host ONLY for keyboard focus. Each interactive component draws a default ring on `::part(root)` under `[data-focus-visible]` through its `--line-{component}-focus-ring` token, which defaults to `var(--line-focus-ring, 2px solid currentColor)`. The fallback keeps the ring visible when the theme layer is absent, because `--line-focus-ring` resolves through the accent role (WCAG 2.4.7). The theme or consumer restyles it:

```css
/* Theme default — consumes the focus-ring token (resolves through the active accent hue) */
line-input[data-focus-visible]::part(root) {
  outline: var(--line-focus-ring);
  outline-offset: 2px;
}

/* Consumer override */
line-input[data-focus-visible]::part(root) {
  box-shadow: 0 0 0 3px rgba(200, 255, 0, 0.4);
  outline: none;
}
```

**`delegatesFocus`:** For components where the host should be focusable and delegate to the first focusable internal element, set `delegatesFocus: true` on the shadow root:

```typescript
this.attachShadow({ mode: 'open', delegatesFocus: true });
```

Useful for SearchInput and NumberInput — clicking anywhere on the component focuses the internal `<input>`. Input, Textarea and PasswordInput need none, because their native control is slotted in light DOM (§15.1). Supported in Chrome 53+, Firefox 94+, Safari 15+.

### 14.10 Consumer-Side Reset for Slotted Content

`@websublime/line-tokens` exports an optional `reset.css` for consumers who want to neutralise browser defaults on slotted (light-DOM) content. This is NOT applied automatically — consumers opt in by importing it. The reset lives in `line-tokens` (foundation layer L0) because it is a zero-opinion baseline applied **before** any tokens, palettes, or themes — see PRD §9.9 for the export contract.

**Usage:**

```css
@import '@websublime/line-tokens/reset';
/* or: <link rel="stylesheet" href="@websublime/line-tokens/dist/reset.min.css"> */
```

Every reset rule sits inside the cascade layer `line` (`@layer line`, PRD §9.12), and every selector uses `:where()` for zero specificity. A consumer rule outside `@layer` beats the reset at any specificity and in any order. A consumer stylesheet that declares its own layers starts with `@layer line;` or puts `line` first in its order statement, and its layered rules then beat the reset.

**Scope — the reset covers seven categories:**

| # | Category | Target components | What it resets |
|---|----------|-------------------|----------------|
| 1 | Global slotted content | Any element with a `line-*` class | Margin, padding, font inheritance, list-style, media sizing on common HTML elements (`h1`–`h6`, `p`, `ul`, `ol`, `img`, `svg`, etc.) |
| 2 | Field component | `line-field` | Labels, hint/error slots — margin, padding, font inheritance |
| 3 | Form-adjacent components | `line-input`, `line-textarea`, `line-select`, `line-number-input`, `line-combobox`, `line-pin-input` | Labels, hint/error/description slots — margin, padding, font inheritance (Input and Textarea carry no such slots: they slot `prefix`, the author's control and `suffix`, so the rule matches nothing there; Phase 2 spec §6.C.2 C1, C5) |
| 4 | Content containers | `line-card`, `line-dialog`, `line-alert`, `line-drawer`, `line-popover`, `line-tooltip`, `line-callout`, `line-banner` | Headings, paragraphs, lists — margin, padding, list-style |
| 5 | Navigation components | `line-tabs`, `line-breadcrumb`, `line-menu`, `line-pagination`, `line-navigation-menu` | Links, lists — text-decoration, color, margin, padding, list-style |
| 6 | Slotted button resets | `line-dialog`, `line-alert`, `line-drawer`, `line-toolbar`, `line-card` | Bare `<button>` elements — appearance, background, border, cursor |
| 7 | Slotted table resets | `line-card`, `line-dialog`, `line-drawer` | `<table>`, `<th>`, `<td>` — border-collapse, spacing, alignment |

Input, Textarea and PasswordInput slot an author's native `<input>`, `<textarea>` or `<input type="password">` (§15.1; Phase 2 spec §10 SD46). Category 3 does not style that control; the consumer styles it directly, and this reset gains no rule for it (Phase 2 spec §6.C.2 C1).

**Example (field component):**

```css
@layer line {
  :where(line-field) :where(label),
  :where(line-field) :where(span[slot="hint"]),
  :where(line-field) :where(span[slot="error"]) {
    margin: 0;
    padding: 0;
    font: inherit;
  }
}
```

---

## 15. Native Element Requirements Matrix

### 15.1 When to Use Native Elements Inside Shadow DOM

Some components need a native HTML element because certain platform APIs are only available on native elements. Input, Textarea, PasswordInput and Fieldset take that element from the author, slotted in light DOM. The other components below render it inside their shadow DOM.

**Components whose native element is the author's, slotted in light DOM:**

| Component | Slotted element | What it gives |
|-----------|-----------------|---------------|
| Input, PasswordInput | `<input>`; PasswordInput's is `<input type="password">` (Phase 2 spec §10 SD46) | Form participation before upgrade and without JavaScript, native validity, reset, `form=`, fieldset disabling, implicit submission and `<label for>` naming (Phase 2 research R7 §3.2); IME composition, autofill, password managers, selection API (`setSelectionRange`, `selectionStart`), mobile keyboard hints (`inputmode`, `enterkeyhint`), speech-to-text; for PasswordInput, password-manager detection in light DOM and no saved form state for the password while hidden; the reveal returns to `password` on submit, `pagehide` and reset, and release, the host's disconnect and fallback restore the captured `password` (Phase 2 spec §6.C.2 C2 gate; §10 SD48) |
| Textarea | `<textarea>` | The same form participation; IME, selection API, speech-to-text, undo/redo stack |
| Fieldset | `<fieldset>` with its `<legend>` | Disabled propagation to every descendant native control and form-associated element, nesting and the first-legend rule (Phase 2 research R9 §2.10, mechanism C). `<line-fieldset>` reads the fieldset and never writes it. The A2UI surface creates the native fieldset when it renders a `<line-fieldset>` (§17.3) |

MANIFESTO Law 1 covers the zones a component renders. The slotted `<input>`, `<textarea>`, `<fieldset>` and `<legend>` are author elements the component adopts from its slot, so it exposes no `::part()` for them, and consumer CSS styles them directly. The component renders a styled shadow frame around a `<slot>`, reflects state on its host, and reads the control. Under MANIFESTO Law 5 it may set standard properties and call standard methods on the adopted control, such as `value`, `setCustomValidity()`, ARIA reflection properties and the height that auto-resize sets, and it never restructures author DOM (§6).

**Components that REQUIRE a native element in their shadow DOM:**

| Component | Internal element | APIs that require it |
|-----------|-----------------|---------------------|
| PasswordInput | none since Phase 2 spec §10 SD46: its `<input type="password">` is the author's, slotted in light DOM (table above) | — |
| SearchInput | `<input>` | Autofill, IME |
| FileUpload | `<input type="file">` | OS file dialog (no JS API exists to open it) |
| NumberInput | `<input type="text">` with the machine's `inputmode` (§16.2) | Mobile numeric keyboard |

**Components whose Zag machine renders a hidden native input in the shadow DOM:**

| Component | Hidden input | Role |
|-----------|--------------|------|
| Checkbox, Radio, Switch | Zag's visually hidden `<input>` | The focus, keyboard and accessible node. `ElementInternals` carries the form value; the inner input has no form owner in a shadow root and never joins the form (Phase 2 research R1 §2.3) |
| Slider, Select, DateInput | Zag's hidden input | Zag's own form wiring only, which has no form owner in a shadow root. `ElementInternals` carries the form value, and whether the component renders the hidden input at all is the component spec's choice, after a three-engine probe that the machine works without it (Phase 2 spec §6.C.1). DateInput's segments are `<span contenteditable role="spinbutton">` elements, so it needs no native input for IME or navigation (Phase 2 research R5 §2.2) |

**Components that do NOT need a native element:**

Range Slider, Color Picker, Date Picker (calendar UI), Rating, Toggle Group, Combobox (dropdown part), Editable (preview mode), and all non-form components. These use `ElementInternals` for form participation and fully custom rendering for visuals.

### 15.2 Delegation Pattern

When a native element lives inside the shadow DOM, the custom element must delegate certain APIs that only exist on the native element:

```typescript
class LineSearchInput extends FormControl(FormAssociated(LineElement)) {
  get #input(): HTMLInputElement {
    return this.shadowRoot!.querySelector('input')!;
  }

  // Selection API — only available on HTMLInputElement
  select() { this.#input.select(); }
  setSelectionRange(start: number, end: number, direction?: string) {
    this.#input.setSelectionRange(start, end, direction);
  }
  get selectionStart() { return this.#input.selectionStart; }
  set selectionStart(v) { this.#input.selectionStart = v; }
  get selectionEnd() { return this.#input.selectionEnd; }
  set selectionEnd(v) { this.#input.selectionEnd = v; }
  get selectionDirection() { return this.#input.selectionDirection; }
  setRangeText(...args: Parameters<HTMLInputElement['setRangeText']>) {
    this.#input.setRangeText(...args);
  }
}
```

An internal native element is always exposed as `::part(input)` so the consumer can style it:

```css
line-search-input::part(input) {
  caret-color: var(--line-accent-solid); /* role token; resolves through active accent hue */
}
```

### 15.3 Autofill Detection

Browser autofill forces a background colour (typically light yellow) that cannot be prevented via CSS alone. The `reset.input.css` module includes an animation-based detection trick. It was observed in Chromium only (Phase 2 research R2 §2.6). BCD marks Firefox's `:autofill` and `:-webkit-autofill` as matching username and password fields only, and WebKit was not observable; neither Firefox nor WebKit has an automation hook, so a component claims detection only where a gate passes and none claims it in Firefox or WebKit (Phase 2 spec §6.C.1). The sheet lives in a shadow root and does not reach the slotted `<input>` of Input or PasswordInput, so the Phase 2 spec's C1 row states how Input detects autofill: the host reflects `data-autofill` and `:state(autofill)` from the slotted `<input>`'s `:autofill`, under a gate proven per engine (Phase 2 spec §6.C.2 C1). PasswordInput claims no autofill detection in any engine (Phase 2 spec §6.C.2 C2). The trick in the sheet reads as follows.

```css
/* Already in reset.input.css */
@keyframes line-autofill-start { from { --line-autofill: 1; } }
@keyframes line-autofill-cancel { from { --line-autofill: 1; } }
input:-webkit-autofill { animation-name: line-autofill-start; }
input:not(:-webkit-autofill) { animation-name: line-autofill-cancel; }
```

The component listens for the animation and reflects state:

```typescript
this.#input.addEventListener('animationstart', (e) => {
  if (e.animationName === 'line-autofill-start') {
    this.reflectState('autofill', true);
  }
  if (e.animationName === 'line-autofill-cancel') {
    this.reflectState('autofill', false);
  }
});
```

Consumer styles the autofilled state:

```css
line-search-input[data-autofill]::part(root) {
  background: var(--line-warning-2);
}
```

---

## 16. Unsolvable Browser Limitations

Some browser-imposed behaviours have **no CSS or JavaScript workaround**. The reset modules cannot fix them. This section documents every known case and line://ui's strategy for each.

### 16.1 The Core Principle

> When a native element cannot be fully neutralised, **don't use it visually**. Use it as an invisible data channel and render the visible UI entirely with custom markup.

This is the fundamental reason line://ui exists. If browsers let you fully style every native control, headless libraries wouldn't need to exist.

### 16.2 Complete Inventory of Unsolvable Cases

#### Input Date/Time — Picker Icon (Firefox)

| | |
|---|---|
| **Problem** | Firefox renders a calendar icon on `<input type="date">`, `<input type="time">`, and `<input type="datetime-local">`. There is NO pseudo-element to target it. `appearance: none` does NOT remove it. |
| **Affects** | `<line-date-input>`, `<line-time-picker>` — any component using native date/time inputs internally |
| **line://ui strategy** | `<line-date-input>` does NOT use `<input type="date">`. It runs `@zag-js/date-input`, whose editable segments are `<span contenteditable role="spinbutton">` elements, one per date or time part, with segment navigation (Phase 2 research R5 §2.2). No native picker icon exists to leak through. The date machine manages the segment state. |

#### Input Date/Time — Picker Popup Cannot Be Prevented

| | |
|---|---|
| **Problem** | Even with the icon hidden (Chrome/Safari), clicking the native date input may still open the browser's calendar popup. There is no way to prevent this via CSS or `preventDefault()`. |
| **Affects** | Any component using `<input type="date/time/datetime-local/month/week">` |
| **line://ui strategy** | Same as above — editable spinbutton segments with custom segment navigation. The native picker never exists. `<line-date-picker>` renders its own calendar popup via Zag.js, completely independent of the browser. |

#### Input Number — Spinner Arrows (Partial)

| | |
|---|---|
| **Problem** | Chrome/Safari: `::-webkit-inner-spin-button { display: none }` works. Firefox: `appearance: textfield` removes them BUT also changes the input's validation behaviour. There is no way in Firefox to hide the arrows while keeping `type="number"` validation. |
| **Affects** | `<line-number-input>` |
| **line://ui strategy** | Use `<input type="text">` with the `inputmode` the Zag number-input machine sets, and no `pattern="[0-9]*"`, which would reject the locale-formatted display (decimals, negatives, group separators). This gives the mobile numeric keyboard without native spinner arrows in ANY browser. The `FormControl` layer computes the validity (`rangeUnderflow`, `rangeOverflow`, `stepMismatch`, `badInput`), not the native number type, and the Zag.js machine drives stepping (Phase 2 spec §10 SD3). What the machine does to an out-of-range typed value is a Phase 2 spec C14 gate. The form value is the machine-readable `String(valueAsNumber)`, or `""` when the field is empty (Phase 2 spec C14), never the formatted display that the machine's own input submits in light DOM (Phase 2 research R1 §2.8). The Phase 2 spec confirms the `inputmode` in three engines. `::part(increment)` and `::part(decrement)` are parts the component renders, not custom elements. |

#### Select — Dropdown Options List

| | |
|---|---|
| **Problem** | `<option>` elements inside a `<select>` dropdown are rendered by the OS in Firefox 159, where they cannot be styled with CSS. Chromium 159 and WebKit 27.2 style them through customizable select (`appearance: base-select`, `::picker(select)`), which Firefox lacks (Phase 2 research R4 §2.1). `appearance: none` removes the select arrow but does NOT affect the dropdown list. |
| **Affects** | Any component using native `<select>` for the dropdown |
| **line://ui strategy** | `<line-select>` does NOT use a native `<select>` element. It runs `@zag-js/select` with a custom trigger and listbox in all three engines, as the `./select` light-DOM family (§12). The listbox reaches the top layer through the HTML `popover` attribute and is placed with CSS anchor positioning on the implicit anchor (`showPopover({ source: trigger })`), with no positioner part, so Zag's popper writes nothing, and with no Phase 3 component (Phase 2 spec §10 SD14; Phase 2 research R4 §2.3). Options are `<line-select-item>` custom elements. No native `<option>` elements exist. Form value is set via `ElementInternals.setFormValue()`, and the machine's composed `change` never reaches consumers (§17.2 C3): the family is light DOM, so no shadow root stops it, and the family does not render the hidden `<select>` or overrides the machine's `dispatchChangeEvent`, as the Phase 2 spec's C11 gate decides (Phase 2 spec §6.C.2 C11). Zag 1.49.0 has typeahead and no search, so Select adds a search field with combobox semantics (PRD §4.2; Phase 2 research R4 §2.2). |

#### Select — Mobile OS Picker (iOS Flipwheel, Android Spinner)

| | |
|---|---|
| **Problem** | On iOS, a native `<select>` opens the system flipwheel. On Android, it opens a system spinner/dialog. These provide excellent UX for their platform. A custom `<select>` replacement loses this UX entirely. |
| **Affects** | `<line-select>` on mobile |
| **line://ui strategy** | Documented trade-off. `<line-select>` provides consistent cross-platform UI (custom dropdown) and has no light-DOM fallback. A native `<select>` inside `<line-field>` is the no-JavaScript and OS-picker path (MANIFESTO Law 8): the Field reads any control through native events and `validity` (§9). A future `native-mobile` prop is a nice-to-have post-1.0. |

#### File Input — OS Dialog

| | |
|---|---|
| **Problem** | There is NO JavaScript API to open a file dialog programmatically without a native `<input type="file">`. The `showOpenFilePicker()` API exists but is Chrome-only. |
| **Affects** | `<line-file-upload>` |
| **line://ui strategy** | A hidden `<input type="file">` lives inside the shadow DOM. It is invisible (zero dimensions, `opacity: 0`, `position: absolute`). The visible UI is fully custom — drop zone, file list, previews. Clicking the custom trigger calls `.click()` on the hidden native input. |

#### Color Input — OS Color Dialog

| | |
|---|---|
| **Problem** | `<input type="color">` opens the OS-level color picker. This cannot be styled, prevented, or replaced. |
| **Affects** | Would affect any component using native `<input type="color">` |
| **line://ui strategy** | `<line-color-picker>` does NOT use `<input type="color">`. It renders its own spectrum/hue/alpha UI via the Zag.js color-picker machine. Form value is set via `ElementInternals.setFormValue()`. No OS dialog involved. |

#### Autofill — Forced Background Colour

| | |
|---|---|
| **Problem** | When a browser autofills an `<input>`, it forces a background colour that CANNOT be prevented via CSS. `background: transparent !important` is ignored. |
| **Affects** | Any component with `<input>` in shadow DOM |
| **line://ui strategy** | Mitigation, not solution. The `reset.input.css` includes the `transition: background-color 5000s` hack that delays the forced background indefinitely. The animation-based autofill detection (section 15.3) reflects `data-autofill` on the host so consumers can apply their own override styling, where a Phase 2 gate passes; none in Firefox or WebKit (§15.3). This is the best possible workaround — no library has a complete fix. |

#### Password Managers — Shadow DOM Detection

| | |
|---|---|
| **Problem** | Password managers (1Password, Bitwarden, LastPass) look for `<input type="password">` to inject their autofill UI. Some managers detect inputs inside shadow DOM, some don't. |
| **Affects** | `<line-password-input>` |
| **line://ui strategy** | `<line-password-input>` adopts the author's `<input type="password">`, slotted in light DOM, so a manager that scans the document finds it before upgrade, after it and without JavaScript, and the author sets `name` and `autocomplete` on it directly. The engine saves and restores nothing for it while hidden, as for any native password input; the reveal returns to `password` on submit, `pagehide` and reset, and release, the host's disconnect and fallback restore the captured `password` (Phase 2 spec §10 SD46, SD48; §6.C.2 C2 gate). What stays best effort is each manager's own heuristics. |

#### Scrollbar — Firefox Styling Limitations

| | |
|---|---|
| **Problem** | Firefox only supports `scrollbar-width` and `scrollbar-color`. Chrome/Safari support the full `::-webkit-scrollbar-*` family. There is no way to achieve the same level of scrollbar customisation in Firefox as in Chrome. |
| **Affects** | `<line-scroll-area>` |
| **line://ui strategy** | `<line-scroll-area>` uses the Zag.js scroll-area machine which renders its OWN scrollbar overlay. The native scrollbar is hidden. The custom scrollbar is rendered as `::part(scrollbar-thumb)` and `::part(scrollbar-track)`. Consistent across all browsers. |

#### Details/Summary — Animation

| | |
|---|---|
| **Problem** | The native `<details>` element has no built-in animation for open/close. The new `::details-content` pseudo-element (Chrome 131+) is not supported in Firefox or Safari. |
| **Affects** | Would affect any component using native `<details>` for disclosure |
| **line://ui strategy** | `<line-accordion>` and `<line-collapsible>` do NOT use native `<details>`. They use Zag.js accordion/collapsible machines with custom rendering. The `<line-presence>` component handles enter/exit animations. Fully cross-browser. |

#### Textarea — Resize Handle Appearance

| | |
|---|---|
| **Problem** | `resize: none` removes the handle completely. But if you WANT a resize handle with custom styling, there is no standard pseudo-element. Chrome/Safari have `::-webkit-resizer` but Firefox has nothing. |
| **Affects** | `<line-textarea>` |
| **line://ui strategy** | Textarea's `<textarea>` is the author's, slotted in light DOM (§15.1), so native resize is on by default and the consumer's CSS controls it; `reset.textarea.css` sets `resize: none` only on a `<textarea>` in a shadow root. `<line-textarea>` also exposes an `auto-resize` prop, a height-only resize of the component's own that writes only the adopted `<textarea>`'s height while it is adopted (Phase 2 spec §10 SD32). A custom resize handle rendered as `::part(resize-handle)` is a nice-to-have post-1.0. |

### 16.3 Summary — Strategy Per Case

| Problem | Strategy | Native element used? |
|---------|----------|---------------------|
| Date/time picker icon (Firefox) | **Avoid** — editable spinbutton segments (`@zag-js/date-input`) | No native date input |
| Date/time picker popup | **Avoid** — custom calendar/time UI via Zag.js | No native date input |
| Number spinner arrows (Firefox) | **Avoid** — use `<input type="text">` with the machine's `inputmode` | Text input, not number |
| Select dropdown options | **Avoid** — fully custom dropdown in all three engines; Firefox has no customizable select | No native select |
| Mobile OS select picker | **Documented trade-off** — custom dropdown on all platforms; a native `<select>` in `<line-field>` for the OS picker | No native select in `<line-select>` |
| File dialog | **Hidden native** — invisible `<input type="file">`, custom visible UI | Hidden file input |
| Color dialog | **Avoid** — fully custom color picker UI | No native color input |
| Autofill forced background | **Mitigate** — delay hack + detection + state reflection | Native input (unavoidable) |
| Password manager detection | **Best effort** — the author's `<input type="password">`, slotted in light DOM (Phase 2 spec §10 SD46) | Native password input (author's) |
| Scrollbar styling (Firefox) | **Replace** — custom scrollbar overlay, native hidden | Native scrollbar hidden |
| Details animation | **Avoid** — custom disclosure components with Presence | No native details |
| Textarea resize handle | **Consumer** — the slotted `<textarea>` takes the consumer's `resize`; custom auto-resize via prop | Native textarea (author's) |

**Pattern summary:** The dominant strategy is **avoidance** — don't use the native element that causes the problem. Render custom UI powered by Zag.js machines. Use `ElementInternals` for form integration. The native element only appears when there is literally no alternative (file dialog, password manager detection, text input for IME/autofill), and Input, Textarea, PasswordInput and Fieldset take it from the author in light DOM (§15.1).

---

## 17. Agent-Driven UI

An AI agent can compose an interface from line://ui components at runtime. The opt-in package `@websublime/line-genui` (from Phase 1) holds the component descriptors, the catalogs and the A2UI renderer. Components stay protocol-unaware, and no A2UI, AG-UI or MCP import enters `line-components` or `line-core`. Evidence and sources live in `docs/research/00-research-generative-ui.md`; the product view lives in PRD Appendix D.

### 17.1 Layers

```
 agent (LLM + framework)                    host app (consumer)
 ───────────────────────                    ──────────────────────────────────────────────
 A2UI JSONL ──▶ transport, app-owned ──▶    glue: feed messages in, send actions out
                (AG-UI / A2A / MCP / SSE)          │                         ▲
                                                   ▼                         │ line-a2ui-action
                                        ┌────────────────────────────────────────────┐
 @websublime/line-genui                 │ <line-a2ui-surface>        (light DOM)      │
                                        │  @a2ui/web_core: data model, bindings,      │
                                        │  checks, functions, version adapters        │
                                        │  projection: catalog name → line-* tag,     │
                                        │  lazy import(), slots, a11y, URL policy     │
                                        └──────────────────────┬─────────────────────┘
                                        catalog/: Zod descriptors → A2UI catalog JSON,
                                                  frontend-tool JSON Schema
                                                               │ creates elements by tag
 @websublime/line-components            <line-button> <line-input> <line-stack> …   (unchanged)
 @websublime/line-themes                hosts/mcp-apps.css          (CSS-only, MCP Apps views)
 consumer CSS                           ::part(...)   --line-*   data-accent / data-gray
```

- The app owns the transport and the glue.
- `line-genui` depends on `line-core`. `line-components` is a peer loaded lazily through descriptor `load()`; `line-icons` is a peer for the `A2uiIconMap` and `A2uiIconName` types only (`import type`; the shipped `.d.ts` references `@websublime/line-icons/a2ui`), never loaded at run time (Phase 1 spec §10 SD9, AM-008, AM-009). No package depends on `line-genui`.
- Consumer `::part()` and `--line-*` rules style agent-built UI exactly as they style hand-written UI.

### 17.2 Agent contract

Every component spec states these rules in its Agent contract section (PRD §8.1). They are normative from Phase 1 on.

| # | Rule |
|---|------|
| C1 | Every public input is a JSON-serialisable attribute or property (string, number, boolean, string enum, string array, number array). An input that JSON cannot carry either gets a JSON-serialisable alternative or stays out of the descriptor's prop schema, and the spec's Agent contract section records the reason. |
| C2 | Slots are documented with `@slot` and classified as single (`ComponentId`) or multiple (`ChildList`). |
| C3 | Events are documented with `@fires` and a typed `detail`, and every event name carries the `line-` prefix (Law 2, §9). A value-bearing component is one whose descriptor binding map names a value prop. It emits `line-change` with `detail.value` on commit and `line-input` with `detail.value` on live edits. No component dispatches an unprefixed `input` or `change` event. The rule covers every event the component's code dispatches, its machine's included, so a machine event such as `@zag-js/select`'s composed `change` never reaches consumers: it stops at the component's shadow root or, in a light-DOM family such as `./select`, is not dispatched (Phase 2 spec §6.C.2 C11). Trusted `input` and `beforeinput` events that the browser fires on an inner native control cross the shadow boundary and pass; each component spec documents them (Phase 2 research R1 §2.5). |
| C4 | Form-associated components (§7) expose `value` as a property and accept external validity. An attribute or property sets custom validity through the `FormAssociated` mixin's `setValidity` and reflects the invalid state (`data-invalid` and `:state(invalid)`, §14.8). Input, Textarea and PasswordInput expose `value` and accept external validity too (Phase 2 spec §10 SD46). MANIFESTO Law 5 lets them set `value` and call `setCustomValidity()` on their slotted native control (§6); the host forwards its `custom-validity` through `setCustomValidity()` on that control and reflects `data-invalid` and `:state(invalid)` from the control's validity (Phase 2 spec §6.C.2 C1; R7 §7 Q2). The visible message stays in `<line-field>`'s `error` slot, which the renderer fills. |
| C5 | The host accepts `aria-label` and `aria-description`, or a documented label property. The component applies the accessible name to the element that carries the role, which is either the host itself, the inner focusable element (§14.9 `delegatesFocus`), for Input, Textarea and PasswordInput, the author's slotted control (Phase 2 spec §10 SD46) or, in a light-DOM family, the family part that carries the role (Phase 2 spec §6.C.1). For Fieldset, the role element is the author's slotted `<fieldset>`, which the host never writes, so the host forwards no name: the group's name comes from its `<legend>` or an attribute on that `<fieldset>`, and the agent paths apply the node's name and description there through the `nativeControl` naming kind (§17.3; Phase 2 spec §6.C.2 C7). A form control also accepts `ariaLabelledByElements` and `ariaDescribedByElements` on its host and forwards them to that element (§9). |
| C6 | Semantic variants, when a component has them, are reflected attributes with closed enums. A variant may change the defaults of the component's own `--line-{component}-*` tokens on `:host` and adds no other CSS rule. Consumers override those tokens or `::part()` as for any other default. |
| C7 | CEM JSDoc is complete, with `@summary`, `@slot`, `@csspart`, `@cssprop`, `@fires` and `@deprecated`. |
| C8 | Rendering with missing or partial props degrades to an empty or neutral state. |
| C9 | A value-bearing component (C3) or a compound component names exactly one commit event. A value-bearing component uses `line-change` (C3), and so does a compound component that is also value-bearing, such as a radio group or a select. A compound component that is not value-bearing names its own `line-`-prefixed commit event. A compound component holds more than one interactive element and turns interaction among them into one committed result, as tabs, a radio group, a select or a menu do. ButtonGroup is not compound, because its buttons act on their own and commit no shared result. AvatarGroup is not compound, because its expand control and overflow popover commit nothing. The commit event fires on the host once per committed result. It never fires for an interaction that commits nothing, such as a focus move, arrow navigation that only moves focus, hover or the opening of a popup. A WAI-ARIA radio group or a tab list with automatic activation commits on arrow keys, so those arrow keys fire the event. The commit event bubbles, so an ancestor such as a `<form>` can listen for it. C9 does not require `composed`. A host nested inside another component's shadow root leaves that choice to the enclosing component's spec. The descriptor binding map (§17.3) records the event as the commit event, and consumers bind to it, for example as an htmx `hx-trigger`. |

### 17.3 Descriptors and catalogs

- Each component has one protocol-neutral descriptor in `line-genui/src/catalog/`. `line-components` gains no Zod or A2UI dependency.
- A descriptor holds these fields:
  - the catalog name, the tag, and `load()`, which imports the component subpath;
  - the prop schema and the slot map;
  - the native-control map, which names the native element the surface creates in a component's slot when the component's form control is an author's native element, such as Input's `<input>`, PasswordInput's `<input type="password">`, Textarea's `<textarea>` and Fieldset's `<fieldset>` and `<legend>`, the props bound to that element, and the attributes fixed on it, which are only PasswordInput's `type="password"` and at most one `autocomplete` token, written once at creation, before the element is appended, and never bound; the surface applies the Phase 2 surface form rule to it, as to every native control it creates, and for Fieldset it places the node's children inside the native `<fieldset>` after its `<legend>` and writes the node's `accessibility.label` and `accessibility.description` on that `<fieldset>`, not on the host (Phase 2 spec §10 SD17, SD28, SD45, SD46);
  - the binding map (prop → property or attribute, a surface lookup such as Icon `name` → `iconMap` (Phase 1 spec AM-071), a text binding, which writes the prop's string as the host's text content, such as Chip `label` (Phase 1 spec AM-092), or a URL binding, which runs the prop's URL through the surface's URL policy and sets the attribute only to an allowed URL, such as Avatar `src` (Phase 1 spec AM-094); the value prop; the commit event that §17.2 rule C9 names; the live event, `line-input`, for a value-bearing component that emits it (absent for Button, IconButton and Chip, whose press is the commit; Phase 2 spec §6.G.3), on which the surface also writes the value back to the data model, so a bound value updates on each edit as A2UI v0.9.1 and v1.0 require (Phase 2 research R6 §5 item 1));
  - the action map (prop → DOM event);
  - the accessibility requirements and the agent-facing description;
  - an optional tool description, which a descriptor sets when its agent-facing description names props the frontend tool lacks (Phase 1 spec AM-086);
  - the `agentExposed` flag, which defaults to `true`.
- Descriptors are written on the Zod 3 API and reuse the `@a2ui/web_core` common-type schemas (`DynamicString`, `ComponentId`, `ChildList`, `Action` and their siblings) in the catalogs. Only the Zod 3 API composes with those schemas. Each descriptor declares its props once, and its Zod schema per protocol version derives from that declaration on the `@a2ui/web_core/v0_9` or `@a2ui/web_core/v1_0` common types (Phase 2 research R6 §2.5).
- The Custom Elements Manifest enriches descriptions and deprecations. It cannot be the only source, because its types are plain text and it carries no ARIA metadata. Form association appears in it only as the inherited static member `formAssociated`.
- A drift test fails when a descriptor names an attribute, property, slot or event that the `line-components` `custom-elements.json` lacks (Phase 1 spec §10 SD26). An action-map event that the descriptor marks native, such as `click`, is a DOM event the manifest does not list, so the test checks it against a fixed list of DOM event names instead (Phase 1 spec AM-067, AM-070). For a surface-lookup binding, such as Icon `name` → `iconMap`, the test checks the members the entry sets (`library`, `name`, `weight`, `mirror`) and not the surface key (Phase 1 spec AM-072). A text binding names no manifest member, so the test skips it (Phase 1 spec AM-092). A URL binding is checked through the attribute it sets, such as `src` (Phase 1 spec AM-094). A prop the native-control map binds targets the native element, which the manifest does not describe, so the test checks it against a fixed list of that element's attributes and properties (the Phase 2 spec §10 SD45 allowlist; Phase 2 spec §6.G.3).
- A coverage test fails when a `@websublime/line-components` component in the CEM has no descriptor. `<line-a2ui-surface>` lives in `line-genui`, so the test does not cover it.
- Every component keeps a descriptor. A component that makes no sense to an agent carries `agentExposed: false` with a reason, and the emitters leave flagged descriptors out of the catalogs and the frontend-tool schemas.
- The emitters produce the A2UI v0.9.1 catalog JSON for the `line` catalog and the frontend-tool schemas (`{name, description, parameters}`). A tool's `description` is the descriptor's tool description when it has one and its agent-facing description otherwise (Phase 1 spec AM-086). Phase 2 adds the A2UI v1.0 `line` and `basic` catalogs beside v0.9.1 (PRD §7.4). The v1.0 `line` catalog has its own `catalogId`, because a v0.9 and a v1.0 catalog under one id leave v1.0 surfaces on the v0.9 catalog (R6 §2.5).
- line://ui ships two catalogs, versioned independently.
  - The `line` catalog carries the full vocabulary under its own versioned `catalogId`. Any incompatible change gets a new id. `@websublime/line-genui/catalog.json` holds its emitted v0.9.1 JSON, and `@websublime/line-genui/catalog.v1_0.json` the v1.0 `line` catalog under its own id (Phase 2 spec §10 SD24).
  - A2UI v0.9.1 publishes no standalone catalog meta-schema, so the `line` catalog is checked against published artifacts. Its inline form validates against `client_capabilities.json#/$defs/Catalog`, `web_core` reads it back with `Catalog.fromJson`, and its `validationSchema` compiles.
  - The `basic` catalog registers line components under the A2UI basic catalog id `https://a2ui.org/specification/v0_9/catalogs/basic/catalog.json`, so agents that know only the basic catalog render with line://ui. Its JSON Schema is A2UI's own, so line://ui registers implementations under the upstream id and does not re-emit it. The v0.9.1 protocol examples and `@ag-ui/a2ui-middleware` use other ids. The v0.9.1 implementation answers only to the v0_9 id, and the AG-UI recipe server sets `defaultCatalogId` to it (Phase 1 spec §10 SD43). The v1.0 implementation registers under the v1_0 basic catalog id. One session serves both protocol versions and reads the data model per version (R6 §5 item 7).
- Frontend-tool parameters are literal and flat. They carry no `$ref`, `oneOf`, `allOf`, recursion or open maps, and no A2UI common types or dynamic bindings. The emitted tool definitions are accepted by OpenAI and Anthropic in strict mode and by Gemini. Strict mode needs `additionalProperties: false` on every object, and Gemini `parameters` allows neither `additionalProperties` nor `const`. The emitter therefore builds one flat literal model per descriptor and serialises it per provider. Gemini gets `parameters` with `nullable` (Phase 1 spec §10 SD48). The catalogs keep the common types and dynamic bindings, and the flat rule does not cover them.
- Every tool description stays at or under 1024 characters. This is a self-imposed cap that matches OpenAI's observed function-description limit; no provider documents it.

Coverage of the `basic` catalog grows by phase. An unmapped basic type renders an inert placeholder and raises `line-a2ui-error`.

| A2UI basic component | line://ui target | Phase |
|----------------------|------------------|-------|
| Text | Native `<p>`, `<h1>`–`<h5>`, `<small>` by `variant`; `<span>` inside Button (Phase 1 spec §10 SD59). On v1.0, whose Text has no heading variants, a leading `#`–`#####` marker maps to `<h1>`–`<h5>` without a Markdown renderer | 1 |
| Image | Native `<img>` behind the URL policy; `variant: "avatar"` → Avatar | 1 |
| Icon | `<line-icon>`. The surface maps the A2UI icon name through its `iconMap` property, an `A2uiIconMap` that the consumer fills with `a2uiIconMap(set, { library })` from `@websublime/line-icons/a2ui` (Phase 1 spec AM-006, decision D-M; AM-008; shape in §17.4). A2UI also accepts `{ "svgPath": … }`. The surface renders it through the `<line-icon>` `path` property (Phase 1 spec §10 SD33) | 1 |
| Video, AudioPlayer | Native `<video>` and `<audio controls>` | 1 |
| Row, Column, List | `<line-stack>` | 1 |
| Divider | `<line-separator>` | 1 |
| Button | `<line-button>`, disabled while its node's checks fail, as A2UI v0.9.1 and v1.0 require (from Phase 2) | 1 |
| TextField | `<line-input>` with the native `<input>` it slots, `<line-password-input>` with the native `<input type="password">` it slots, `<line-textarea>` with the native `<textarea>` it slots (the surface creates the three native controls), `<line-number-input>` | 2 |
| CheckBox | `<line-checkbox>` | 2 |
| ChoicePicker | `<line-radio-group>`, a `<line-fieldset>` around a native `<fieldset>` that the surface creates, holding `<line-checkbox>` elements, `<line-select>` or `<line-toggle-group>`. A `filterable` single-selection ChoicePicker maps to `<line-select>` with its search | 2 |
| Slider | `<line-slider>` | 2 |
| DateTimeInput | `<line-date-input>`. A time-only DateTimeInput (`enableTime` without `enableDate`) uses DateInput's time-only mode, built on the Zag 1.49.0 `formatter`, whose value carries no date; the value is `HH:MM`, with seconds only at second granularity, beside `YYYY-MM-DD` for a date and `YYYY-MM-DDTHH:MM` for a date-time, in the form value and the data model alike (Phase 2 spec §10 SD25; Phase 2 research R5 §2.6). The A2UI implementation guide asks renderers to use native date and time picker controls; line://ui departs from it on purpose, because native date inputs leak picker icons and popups (§16.2; R5 §5 item 6) | 2 |
| Tabs | `<line-tabs>` | 3 |
| Modal | `<line-dialog>` | 3 |
| ChoicePicker, DateTimeInput refinements | Combobox, Date Picker, Time Picker | 4 |
| Card | `<line-card>` | 5 |
| Video, AudioPlayer refinements | Video Player, Audio Player | 8 |

The surface wraps each of the five Phase 2 form types in `<line-field>`, so C4's error slot exists for each and the Field labels each control, except CheckBox, whose slotted text names it while the Field label slot stays empty, so the name is not announced twice, and a `multipleSelection` × `checkbox` ChoicePicker, whose label goes into the `<legend>` of the native `<fieldset>` the surface creates while the Field label slot stays empty (§9; Phase 2 research R6 §5 item 4, R3 F14; Phase 2 spec §10 SD29).

### 17.4 Renderer

`<line-a2ui-surface>` in `@websublime/line-genui/a2ui` renders A2UI messages with line components. `@a2ui/web_core` keeps the surface model, the data model, bindings, functions and checks; the surface owns the DOM projection.

| Topic | Rule | Reason |
|-------|------|--------|
| Render root | Light DOM | Document `::part()` rules cannot reach elements inside another shadow root (Law 1) |
| Loading | Lazy `import()` through each descriptor's `load()`; no eager `define()` | Custom elements upgrade when their module arrives (Law 6) |
| Composition | The surface creates elements by tag and wires children through slots | Orchestrator pattern (Law 4) |
| Events | `line-a2ui-action` carries the resolved A2UI `action` message; `line-a2ui-error` carries an A2UI `error` message | The app sends both through its transport. AG-UI defines no error channel, so the AG-UI recipe logs an error locally and sends nothing (Phase 1 spec §10 SD65) |
| Errors | A `processMessages` throw rejects its whole message, and a rejected `updateComponents` applies nothing. The surface catches every `web_core` throw. An unknown type reaches the surface as a resolver error, and the surface renders an inert placeholder for that node. A missing child stays hidden until it arrives and raises no error. The surface passes `RELAXED_VALIDATION`, so a cycle rejects its message (Phase 1 spec §10 SD52, SD54) | Law 9 |
| Theme | Agent theme hints are ignored by default | The host owns styling |
| Text | Plain text by default; Markdown only through an opt-in sanitising renderer. A v1.0 heading marker maps to a heading without one (§17.3) | Agent strings are untrusted |
| URLs | A URL policy hook with the default allowlist `https:`, `http:`, `mailto:`, `tel:`; `requiresUserActivation` is honoured | Upstream does not check media URLs |
| Limits | Configurable maximum node count, depth and data-model size | Hostile or runaway agents |
| Accessibility | One live region per surface; `aria-busy` during batches; required names validated. The live region announces the value of the `live-update-text` attribute (default "Content updated.") once per batch that changed the DOM, and the value of `live-error-text` (default "Some content could not be shown.") on error, so the consumer localises both (MANIFESTO Out of Scope; Phase 1 spec AM-013). The surface never moves focus to another component. Its reconciler keeps focus across reorders. On a reparent the surface uses `moveBefore()` where the browser has it, and otherwise returns focus to the same `instanceId` at the end of the batch | Law 3 |
| Icons | The consumer sets the `iconMap` property to the result of `a2uiIconMap(set, { library })` from `@websublime/line-icons/a2ui`, where `set` is `'lucide'` or `'phosphor'` and `library` is the key the consumer registered that set under. The result has the type `A2uiIconMap = Readonly<Record<A2uiIconName, A2uiIconEntry>>`, with `A2uiIconEntry = { library: string; name: string; weight?: string; mirror: boolean }`, keyed by A2UI name; the helper copies `library` into each entry and returns a null-prototype frozen object. `A2uiIconName` is the union of the 59 A2UI v0.9.1 `Icon.name` enum values, kept in `packages/line-icons/src/a2ui/` and exported from `./a2ui` beside `A2uiIconEntry`, `A2uiIconMap` and `a2uiIconMap` (R10 §2.1, P2; R1 §2.6; Phase 1 spec AM-010). `line-genui` imports these types with `import type` only, so `./a2ui` has no runtime import of `line-icons`. For an A2UI `Icon.name`, literal or bound, the surface looks the name up with `Object.hasOwn` and renders `<line-icon>` with `library`, `name`, `weight` and `mirror` from the map entry. With `iconMap` unset, or a name absent from it (a bound `constructor` included), the node stays neutral and the surface raises `line-a2ui-error`. Setting or replacing `iconMap` projects every Icon node of the surface again. A resolver rejection (a 404, CORS, CSP, a missing `base`, an unset registry) leaves `<line-icon>` neutral and raises no surface error (Phase 1 spec AM-006, decision D-M; AM-008) | The surface sees the map but not the resolver |

The surface projects directly on the `web_core` models and binder (`NodeResolver`). Miguel chose this technique on 2026-10-19 from the R2 evidence, over light-DOM adapter elements rendered through `renderA2uiNode`. The surface keeps its own reconciliation, keyed by `instanceId` and preserving focus, and its own effect lifecycle. It is not built on Lit: no `line-genui` module imports `lit` or the `@experimental` `A2uiLitElement`. The `@a2ui/web_core/v0_9` and `@a2ui/web_core/v1_0` barrels, the only public paths to the common types the descriptors reuse, load `lit-html` and `lit-element` when they run unbundled, and a bundler drops both, because `@a2ui/web_core` declares `sideEffects: false` (Phase 1 spec AM-065) [INFERENCE: unprobed for v1_0; the Phase 2 spec G2 acceptance re-runs AM-065's probes on `./v1_0`]. The surface extends `HTMLElement`, not `LineElement`, and imports no `line-core` module that loads `lit` at run time (Phase 1 spec AM-012, AM-014). Unknown types reach it from the resolver, and so do cycles when no `validationConfig` is set.

The "Lit owns DOM" clause of Law 5 governs `line-components` components. The surface is a light-DOM orchestrator in `line-genui`, its reconciler is its rendering cycle, and no other code mutates its DOM except the documented Law 5 writes of the components it renders (Phase 2 spec §7.7). The surface still keeps no styles in TypeScript and no business logic in render (Phase 1 spec §6.G.4, AM-002, AM-004).

Importing `@websublime/line-genui/catalog` defines no element. Importing `@websublime/line-genui/a2ui` defines only `line-a2ui-surface`.

### 17.5 Transports

The app owns the transport. line://ui documents transports as Storybook recipes and ships no transport code. Phase 1 ships recipes for AG-UI, A2A, MCP and SSE and none for WebSocket or `fetch`-stream JSONL (PRD §7.3 item 8; Phase 1 spec AM-012).

| Transport | Inbound | Outbound |
|-----------|---------|----------|
| AG-UI 1.0, `@ag-ui/a2ui-middleware` convention | `ACTIVITY_SNAPSHOT` with `activityType: "a2ui-surface"` and `content.a2ui_operations` | `forwardedProps.a2uiAction` on the next run |
| A2A | DataPart with `mimeType: application/a2ui+json` in the part `metadata`. The A2UI v0.9.1 extension spec requires `data` to be an array of messages. The v0.9.1 protocol text and both reference implementations send one message per part, and the Python implementation still sends `application/json+a2ui` for v0.8 and v0.9. The recipe accepts an array or a single message per DataPart and both MIME types, and targets A2A v1.0 with `@a2a-js/sdk` 1.3.0 (Phase 1 spec §10 SD66) | DataPart with `[action]` or `[error]`; capabilities in message metadata |
| MCP | Tool result `EmbeddedResource` with `application/a2ui+json` | `tools/call` of `a2ui_action` or `a2ui_error` |
| SSE | One message per SSE event | POST |
| WebSocket, `fetch` streams | JSONL | POST |

Recipes pin the middleware version, as the documented server convention or in a mock producer that mirrors its output, because the middleware does not run fully in a browser.

### 17.6 MCP Apps

- line://ui works unchanged inside an MCP Apps View, which is one HTML document in a sandboxed iframe, when the lazy component chunks are inlined into the View or load from a CDN origin that the View declares. The docs show `vite-plugin-singlefile` first and a CDN listed in `resourceDomains` as the alternative (Phase 1 spec §10 SD68).
- `@websublime/line-themes/hosts/mcp-apps.css` is a CSS-only bridge. It maps the standard MCP host colour, font and border-radius variables on the reference list (Phase 1 spec §6.G.6) onto line theme aliases or `line-tokens` primitives, so `line-themes` gains no runtime (Law 10).
- The app applies `hostContext.styles.variables` and `hostContext.theme` with the ext-apps SDK (`applyHostStyleVariables`, `applyDocumentTheme`). The theme call sets `color-scheme` for `light-dark()`.
- The bridge sets a `line-tokens` primitive with a `body`-scoped `var(--host, inherit)` and copies no literal, because a primitive cannot fall back to itself (Phase 1 spec §10 SD17).
- One shipped `line-tokens` rule reads, on `html`, a primitive the bridge sets: `:where(html) { --line-focus-ring: … }` (`packages/line-tokens/src/focus-ring.css:19`). The bridge redeclares `--line-focus-ring` on `body` with the same composition, names only, so the composed ring follows the host ring colour (Phase 1 spec §6.G.6, AM-004, AM-005).

### 17.7 Stability

- The agent contract (§17.2), the descriptor API and both catalogs follow the PRD §7.1 breaking-changes policy.
- The A2UI renderer (`@websublime/line-genui/a2ui`) ships as a preview. It may change in any minor release and sits outside the PRD §7.1 policy until it targets a final A2UI v1.0.
- `@websublime/line-icons/a2ui` follows the same preview status until `line-genui/a2ui` targets the final A2UI v1.0, because its `A2uiIconName`, `A2uiIconEntry` and `A2uiIconMap` types and its `a2uiIconMap` helper feed the preview property `iconMap` (Phase 1 spec AM-008, AM-011).
- `line-genui` pins `@a2ui/web_core` exactly, because upstream ships breaking changes in minor versions.

### 17.8 Deferred and rejected

| Item | Decision | Trigger to revisit |
|------|----------|--------------------|
| WebMCP for form-associated elements | Defer | WebMCP spec issue #94 resolved and a second engine signals support |
| MCP Apps host element (`<line-mcp-app-frame>`) | Defer | line://ui targets chat hosts; needs a sandbox-proxy origin and a security review |
| Server-side A2UI → `<line-*>` HTML | Defer | A later phase spec takes it up; the Phase 1 spec lists it as a non-goal (Phase 1 spec §2). The HTMX spike (H1) reported on 2026-10-12 and informs this item without deciding it (`docs/retrospective/00-phase-00-retro.md`). |
| Model-authored `<line-*>` markup | Reject | The Sanitizer API reaches Baseline and an allowlist story exists |
| json-render and OpenUI renderers | Out of scope | Upstream ships a web-components renderer |
| Headless chat primitives | Separate catalogue question | A product decision |
| Dev-time AI (Storybook 11 MCP, llms.txt from the CEM) | Schedule with Storybook 11 | Storybook 11 stable |

### 17.9 Phase 1 spec answers

- `LineElement` keeps the internals in an ES `#private` field, and subclasses reach them through a Symbol key that `line-core` exports (Phase 1 spec §10 SD19 as amended by AM-002).
- A session advertises the basic catalog id only when the consumer opts in, until basic coverage is complete (Phase 1 spec §10 SD44).
- Portal, Presence and Visually Hidden carry `agentExposed: false`, each with a recorded reason (Phase 1 spec §10 SD38).
- The `mcp-apps.css` reference list is the role-matched subset under a written rule, and every excluded key is listed with its reason (Phase 1 spec §10 SD62, §6.G.6).
