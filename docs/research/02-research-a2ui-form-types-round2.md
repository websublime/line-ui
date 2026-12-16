# Research: `@a2ui/web_core` 0.17.0 and 0.18.0 for `line-genui` (R6 round 2)

**Row:** `02-G1` (Phase 2 spec §6.G.1, §11.2 item 2; Phase 1 spec §10 SD6; `docs/context/02-g1.md`)
**Date:** 2026-12-16
**Repo sources:** `docs/context/02-g1.md`; `docs/PROCESS.md` §1; `docs/research/02-research-a2ui-form-types.md` (R6) §2.6, §3, §4 item 12; `docs/research/01-research-a2ui-web-core.md` (R1) §2.4.2, §3; `docs/research/01-research-projection-technique.md` (R2) §3 and `docs/research/assets/01-r2/`; `docs/specs/02-spec-essential-forms.md` §6.G.1–§6.G.3, §6.G.8, §10 SD21, §11.2 item 2; `docs/specs/01-spec-core-primitives.md` §10 SD6 and the lines §11.2 item 2 lists; `docs/ARCHITECTURE.md` §17.3, §17.4; `packages/line-genui/src/**`, `packages/line-genui/__tests__/**`. Repo locators hold at `350e0678` on `feat/02-g1-web-core-0-18-0`.
**Upstream sources:** `@a2ui/web_core` 0.14.0, 0.16.1, 0.17.0 and 0.18.0 from `npm pack` on 2026-12-16, sha256 below. `file:line` locators without a version prefix are in the 0.18.0 tarball (`package/…`). The A2UI repository at `cbaa5ee` (the R1 and R2 schema commit) and at `36725ee` (the R6 commit) for the published catalogs and protocol texts.

| Tarball | sha256 |
|---|---|
| `a2ui-web_core-0.14.0.tgz` | `8a3eaed1804022d3e180fc9c0ab35becb93623eaf07535ecd340bfa8a91ea3eb` (equals R6 §7) |
| `a2ui-web_core-0.16.1.tgz` | `545b76606daf8cb1698983e73366fb13d6df68e34c9e5e4a157634b066817dd4` (equals R6 §7) |
| `a2ui-web_core-0.17.0.tgz` | `d9d8e174a9280f19cf94c80931e1a8611e649a00d92b8f411acc55f9f7f24f33` |
| `a2ui-web_core-0.18.0.tgz` | `3e4da5cd9d609f001c46b04340a8ff9f0a9e9708e464b8d6d1e9c0d703ade027` |

**Toolchain:** Bun 1.4.5 (`.bun-version`), downloaded to `/tmp/g1-probes/tool/`, because the R6 baseline binaries under `/tmp/bun145` and `/tmp/node-v22.23.5-darwin-arm64` no longer exist. Node 26.14.0 and npm 11.21.3 (nvm) run only `npm pack` and `npm view`. Playwright 1.65.1 with Chromium 159.0.8154.6, Firefox 159.0 and WebKit 27.2, Vite 8.3.8, axe-core 4.14.1. macOS 27.2.1 (arm64). Linux WebKit did not run, because no R1 or R2 probe used it.
**Status:** Evidence. Research carries no rules (`docs/PROCESS.md` §1). Recommendations are marked "(recommended)"; every decision is an open question in §6. Findings that contradict a live document are flagged in §5 and left unresolved.

> **TL;DR**
>
> - **0.17.0 and 0.18.0 break no further unit test.** A real pin edit to 0.17.0 or 0.18.0 fails the same 18 of 571 `line-genui` tests as 0.16.1, with byte-identical failure output apart from the pin value. They are R6's three classes plus the pin assertion. `tsc --noEmit` exits 0 on every version (P1).
> - **No single-report path among the three named is clean.** Keeping only the `catch` (a) silences unknown component types and expression errors, which `web_core` reports outside `processMessages`. Keeping only `surface.onError` (b) silences errors on surfaces that do not exist, such as a `createSurface` naming an unknown catalog. `reportErrorsOnly` (c) stops the throw, so the session counts every rejected message as applied, and it still double-reports unless the subscription goes too. One subscription to the processor's group-level `onError` (0.15.0), with a silent `catch`, lost nothing and gave one report for nine of the ten kinds probed. The tenth, an expression error while a node first resolves, is reported twice by `web_core` itself on every version (P2, P3, P4).
> - **Every path except (a) changes the codes consumers see.** The reported copy and the `errorHandler` message carry the wire code. `toA2uiError` turns `VALIDATION_FAILED` into `UNKNOWN_ERROR` (`packages/line-genui/src/a2ui/errors.ts:61`), and recursion and catalog errors arrive as `RECURSION_LIMIT_EXCEEDED` and `CATALOG_NOT_FOUND` (P2).
> - **Two breaks R6 did not find hit `limits.ts`.** On 0.18.0 a v0.9 `updateDataModel` keeps an explicit `null`, while the limit check still deletes it, so a data model can grow past `max-data-model-size` with no `LIMIT_EXCEEDED`. Since 0.16.0 the limit walk still routes a v0.9 component by its own `catalogId`, so it can reject with `LIMIT_EXCEEDED` a message `web_core` would render as one placeholder (P9).
> - **The data model reads per version as R6 found.** `getRendererDataModel(version)` works on 0.18.0, groups `v0.9` with `v0.9.1`, and echoes its argument verbatim as `version`. The no-argument call throws on any mix (P5).
> - **The Phase 1 SD6 re-run mostly held.** The registry and export facts moved (R1 P1–P3). R1 P6, P7 (three of 39 rows), P9 (one case), P12 and P13 changed, and so did R2's weights, throw-path report counts and `a-shadow` control. The VoiceOver pass was not re-run, because it is manual. Slots, layout, accessibility tree, `::part()` reach under (b), axe, focus and the live region matched the 0.14.0 control exactly (P12, P13).
> - **The surface entry grows 2,005 B gzipped over 0.16.1** (+9,998 B, +7.2 %, over 0.14.0) by R6's P8 method. R2's Vite spike, which imports the `@a2ui/web_core/v0_9` barrel, grows 23,747 B gzipped on its initial load (P8, P13).

---

## 1. Questions

Ledger row `02-G1` moves the exact pin of `@a2ui/web_core` to 0.18.0, and a spec AM restates Phase 2 spec §6.G.1 for it (`docs/context/02-g1.md`). The questions come from that row's assignment.

- **Q1** What do `bun test packages/line-genui` and `tsc --noEmit` give after a real pin edit to 0.17.0 and to 0.18.0, and which R6 class does each failure belong to?
- **Q2** Which of three single-report paths gives one `line-a2ui-error` per rejection on 0.18.0, with which code, and what does each lose? What would `unifiedOutbound` change?
- **Q3** What does `getRendererDataModel` return for `v0.9`, `v0.9.1` and `1.0` surfaces in one processor, and which shapes can `Session.dataModel()` take?
- **Q4** Where is `V09_SPEC_FUNCTIONS` on 0.18.0, and how large is `BASIC_FUNCTIONS`?
- **Q5** Does the 0.17.0 batch-depth rejection interact with the session's one-level unwrapping or with `limits.ts`?
- **Q6** Which 0.18.0 breaks reach `line-genui`, and does any other entry from 0.16.1 to 0.18.0 touch code it imports?
- **Q7** How do the v1.0 `line` catalog, its `toJson()`, `Catalog.fromJson()` and the inline projection behave on 0.16.1 and 0.18.0? Does `@a2ui/web_core/v1_0` still pull Lit, and what does `@a2ui/web_core/universal/host` offer?
- **Q8** What does R6's P8 bundle measure give for 0.14.0, 0.16.1 and 0.18.0?
- **Q9** Do the R1 §2.4.2 and §3 probes and the R2 §3 probes hold on 0.18.0?
- **Q10** Do the 0.16.1 locators of the Phase 2 spec and the 0.14.0 behaviour lines of Phase 1 spec §11.2 item 2 hold on 0.18.0?

## 2. Findings

### 2.1 Q1: the unit suite on each version

**Releases.** 0.17.0 was published 2026-12-01 22:21 UTC and 0.18.0 on 2026-12-12 00:24 UTC; `latest` is 0.18.0 (`npm view`, 2026-12-16). Both declare `lit ^3.3.3`, `zod ^3.25.76`, `@lit/context`, `@preact/signals-core`, `validate-color` and `zod-to-json-schema`, and no peers. The exports map gains `./universal/host` in 0.18.0, for 27 subpaths (P12).

P1 edited `packages/line-genui/package.json` to each version in its own clone, ran `bun install`, built every package and ran the suite and `tsc`. The install drops `redos-detector` and `jsesc` from `bun.lock`.

| `web_core` | Pass | Fail | `tsc --noEmit` | Source |
|---|---|---|---|---|
| 0.14.0 (pin) | 571 | 0 | exit 0 | P1; R6 P2 gave the same |
| 0.16.1, package swap | 554 | 17 | exit 0 | R6 P2 |
| 0.16.1, pin edit | 553 | 18 | exit 0 | P1; R6 §2.6 (row 01-Z21 review) gave the same |
| 0.17.0, pin edit | 553 | 18 | exit 0 | P1 |
| 0.18.0, pin edit | 553 | 18 | exit 0 | P1 |

- **The failing set is the same on all three versions.** The 18 test names are identical on 0.16.1, 0.17.0 and 0.18.0. The failure output is byte-identical apart from the clone path and the received pin value (P1).
- **Every failure falls in an R6 class.** No 0.17.0 or 0.18.0 change adds a failure.

| Class (R6 §2.6) | Tests | Cause on 0.18.0 | Upstream locator |
|---|---|---|---|
| 1. Double report | 14: eight strict-schema tests (AspectRatio, Spinner, Button, Alert, Chip, Badge, Avatar, AvatarGroup), four session tests, two message-shape tests | `processMessages` reports the error, then rethrows it | `src/processing/message-processor.js:416-420`, `:505-522`; `CHANGELOG.md:103` (0.15.0) |
| 2. No per-component `catalogId` on v0.9 | 2 Alert tests | `componentCatalogId` returns `undefined` below 1.0, so the basic Text children become `UNKNOWN_COMPONENT_TYPE` | `src/processing/message-processor.js:1034-1036` |
| 3. Nested `openUrl` rejected | 1 | "Expected returnType 'string', received 'void'" at validation | `src/validation/payload-validator.js:622`; `CHANGELOG.md:32` (0.16.0) |
| Pin assertion | 1 | `packages/line-genui/__tests__/a2ui-session.test.ts:54-58` expects 0.14.0 | — |

### 2.2 Q2: one report per rejection

**How 0.18.0 routes an error.** `handleProcessingError` maps the error to a wire message and dispatches it to the surface's `onError` when the surface exists, or to the processor's group-level `onError` when it does not. It then calls `errorHandler` and, under `unifiedOutbound`, the `outboundListener` (`src/processing/message-processor.js:505-532`). `processMessages` rethrows unless `reportErrorsOnly` is set (`:416-420`). The group model re-emits every surface error on its own `onError` (`src/state/surface-group-model.js:66-67`). Errors raised while nodes resolve, such as unknown types and expression errors, reach only the surface's `onError`.

**What the reported copy carries.** The copy holds the wire code from `mapErrorToRendererMessage` (`src/processing/message-error-mapper.js:148-169`).

- Validation errors become `VALIDATION_FAILED` with an RFC 6901 `path`, such as `/components/0/variant`.
- Recursion errors become `RECURSION_LIMIT_EXCEEDED`, and catalog errors become `CATALOG_NOT_FOUND`.
- Integrity and data errors keep `INTEGRITY_ERROR` and `DATA_ERROR`.
- Every wire message P3 captured validates against `client_to_server.json` (v0.9.1), `VALIDATION_FAILED` included (P3).

> **Erratum (2026-12-16, row 02-G1).** The `onError` payload carries no `path`. `handleProcessingError` builds it
> from the wire message's `code`, `message` and `surfaceId` and the error's `details`
> (`src/processing/message-processor.js:505-520`). `mapErrorToRendererMessage` puts `path` only in the wire message
> (`src/processing/message-error-mapper.js:213-229`), which reaches the `errorHandler` and, under `unifiedOutbound`,
> the `outboundListener`. P3's log shows `path` in those copies and none in the `surface.onError` copies
> (`/tmp/g1-probes/logs/p3-raw.json`). The `VALIDATION_FAILED` `path` in the first bullet above therefore holds for the
> wire message, not for the `onError` copy, and path (b′) alone does not deliver it. Miguel's refinement of Phase 2
> spec AM-001 on 2026-12-16 pairs the `errorHandler` with the `onError` subscription for that reason.

**The paths P2 measured.** P2 patched `session.ts` in a scratch clone so one switch picks the path. Each case mounted a fresh surface and counted the `line-a2ui-error`s the session emitted.

| Label | `catch` in `#apply` (`session.ts:241-244`) | Error subscription | Processor options |
|---|---|---|---|
| today | emits | `surface.onError` per surface (`session.ts:191`) | `RELAXED_VALIDATION` |
| (a) | emits | none | same |
| (b) | silent, still returns `false` | `surface.onError` per surface | same |
| (c) | emits, never reached | `surface.onError` per surface | `reportErrorsOnly`, `errorHandler` emitting `toA2uiError(msg.error, …)` |
| (c′) | emits, never reached | none | as (c) |
| (b′) | silent, still returns `false` | one `MessageProcessor.model.onError` subscription | `RELAXED_VALIDATION` |

(b′) is not one of the three paths Miguel named. P2 added it because the group-level `onError` exists since 0.15.0 (`CHANGELOG.md:103`) and catches what (b) loses.

**Result.** Each cell gives the number of `line-a2ui-error`s for one rejection and the code that reaches the consumer after `toA2uiError`.

| Kind (P2 case) | 0.14.0 today | 0.18.0 today | (a) | (b) | (c) | (c′) | (b′) |
|---|---|---|---|---|---|---|---|
| Validation (Button `variant: "huge"`) | 1 `VALIDATION_ERROR` | 2: `UNKNOWN_ERROR`, `VALIDATION_ERROR` | 1 `VALIDATION_ERROR` | 1 `UNKNOWN_ERROR` | 2 `UNKNOWN_ERROR` | 1 `UNKNOWN_ERROR` | 1 `UNKNOWN_ERROR` |
| Recursion (self-cycle) | 1 `RECURSION_ERROR` | 2: `RECURSION_LIMIT_EXCEEDED`, `RECURSION_ERROR` | 1 `RECURSION_ERROR` | 1 `RECURSION_LIMIT_EXCEEDED` | 2 `RECURSION_LIMIT_EXCEEDED` | 1 `RECURSION_LIMIT_EXCEEDED` | 1 `RECURSION_LIMIT_EXCEEDED` |
| Recursion (data 60 deep) | 1 `RECURSION_ERROR` | 2, as above | 1 `RECURSION_ERROR` | 1 `RECURSION_LIMIT_EXCEEDED` | 2 | 1 | 1 |
| Integrity (duplicate `createSurface`) | 1 `INTEGRITY_ERROR` | 2 `INTEGRITY_ERROR` | 1 | 1 | 2 | 1 | 1 |
| Integrity (`updateDataModel` on an unknown surface) | 1 on that surface | 1 on that surface | 1 | **0** | 1 | 1 | 1 |
| Unknown component type | 1 `UNKNOWN_COMPONENT_TYPE` | 1 | **0** | 1 | 1 | **0** | 1 |
| Catalog not found (`createSurface`) | 1 `CATALOG_ERROR` | 1 `CATALOG_ERROR` | 1 `CATALOG_ERROR` | **0** | 1 `CATALOG_NOT_FOUND` | 1 `CATALOG_NOT_FOUND` | 1 `CATALOG_NOT_FOUND` |
| Expression error while the node first resolves (unknown function) | 2 `EXPRESSION_ERROR` | 2 | **0** | 2 | 2 | **0** | 2 |
| Function error after a data update | 1 `EXPRESSION_ERROR` | 1 | **0** | 1 | 1 | **0** | 1 |
| Function error at click (action context) | 1 `EXPRESSION_ERROR` | 1 | **0** | 1 | 1 | **0** | 1 |
| `process()` count for a rejected message | 0 | 0 | 0 | 0 | **1** | **1** | 0 |

- **(a) loses every error raised outside `processMessages`.** Unknown types, expression errors and click-time function errors never reach the consumer. Phase 1 requires `line-a2ui-error` for an unmapped type (`docs/specs/01-spec-core-primitives.md:1387`; `docs/ARCHITECTURE.md:1669`). (a) keeps the 0.14.0 codes.
- **(b) loses every processing error whose surface does not exist.** A `createSurface` with an unknown catalog and any message to an unknown surface go to the group-level `onError`, which (b) does not hear (`src/processing/message-processor.js:516-521`). The codes change to wire codes.
- **(c) stops the throw, so `#apply` returns `true` for every rejected message.** `Session.process()` then overcounts (`session.ts:209-227`). With the subscription kept, every surface-bound rejection is still reported twice, once through `onError` and once through `errorHandler`. (c′) removes the double but loses the same errors as (a). `errorHandler` receives the wire message, so (c) and (c′) see `CATALOG_NOT_FOUND` where (a) sees `CATALOG_ERROR`.
- **(b′) loses nothing P2 measured.** It reports every processing rejection and every post-apply error once, keeps the applied count, and carries the wire codes. Only the resolution-time expression error comes twice, as on every path that hears it.
- **The resolution-time double is upstream and older than 0.15.0.** One `NodeResolver` on a bare `MessageProcessor` reports an unknown function twice on 0.14.0 and on 0.18.0 (P4). Every path that keeps a surface or group subscription inherits it. A rejected message is never involved, so §6.G.1's "each rejected message" criterion does not cover it (§5 item 4).
- **`unifiedOutbound` adds a channel and removes none.** It needs an `outboundListener`, or the constructor throws (`src/processing/message-processor.js:73-75`). The listener then receives each processing error as a wire `error` envelope, no-surface errors included, and each action as an `action` envelope (`:530-532`, `:548-557`; P3). `processMessages` still throws, `surface.onError` still fires, and `actionHandler` and `errorHandler` stay active (`CHANGELOG.md:33`). Errors raised while nodes resolve do not reach the listener, because `invokeOutboundListener` runs only from `handleProcessingError` and `forwardAction` [INFERENCE: read from source; P3 sent only processing errors].
- **`processMessagesWithErrors` is a fourth entry point.** It returns the wire errors of a batch and dispatches each to `onError` without throwing (`src/processing/message-processor.js:433-463`) [INFERENCE: read from source; not probed].

### 2.3 Q3: the data model per protocol version

P5 created three `sendDataModel` surfaces in one processor, `a` with `v0.9`, `b` with `v0.9.1` and `c` with `1.0` (the v1.0 basic catalog), and wrote `/x` on each. 0.16.1 and 0.18.0 gave identical output.

| Call | Result on 0.18.0 |
|---|---|
| `getRendererDataModel()` | Throws `A2uiValidationError` "Multiple protocol versions detected among active surfaces: 1.0, v0.9, v0.9.1" (`src/processing/message-processor.js:328`) |
| `getRendererDataModel()` with only `a` and `b` | Throws, "v0.9, v0.9.1" |
| `getRendererDataModel()` with only `a` and `c` | Throws, "1.0, v0.9" |
| `getRendererDataModel('v0.9')` | `{"version":"v0.9","surfaces":{"a":…,"b":…}}` |
| `getRendererDataModel('v0.9.1')` | `{"version":"v0.9.1","surfaces":{"a":…,"b":…}}` |
| `getRendererDataModel('0.9')` | `{"version":"0.9", …a, b}` |
| `getRendererDataModel('1.0')` | `{"version":"1.0","surfaces":{"c":…}}` |
| `getRendererDataModel('v1.0')` | `{"version":"v1.0","surfaces":{"c":…}}` |

- **`v0.9` and `v0.9.1` read as one family.** Either argument returns both v0.9.x surfaces (`:294-312`).
- **The argument comes back verbatim.** `'0.9'` and `'v1.0'` are not wire versions, so the session must pass the canonical one.
- **The session cannot create the v1.0 surface yet.** It rejects any version other than `v0.9` and `v0.9.1` with `UNSUPPORTED_MESSAGE` (`packages/line-genui/src/a2ui/session.ts:59`) until G2 (§5 item 6). The no-argument throw already happens with a `v0.9` and a `v0.9.1` surface.
- **The two protocols name the metadata differently.** v0.9.1 sends `a2uiClientDataModel` (`specification/v0_9_1/docs/a2ui_protocol.md:853` at `36725ee`), and v1.0 sends `a2uiRendererDataModel` (`specification/v1_0/docs/a2ui_protocol.md:1640`). Both say the renderer appends "the entire data model of that surface" to each message it sends to "the agent that created the surface" (`v0_9_1 :588`; `v1_0 :1097`).

**Candidate shapes for `Session.dataModel()`.** None was probed through the session.

| Shape | What the session does | What the transport does |
|---|---|---|
| (i) Version argument: `dataModel(fallbackSurfaceId, version)` | Canonicalises `version` to a wire version and calls `getRendererDataModel(version)` | Knows the protocol version of the message it is about to send and picks the metadata key per version. A `v0.9` read also carries `v0.9.1` surfaces |
| (ii) Per-version map: `dataModel(fallbackSurfaceId)` → `{ 'v0.9.1'?: …, '1.0'?: … }` | Calls `getRendererDataModel` once per family present, under one key per family | Picks the entry for the message's version. The keys must be per family, because a per-version key would list the v0.9.x surfaces twice |
| (iii) Per surface: `dataModel(surfaceId)` → `{ version, surfaces: { [surfaceId]: … } }` | Reads the version of that surface and filters the call's result to it | Sends only the acting surface's model, which matches "the data model of that surface". It loses the other surfaces' models, which the 0.14.0 call sent [INFERENCE: whether an agent relies on them is not known] |

### 2.4 Q4: `V09_SPEC_FUNCTIONS` and `BASIC_FUNCTIONS`

- **`V09_SPEC_FUNCTIONS` exists on 0.18.0.** It is defined at `src/v0_9/basic_catalog/functions/basic_functions.js:193` and exported from `@a2ui/web_core/v0_9` (`src/v0_9/index.js:31`) and `@a2ui/web_core/v0_9/basic_catalog` (`src/v0_9/basic_catalog/index.js:19`). The root entry does not export it. The upstream `basicCatalog` registers it (`src/v0_9/basic_catalog/catalog.js:49`).
- **It holds the specification's 14.** The names are `required`, `regex`, `length`, `numeric`, `email`, `formatString`, `formatNumber`, `formatCurrency`, `formatDate`, `pluralize`, `openUrl`, `and`, `or` and `not` (P6).
- **`BASIC_FUNCTIONS` has 25.** `createBasicCatalogFunctions` puts the 11 `LEGACY_V09_FUNCTIONS` (`add`, `subtract`, `multiply`, `divide`, `equals`, `not_equals`, `greater_than`, `less_than`, `contains`, `starts_with`, `ends_with`) ahead of the 14 (`:205-216`; P6). 0.16.1 gives the same counts.

### 2.5 Q5: the 0.17.0 batch depth

0.17.0 rejects batch arrays and `{ messages }` wrappers nested past `MAX_GLOBAL_DEPTH` (50) with `A2uiRecursionError`, with or without a `validationConfig` (`CHANGELOG.md:19`; `src/processing/message-processor.js:618-679`). P7 fed the session on 0.14.0, 0.16.1 and 0.18.0.

| Input | Session on 0.14.0 | Session on 0.18.0 |
|---|---|---|
| `{ messages: [create, components] }` | 2 applied | 2 applied |
| `[create, components]` as one batch element | 2 applied | 2 applied |
| A wrapper inside a wrapper | 0 applied, 1 `UNSUPPORTED_MESSAGE` | Same |
| An array inside an array | 0 applied, 1 `UNSUPPORTED_MESSAGE` | Same |
| `updateDataModel` with a value 51 deep | 1 `RECURSION_ERROR` | 2: `RECURSION_LIMIT_EXCEEDED`, `RECURSION_ERROR` (class 1) |
| Text whose value nests six `formatString` calls | 1 `RECURSION_ERROR` ("functionCall depth > 5") | Applies; renders |

- **The new rejection cannot reach `web_core` through the session.** `unitsOf` unwraps one level and judges every inner array or wrapper as `UNSUPPORTED_MESSAGE` before `web_core` sees it (`packages/line-genui/src/a2ui/session.ts:104-110`). Each envelope reaches `processMessages` alone, so its wrapper depth is 0.
- **Raw `web_core` moved its threshold by one.** 50 nested arrays around a `createSurface` threw on 0.14.0 and apply on 0.18.0; 51 throw on both (P7).
- **`limits.ts` does not see payload depth.** Its `maxDepth` (32) bounds the resolved component tree (`packages/line-genui/src/a2ui/limits.ts:35-38`, `:265-268`), so the wrapper change does not touch it.
- **The call-depth limit is gone.** 0.17.0 removed the limit of five nested calls and `MAX_FUNC_CALL_DEPTH` (`CHANGELOG.md:18`). `line-genui/src` does not import the constant. An agent can now nest calls up to the payload depth of 50 (P7).

### 2.6 Q6: 0.18.0 breaks and the other entries

**`checks` pass only on `valid === true`.** `extractValidationResult` reads an object result's `valid` strictly (`src/resolution/generic-binder.js:1024`; `CHANGELOG.md:6`). P9 bound a v0.9 Button check to `/r`.

| `/r` | `isValid` on 0.16.1 | `isValid` on 0.18.0 |
|---|---|---|
| `{valid: "yes"}` | true | false |
| `{valid: 1}` | true | false |
| `{valid: true}`, `"yes"`, `1`, `true` | true | true |

`line-genui` reads no `isValid` today (R6 P6), so nothing breaks now. G5 and G7 will read it.

**Expression names must be UAX #31 identifiers.** `ExpressionParser` rejects `my-fn` and `a.b` (`CHANGELOG.md:5`). P9 put each in a `formatString` template.

| Template | 0.14.0 and 0.16.1 | 0.18.0 |
|---|---|---|
| `${my-fn()}`, `${a.b()}` | `EXPRESSION_ERROR` "Function not found in catalog …" | `EXPRESSION_ERROR` "Invalid function name 'my-fn'" |
| `${formatString(my-arg: "x")}` | `EXPRESSION_ERROR` "Expected ':' after argument name 'my'" | Same |
| `${formatString(value: "x")}`, `${required(value: "x")}` | No error | No error |

No `line-genui` source, test or Storybook story passes an A2UI expression string, and the only function names it registers or calls are `formatString` and `openUrl` (grep of `packages/line-genui/src`, `packages/line-genui/__tests__` and `apps/storybook/stories/agent-ui`). The descriptor names are identifiers. The change only moves the message text of agent errors, and the code stays `EXPRESSION_ERROR`.

**v0.9 `null` now diverges from `limits.ts`.** 0.18.0 passes `preserveNull` for pre-1.0 surfaces (`src/processing/message-processor.js:1350-1352`; `CHANGELOG.md:9`). `checkDataUpdate` still calls `scratch.set(path, update.value)` with the default `preserveNull = false`, so its candidate model deletes the key (`packages/line-genui/src/a2ui/limits.ts:322-332`; `src/state/data-model.js:111-121`). On 0.14.0 and 0.16.1 the processor also deleted the key, so the two agreed (P9).

| Case (P9) | Model on 0.16.1 | Model on 0.18.0 | `LIMIT_EXCEEDED` |
|---|---|---|---|
| `{a:1,b:2}`, then `/a` = `null` | `{"b":2}` | `{"a":null,"b":2}` | — |
| Limit 20 B; `/averyveryverylongkeyname` = `null` on `{}` | `{}`, 2 B | 33 B | none on any version |
| Limit 30 B; `/k` = `null` and the long key = `null` on `{"k":"abcdefghijklm"}` | `{}`, 2 B | 42 B | none on any version |

On 0.18.0 the data model ends over `max-data-model-size` with no error. The check misses the bytes of each kept `null` entry, such as `"k":null`.

**Since 0.16.0, `limits.ts` also routes by a v0.9 component's own `catalogId`.** `applyUpdate` resolves a component's catalog from its `catalogId` (`packages/line-genui/src/a2ui/limits.ts:299-310`), which `web_core` ignores below 1.0 (§2.1 class 2). R6 did not list this. On 0.16.1 and 0.18.0, a type that exists in the surface's catalog and carries `catalogId` is rejected by the strict schema, "Unrecognized key(s) in object: 'catalogId'", so the walk never matters there. A type that does not exist in the surface's catalog does diverge (P9).

| Case (P9) | 0.14.0 | 0.18.0 |
|---|---|---|
| `line` surface, 40 nested basic `Column`s each naming the basic `catalogId`, default `max-depth` 32 | `LIMIT_EXCEEDED` (depth 33) | `LIMIT_EXCEEDED` (depth 33) |
| Same with `max-depth="100"` | Applies; 40 elements render "Deep" | Applies; one placeholder, one `UNKNOWN_COMPONENT_TYPE` |

So on 0.16.0 and later the limit walk rejects, at the default limits, a message that `web_core` would render as one placeholder. The divergence makes the check stricter than `web_core`.

**Basic numeric functions accept numeric strings.** `numeric`, `pluralize`, `formatNumber` and `formatCurrency` read numeric strings (`CHANGELOG.md:11`). P9 rendered `formatNumber` of `/n`.

| `/n` | 0.16.1 | 0.18.0 |
|---|---|---|
| `12` | "12" | "12" |
| `"12"` | empty, 2 `EXPRESSION_ERROR` | "12", no error |
| `"abc"`, `""` | empty, 2 `EXPRESSION_ERROR` | empty, no error |

A `TextField` `number` value now formats, and an invalid one now renders empty with no `line-a2ui-error`.

**The other 0.17.0 and 0.18.0 entries against what `line-genui` imports.** `line-genui/src` imports `@a2ui/web_core/catalog`, `/processing`, `/state`, `/resolution`, `/reactivity` and `/v0_9` (`session.ts:8-11`, `limits.ts:12-14`, `projection.ts:14-15`, `surface.ts:7-9`, `catalog/basic.ts:12-24`, `catalog/descriptor.ts:12-21`, `catalog/line.ts:9-10`, `catalog/tools.ts:14`). `tsc --noEmit` passes on 0.18.0, so every imported symbol still exists (P1).

| Entry | Effect on `line-genui` |
|---|---|
| v1.0 `RpcHandler` evaluates nested calls under the agent's boundary (`CHANGELOG.md:17`) | None until G2 accepts v1.0 envelopes |
| `MAX_FUNC_CALL_DEPTH` removed (`:18`) | Not imported; nesting bounded by depth 50 (§2.5) |
| Batch and wrapper depth (`:19`) | None through the session (§2.5) |
| `registerUniversalElement` treats a registered subclass as idempotent (`:20`) | Not imported (R1 P9 row, §2.9) |
| `validateRecursionAndPaths(data, startDepth)` (`:21`) | Not imported |
| Basic `Modal` in a native `<dialog>` (`:22`) | Upstream element; not used |
| `checks` strict `valid` (`:6`) | G5, G7 (above) |
| UAX #31 expression names (`:5`) | Agent error text only (above) |
| Basic `ChoicePicker` drops `width: 100%` (`:7`) | Upstream element; line renders its own ChoicePicker |
| `@a2ui/web_core/universal/host` (`:8`) | Not imported (§2.7) |
| v0.9 `null` kept (`:9`) | `limits.ts` break (above) |
| v1.0 `Catalog.fromJson()` accepts `@` keys (`:10`) | `inlineCatalog` and G2 (§2.7) |
| Numeric strings (`:11`) | G8; silent invalid numbers (above) |
| `DataModel.set()` atomic auto-vivification (`:12`) | `limits.ts` calls it on a scratch copy; an out-of-bounds index now throws with no partial write, which the scratch copy never exposed [INFERENCE: not probed] |
| `A2uiLitElement` and `bindHostAccessibility` accessibility fallback (`:13`) | Not imported |

### 2.7 Q7: v1.0 catalogs (evidence for G2; report only)

P10 built `new Catalog('…/a2ui/v1_0/catalogs/line/v1/catalog.json', '1.0', <17 agent-exposed descriptors>, [])` on 0.16.1 and 0.18.0, once alone and once with the upstream v1.0 `TextFieldApi` added so that `@checks` and `@accessibility` are present.

| Step | 0.16.1 | 0.18.0 |
|---|---|---|
| `toJson()` against `src/v1_0/schemas/catalog_definition.json` with `common_types.json` (Ajv 2020) | Valid, both variants | Valid, both variants |
| `@`-keys in `toJson()` | None; the descriptors' own bare `accessibility` remains | Same |
| `Catalog.fromJson(toJson()).toJson()` | Deep-equal | Deep-equal |
| `@`-keys in `validationSchema` | Present | Present |
| `Catalog.fromJson(validationSchema, '1.0', id)` | Throws `A2uiCatalogError` "Invalid UAX #31 property identifier: '@accessibility' in component 'Alert'" | Loads 17 and 18 components |
| `inlineCatalog` path: `fromJson(toJson())`, then `getRendererCapabilities({versions: ['v0.9'], includeInlineCatalogs: true})` | Keys `catalogId`, `components`; reads back; `@checks` present with the v1.0 TextField | Same |
| Same with `versions: ['1.0']` | Keys `protocolVersion`, `catalogId`, `components`, `$defs`; reads back | Same |

- **The 0.18.0 fix covers the flattened schema, not the document.** `toJson()` round-trips on both versions. Only `fromJson` of a `validationSchema` changed, which is the case `CHANGELOG.md:10` names. `inlineCatalog` (`packages/line-genui/src/catalog/line.ts:122-135`) reads the `toJson()` document, so it worked on 0.16.1 too (P10).
- **`@a2ui/web_core/v1_0` still pulls Lit through its barrel.** `src/v1_0/index.js:33` re-exports `A2uiLitElement` from `../universal/index.js`, and `src/universal/a2ui-lit-element.js:22` imports `lit`, at the same lines as 0.16.1. A Bun bundle of `export * from '@a2ui/web_core/v1_0'` holds Lit (`litHtmlVersions`) and `customElements.define`. A Bun bundle of three named common types from the same barrel holds neither, at 64,841 B (15,290 B gzipped), on 0.16.1 and 0.18.0 (P11). esbuild was not run.
- **`universal/host` is a Lit-free subset of `universal`.** It exports eight values (`A2UI_ELEMENT_CONNECTED_EVENT`, `bindHostAccessibility`, `createAccessibilityTargets`, `dispatchA2uiElementConnected`, `getMarkdownRenderer`, `isWebComponentImplementation`, `registerUniversalElement`, `setMarkdownRenderer`) and five types (`CHANGELOG.md:8`; `src/universal/host.js`). Its Bun bundle is 9,794 B (3,655 B gzipped) with no Lit. Importing it, and importing `@a2ui/web_core/v1_0`, defined no element under happy-dom (P11). Its `customElements.define` sits inside `registerUniversalElement` [INFERENCE: read from the bundle].
- **The root entry is Lit-free too.** A Bun bundle of `export * from '@a2ui/web_core'` (395,261 B) holds no Lit on 0.18.0 (P11). That settles spec §6.G.3's import-graph inference for Bun (§2.10).

### 2.8 Q8: bundle size

P8 repeated R6 P8 exactly. It ran `Bun.build` with minify, splitting, ESM and `target: 'browser'` on `export { LineA2uiSurface, Session } from '<clone>/packages/line-genui/dist/a2ui/index.js'`, then `zlib.gzipSync` at level 9, in each version's clone after its own build.

| `web_core` | Entry raw | Entry gzip | All chunks raw | All chunks gzip | Files |
|---|---|---|---|---|---|
| 0.14.0 | 508,420 | 138,430 | 647,084 | 188,436 | 26 |
| 0.16.1 | 559,639 | 146,423 | 698,303 | 196,414 | 26 |
| 0.17.0 | 564,950 | 147,914 | 703,614 | 197,912 | 26 |
| 0.18.0 | 566,368 | 148,428 | 705,032 | 198,407 | 26 |

- **0.18.0 over 0.16.1 adds 2,005 B gzipped to the entry (+1.4 %)** and 1,993 B to all chunks.
- **0.18.0 over 0.14.0 adds 9,998 B gzipped to the entry (+7.2 %)** and 9,971 B to all chunks.
- **This run's 0.14.0 and 0.16.1 rows sit 4 B raw and 5–15 B gzipped above R6's** (508,416 / 138,418 and 559,635 / 146,418). The worktree is `350e0678`, not R6's `42b67cd` [INFERENCE: the cause was not investigated]. The deltas above compare rows of this run only. R6's 0.16.1 delta was +8,000 B; this run gives +7,993 B.
- **R2's Vite spike grows more.** Its direct-projection page (b) loads 79,987 B gzipped before any component on 0.14.0 and 103,734 B on 0.18.0 (+23,747 B), and `@a2ui/web_core` alone grows from 73,647 B to 111,538 B gzipped (P13). The spike imports `MessageProcessor` and `NodeResolver` from the `@a2ui/web_core/v0_9` barrel (`docs/research/assets/01-r2/spike/src`), while the surface imports them from `/processing` and `/resolution`. R1 P12 shows the same barrel growth under Bun, from 70,966 B to 97,031 B gzipped (§2.9) [INFERENCE: the barrel explains the gap; no build of the surface through the barrel was made].

### 2.9 Q9: the Phase 1 SD6 condition

Phase 1 spec SD6 allows a newer pin "only through an AM after the R1 and R2 probes run again" (`docs/specs/01-spec-core-primitives.md:2389`). The R1 probe scripts were deleted after R1 (R1 §3). P12 therefore re-implemented each R1 probe from R1's text and ran it on a 0.14.0 control and on 0.18.0, under the same Bun 1.4.5. "Held" means the 0.18.0 result equals the control and R1's record. The R2 spike lives in the repository, and P13 ran its recipe verbatim (`docs/research/assets/01-r2/spike/README.md`) on 0.14.0 and on 0.18.0.

**R1 §2.4.2, the validation rows.**

| Row | 0.14.0 (R1, control) | 0.18.0 | Verdict |
|---|---|---|---|
| 1. Published v0.9.1 basic catalog vs `client_capabilities.json#/$defs/Catalog` | Fails on additional `$schema`, `$id`, `title`, `description` and `$defs`, and `/functions` must be an array | Same six errors | Held |
| 2. Code-defined `line` catalog `toJson()` vs the same | Fails on `protocolVersion` and `$defs` | Same | Held |
| 3. Capabilities `['v0.9']` vs `client_capabilities.json` | Valid | Valid | Held |
| 4. Capabilities `['v0.9.1']` only | Fails, `v0.9` required | Same | Held |
| 5. Published v0.9.1 basic catalog vs v1.0 `catalog_definition.json` | Fails on `$defs.CatalogComponentCommon`, `$defs.theme`, `call` vs `@call` | Same | Held |
| 6. `toJson()` with `declaredProtocolVersion: null` vs v1.0 | Fails, `$defs.anyFunction` required | Same | Held |
| 7. `validationSchema` compiles (Ajv 2020) | Compiles | Compiles | Held |
| 8. `Catalog.fromJson(doc).toJson()` equals `doc` | Equal | Equal | Held |
| 9. `basicCatalog.toJson()` vs published v0.9.1 basic catalog | Deep-equal | **Differs.** `List` gains `listStyle`, which neither `cbaa5ee` nor `36725ee` publishes (`CHANGELOG.md:40`, 0.16.0) | Changed |

**R1 §3.**

| Probe | 0.14.0 (R1, control) | 0.18.0 | Verdict |
|---|---|---|---|
| P1 `npm view` | `latest` 0.14.0; seven deps; no peers; 26 exports | `latest` 0.18.0; six deps (`redos-detector` dropped in 0.16.0); no peers; 27 exports; `sideEffects: false`; Apache-2.0 | Changed |
| P2 dependency dist-tags, `@a2ui/lit` | `@a2ui/lit` 0.14.0 needs `web_core ^0.14.0`; `zod` `latest` 4.6.7 | `@a2ui/lit` `latest` 0.17.1 needs `web_core ^0.18.0`, so the numbers no longer move in lockstep; `zod` 4.6.7, `lit` 3.3.3, `@lit/context` 1.1.6, `zod-to-json-schema` 3.25.2, `@preact/signals-core` 1.15.0 | Changed |
| P3 exports diff | Map equal to 0.13.0 | Adds `./universal/host` | Changed |
| P4 clean install with `lit@3.3.3`, `zod@3.25.76` | One `zod`, one `lit`, no nested `node_modules` | Same | Held |
| P5 code-defined catalog | Helper emits literal `${description}`; `.describe()` inlines `oneOf`; `$ref`s kept; 59 icon names; 23 recursion warnings | Same | Held |
| P6 `basicCatalog.toJson()` vs published | Deep-equal | Differs on `List.listStyle` (row 9) | Changed |
| P7 throw classes | R1 §2.7 table | 36 of 39 rows equal the control. Six nested calls now apply (0.17.0), a `"1.0"` message on a v0.9 catalog throws `CATALOG_ERROR` instead of `VALIDATION_ERROR`, and `getRendererDataModel()` with `v0.9` and `v0.9.1` surfaces throws. The held rows include the resolver tree, action payload keys (`context`, `name`, `sourceComponentId`, `surfaceId`, `timestamp`), `UNKNOWN_COMPONENT_TYPE` and `EXPRESSION_ERROR` on `onError`, `[ok, invalid, ok]` applying only the first | Changed |
| P7b 0.13.0 `NodeResolver` argument | 0.13.0 only | Not applicable to 0.18.0; the one-argument `new NodeResolver(surface)` works, as on 0.14.0 | Held |
| P8 configuration table | R1 §2.7 table | Identical | Held |
| P9 `renderA2uiNode` | Late define upgrades; collision throws; dispose marks nodes disposed | Same, except that an already-registered subclass of the entry's `element` is now idempotent (`CHANGELOG.md:20`, 0.17.0); a different constructor still throws | Changed (one case) |
| P10 capabilities | `['v0.9']` and both valid; `['v0.9.1']` fails | Same; `getClientCapabilities` is a deprecated alias that defaults empty `versions` to `v0.9` (`src/processing/message-processor.js:186-191`) | Held |
| P11 v1.0 `catalog_definition.json` | Both v0.9 documents fail | Same (rows 5, 6) | Held |
| P12 Bun weights, gzip | Catalog + 4 types 49,403; `MessageProcessor`, `NodeResolver` 70,966; + `renderA2uiNode` 80,822; `basicCatalog` 110,516 | 60,259; 97,031; 107,093; 109,839. Lit only with `universal` or `basic_catalog`, as before | Changed (weights) |
| P13 `A2uiLitElement` default render root | `ShadowRoot` | The host (light DOM; `CHANGELOG.md:59`, 0.16.0) | Changed |
| P14 published basic catalog vs inline `Catalog` | Six errors | Same (row 1); no `web_core` involved | Held |

The P12 control matched R1's bundled figures within 0.1 %. Its "external" figure for `basicCatalog` (53,076 B) does not match R1's 77.9 KB, and R1 does not record the exact flags it externalised.

**R2 §3.** The control reproduced R2's committed evidence apart from the toolchain. Chromium went from 156 to 159, Firefox from 157 to 159 and axe-core from 4.14.0 to 4.14.1. The screenshot hashes changed, but the reference, (a) `display: contents` and (b) still share one hash. Bundle bytes moved under 0.2 % (P13).

| Probe | 0.14.0 (R2, control) | 0.18.0 | Verdict |
|---|---|---|---|
| P1 versions | `web_core` 0.14.0 `latest` | `latest` 0.18.0; Playwright `latest` 1.66.0, Vite 8.4.4 | Changed |
| P2 install and add | One `lit` 3.3.3, one `zod` 3.25.76 | `web_core` resolves `lit` 3.3.3 and `zod` 3.25.76; the repo tree also holds `zod` 4.6.7 for other packages, as in the control | Held |
| P3 `fetch-spec.ts` | Five files at `cbaa5ee` | Same | Held |
| P4 `catalog.ts` (§2.7) | All rows | All rows equal; only the basic catalog sizes moved (+137 B minified, +46 B gzipped, `listStyle`) | Held |
| P5 `build.ts` | Three builds; (b) defines only `line-a2ui-surface` and `line-button` | Same defines; (b) initial 79,987 → 103,734 B, loaded 87,093 → 110,840 B, built 88,535 → 112,282 B gzipped | Changed (weight) |
| P6, P7 `playwright test` | 17 passed, 1 flaky | 16 passed, 2 flaky (first Chromium a11y and focus runs on the cold dev server, passed on retry) | Held |
| §2.1 slots, §2.2 layout | (b) 17/17, 0 boxes | Same; screenshots identical to the control | Held |
| §2.3 accessibility tree | `ariaSnapshot` equal; CDP counts | Equal, except the `a-shadow` control's `slots` tree (+1 `generic`) | Held for (a), (b) |
| §2.4 `::part()` | (a), (b) 18/18; `a-shadow` 0/18 | (a), (b) 18/18; **`a-shadow` 18/18**, because `A2uiLitElement` no longer opens a shadow root | Changed (control) |
| §2.6 throw paths | 29 streams raise; one report each | Same codes thrown. A throw whose surface exists is now also reported once through `onError` with the wire code, so 20 entries raise two errors and `target-version`, which rejects two messages, raises four (class 1). The seven whose message names no existing surface or carries no `surfaceId` still raise one. `capabilities-empty` raises nothing through `getClientCapabilities`. `data-model-mixed-versions` now throws. `function-call-depth` applies, and its six calls fail at evaluation with `EXPRESSION_ERROR`, because the spike's basic catalog registers no functions | Changed |
| §2.8 live region, `aria-busy`, axe, focus | Zero violations except `missing-name`; focus kept on reorder in (b) | Same; (a) `aria-busy` mutations 44 → 42, none escaping | Held |
| P8 `evidence.ts` | Written | Written | Held |
| P9 resolver identity | Pending child → placeholder, then a new node; a node gets a new object and `id` when a sibling is inserted before it | Pending child held. An insertion before a node now keeps its object and `id` (already so on 0.16.1) | Changed (one case) |
| P10 BCD `moveBefore` | 8.1.6: Chrome 133, Firefox 144, Safari no | 8.1.13: same | Held |
| P11 a2ui#1745 | Open | Open, updated 2026-11-30 | Held |
| P12 root `bun test` collects nothing under `docs/` | 310 pass (October repo) | No `docs/` file collected; 1,812 tests in 71 files. 13 fail on the 0.14.0 control and 25 on 0.18.0, and the 12 extra are `line-genui` tests of §2.1 | Held |
| P13 `bun run lint` | No diagnostics | Exit 0, four warnings, same on the control | Held |
| P14 full recipe in a fresh copy | 17 passed, 1 flaky | Two fresh copies (control and 0.18.0), as above | Held |
| §2.8 VoiceOver pass | Matched S1–S10 | **Not re-run.** It is a manual pass by Miguel in Safari and Chrome (R2 §2.8), and no probe here can drive VoiceOver | Not re-run |

### 2.10 Q10: locator sweep

**Phase 2 spec 0.16.1 locators.** P14 compared each cited file between the 0.16.1 and 0.18.0 tarballs.

| Spec line | Statement at 0.16.1 | At 0.18.0 |
|---|---|---|
| `:2195` | `src/v1_0/schemas/catalog_definition.json` with `common_types.json` registered | Holds at the same locator; both files byte-identical; the v1.0 `line` `toJson()` validates (P10) |
| `:2198-2199` | `src/v1_0/schema/common-types.js:27-35` accepts `{path}`; `src/resolution/data-context.js:408-418` binds only `@path` on v1.0 | `common-types.js` byte-identical, holds at `:27-35`. The data-context block holds at a new locator, `:410-420` (`isDataBindingObject`, `:415`) |
| `:2204` | v1.0 `BASIC_FUNCTIONS` in `src/catalogs/basic/v1/functions/basic_functions.js`, "the specification's set" | File differs only in a JSDoc tag. `BASIC_FUNCTIONS` holds 15 names, the specification's 14 plus `@index`, on 0.16.1 and 0.18.0; `V10_SPEC_FUNCTION_APIS` holds 14 (P6). The statement does not hold on either version (§5 item 5) |
| `:2212` | `src/v1_0/index.js:33` re-exports from `../universal/index.js`; `src/universal/a2ui-lit-element.js:22` imports `lit`; no `./v1_0/schema` export | Holds at the same lines; still no `./v1_0/schema` export (P11) |
| `:2216` | `src/v1_0/schemas/renderer_to_agent.json` | Holds; byte-identical |
| `:2273` | `src/common/regex_subset.js:726` (`analyzeRegex`), `:17`, `:523`, `:707`; root entry `src/index.js:33` | Holds; `regex_subset.js` byte-identical; `index.js:33` still exports `analyzeRegex`. The root entry bundles with no Lit (P11) |
| `:2428` | `src/universal/basic_catalog/components/DateTimeInput.js:30-76` | Holds; byte-identical |
| `:2434`, SD21 `:3071` | `web_core` tells an absent `enableDate`/`enableTime` from an explicit `false` on the node | Holds. Absent flags are absent from the node's props, and explicit `false` arrives as `false` (P14) |

**Phase 1 spec §11.2 item 2 (`docs/specs/02-spec-essential-forms.md:3317`).** Every line below is in `docs/specs/01-spec-core-primitives.md`.

| Line | 0.14.0 statement | At 0.18.0 |
|---|---|---|
| `:186`, `:633`, `:1470`, `:1604`, SD6 `:2389` | The exact pin 0.14.0 and its install, rule and test | Pin lines; the AM changes them |
| `:209` | "seven dependencies and no peers"; one `lit`, one `zod` | Changed. 0.18.0 declares six dependencies and no peers. The install still resolves one `lit` and one `zod` (R1 P4) |
| `:1335` | `src/v0_9/schema/common-types.js:56-61`; basic components declare `accessibility` at `basic_components.js:46`, `:294` | `common-types.js:56-61` holds. The declarations hold at new locators, `basic_components.js:47` and `:299` |
| `:1336` | Literal `${description}`; `.describe()` inlines `oneOf`; `src/v0_9/schema/helpers.js:59-64`; enum at `basic_components.js:48-52` | Behaviour holds (R1 P5); `helpers.js:59-64` holds; the enum moves to `basic_components.js:49-53` |
| `:1364` | `src/v0_9/schemas/` and no `v0_9_1` folder | Holds |
| `:1382` | No other v0.9 basic id; the `v0_9_1` id throws "Catalog not found"; `./catalogs/basic/v1` carries the v1.0 id with `1.0` | Holds (R1 P7; P12) |
| `:1472` | R2 ran its spike on 0.14.0 | Record; stays |
| `:1486` | The strict v0.9 schema rejects an extra key with `VALIDATION_ERROR`; one-level unwrapping | Rejection and unwrapping hold (§2.5). Each rejection now also reports `UNKNOWN_ERROR` through `onError` (§2.1 class 1) |
| `:1493`, SD54 `:2437` | A pending child stays hidden with no error; on arrival `web_core` disposes the placeholder and creates a new node | Holds (R2 P9 re-run); a self-cycle still rejects its message under `RELAXED_VALIDATION` (R1 P8) |
| `:1498` | An error carries its `web_core` 0.14.0 code | Changed. Thrown codes are unchanged, but reported copies carry wire codes, and the single-report path decides which reaches consumers (§2.2) |
| `:1513` | `openUrl` accepts `https:`, `http:`, `mailto:`, `tel:`; v0.9 `OpenUrlApi` has no `requiresUserActivation` | Holds (`src/common/basic_functions.js:620-625`; `src/v0_9/basic_catalog/functions/basic_functions_api.js:187-198`) |
| `:2241` | Churn, with 12 BREAKING entries in 0.14.0 | Record. Churn continues, with three BREAKING entries in 0.17.0 and three in 0.18.0 |

## 3. Probes

All probes ran on 2026-12-16 with the toolchain in the header. Scratch files live in `/tmp/g1-probes/` and stay in place. Nothing was installed in or written to the main checkout except this note. Each clone is `cp -Rc` of the main checkout at `350e0678`, `node_modules` included. Every command starts with `source /tmp/g1-probes/env.sh`, which puts Bun 1.4.5 and Node 26.14.0 on `PATH`, and runs with `HOME=/tmp/g1-probes/home`. Probe scripts are in `/tmp/g1-probes/probes/`. A `*.test.ts` probe runs from a clone after `cp /tmp/g1-probes/probes/<name>.test.ts <clone>/packages/line-genui/__g1__/` as `bun test packages/line-genui/__g1__/<name>.test.ts`, so it gets the repo's happy-dom preload and the clone's `web_core`. Logs are in `/tmp/g1-probes/logs/`.

| # | Setup | Result |
|---|---|---|
| P1 | Clones `wt0140`, `wt0161`, `wt0170`, `wt0180`. In each but `wt0140`, `sed` sets `"@a2ui/web_core"` in `packages/line-genui/package.json` to the version, then `bun install`; `wt0140` runs `bun install --frozen-lockfile`. Then `bun --filter './packages/*' build`, `bun test packages/line-genui`, and `../../node_modules/.bin/tsc --noEmit` in `packages/line-genui` | §2.1 table. Builds exit 0. Failing-test sets compared with `sort`/`diff` of the `(fail)` lines |
| P2 | Clone `wt0180err` of `wt0180` with `probes/session-paths.patch` applied to `src/a2ui/session.ts`, which reads `globalThis.__G1_PATH` (`base`, `a`, `b`, `c1`, `c2`, `d`; §2.2 labels today, (a), (b), (c), (c′), (b′)). `matrix.test.ts` mounts a fresh surface per case through `__tests__/a2ui-fixture.ts`, feeds the ten cases, records `session.onError` codes and `feed()`'s return. The same file in `wt0140` (unpatched) gives the 0.14.0 column | §2.2 matrix; `logs/p2-matrix.json`, `logs/p2-matrix-0140.json` |
| P3 | `raw-c.test.ts` in `wt0180err`: a bare `MessageProcessor([basicCatalog])` under `RELAXED_VALIDATION`, in three modes (default; `reportErrorsOnly` + `errorHandler`; `unifiedOutbound` + `outboundListener`), six processing rejections, subscriptions on `surface.onError` and `processor.model.onError`; wire messages checked with Ajv 2020 against `__tests__/fixtures/a2ui-v0_9_1/client_to_server.json` | Default and `unifiedOutbound` throw; `reportErrorsOnly` does not; `surface.onError` fires in every mode for surface-bound errors; group `onError` fires once per error; every wire message valid. `logs/p3-raw.json` |
| P4 | `rawexpr.test.ts` in `wt0140` and `wt0180err`: one `NodeResolver` over a Text whose `formatString` template calls an unknown function; run with `NORES=1` to skip the resolver | Two `EXPRESSION_ERROR`s on both versions with a resolver; none without |
| P5 | `p5-datamodel.test.ts` in `wt0161` and `wt0180err`: v0.9 and v1.0 basic catalogs, three `sendDataModel` surfaces, `getRendererDataModel` with no argument and seven arguments, plus two two-surface processors | §2.3 table; identical on both |
| P6 | `p-fn.test.ts` in `wt0161` and `wt0180err`: lengths and names of `V09_SPEC_FUNCTIONS`, `BASIC_FUNCTIONS`, `LEGACY_V09_FUNCTIONS`, `basicCatalog.functions`, v1.0 `BASIC_FUNCTIONS`, `V10_SPEC_FUNCTION_APIS`; v1 published catalog `functions` keys from `36725ee` | §2.4; v1.0 `BASIC_FUNCTIONS` 15 with `@index`, `V10_SPEC_FUNCTION_APIS` 14, published v1 catalog 14 |
| P7 | `breaks.test.ts` (Q5 part) in `wt0140`, `wt0161`, `wt0180`: session wrapper, array element, nested wrapper, nested array, values nested 49 and 51 deep, six nested calls; raw `processMessages` of 50 and 51 nested arrays and a nested wrapper | §2.5 table; `logs/breaks-<version>.json` |
| P8 | `bun probes/p8.mjs <clone>` for each clone: R6 P8's `Bun.build` and `zlib.gzipSync` level 9 | §2.8 table; `logs/p8.jsonl` |
| P9 | `breaks.test.ts` (Q6 part) in `wt0140`, `wt0161`, `wt0180`: Button check bound to six values, six templates, three `null` cases with `max-data-model-size`, three `catalogId` chains; `catdepth.test.ts` (`max-depth="100"`) in `wt0140` and `wt0180`; `numstr.test.ts` in `wt0161` and `wt0180err` | §2.6 tables |
| P10 | `v1cat.test.ts` in `wt0161` and `wt0180`: v1.0 `line` catalog alone and with the v1.0 `TextFieldApi`; Ajv 2020 against the tarball's `src/v1_0/schemas/catalog_definition.json` with `common_types.json`; `fromJson` round trip; `fromJson(validationSchema)`; `getRendererCapabilities` for `v0.9` and `1.0` | §2.7 table; `logs/v1cat-<version>.json` |
| P11 | `bun probes/litcheck.mjs <clone>` for `wt0161` and `wt0180`: Bun bundles (minify, ESM, browser) of `v1_0` named and `export *`, `universal/host`, `catalog`, `v0_9` named, searched for `litHtmlVersions`, `litElementVersions` and `customElements.define(`; root entry bundles of `analyzeRegex` and `export *`; `host.test.ts` in `wt0180err` wraps `customElements.define` and imports `universal/host` and `v1_0` | §2.7; `logs/litcheck.txt` |
| P12 | R1 re-run. `r1/<version>/` with `bun add @a2ui/web_core@<version> lit@3.3.3 zod@3.25.76 ajv@8 ajv-formats happy-dom`; spec files in `r1/spec/` (the repo's v0.9.1 fixtures, and v1.0 `catalog_definition.json` and `common_types.json` fetched from `cbaa5ee`). Scripts `catalog.mjs` (P5, P6, P10, P11, P14, §2.4.2), `throws.mjs` (P7, P8), `fromjson.mjs` and `fromjson2.mjs` (`Catalog.fromJson` throws, dispose), `render.test.ts` in `wt0140` and `wt0180` (P9, P13), `bun build b/{a,b,c,d}.mjs --minify --target browser [--external …] \| gzip -9c \| wc -c` (P12), `npm view` (P1, P2) | §2.9 R1 tables; `r1/catalog-<version>.json`, `r1/throws-<version>.json`, `logs/render-<version>.json`, `logs/r1-p12.txt` |
| P13 | R2 re-run. `probes/r2-run.sh <version>` follows the spike README: `git archive HEAD` into `/tmp/g1-probes/r2-<version>`, `bun install`, `bun add -E @a2ui/web_core@<version> @axe-core/playwright@4.14.0 ajv@8.20.0 ajv-formats@3.0.1`, build `line-core`, copy the spike, `fetch-spec.ts`, `catalog.ts`, `build.ts`, `bunx playwright test`, `evidence.ts`; run for 0.14.0 and 0.18.0; `probes/jdiff.py` compares `summary.json` and `catalog.json` against each other and against `docs/research/assets/01-r2/`. Also `resolver.test.ts` (R2 P9) in `wt0140`, `wt0161`, `wt0170`, `wt0180err`; `npm pack @mdn/browser-compat-data`; `gh issue view 1745 -R a2ui-project/a2ui`; root `bun test` and `bun run lint` in `wt0140` and `wt0180` | Every step exit 0 on both versions; §2.9 R2 table; `logs/r2-<version>.log`, `r2-<version>/r2-spike/out/evidence/` |
| P14 | `cmp` and `diff` of each Phase 2 spec locator file between `tarballs/0.16.1/package/src` and `tarballs/0.18.0/package/src`; line reads at the cited lines; `dti.test.ts` in `wt0161` and `wt0180err` with one DateTimeInput without flags and one with both `false` | §2.10 tables |

## 4. Recommendations

Each item is evidence for the AM author, not a rule.

1. **Single report.** (recommended) Take path (b′). The `catch` stays for the applied count and emits nothing, and the session subscribes once to `MessageProcessor.model.onError` instead of each surface's `onError`. It was the only path P2 found that loses no kind and reports each rejected message once, including errors on surfaces that do not exist and errors raised outside `processMessages`. Among the three named paths, (b) comes closest and loses only the no-surface errors; (a) breaks the Phase 1 unmapped-type rule; (c) breaks the applied count. Whichever path the AM picks, it re-cites the codes consumers see (§6 Q2).
2. **Validation code.** (recommended) Emit `web_core`'s `VALIDATION_FAILED` wire error with its JSON Pointer `path` instead of turning it into `UNKNOWN_ERROR`. P3 shows the message validates against `client_to_server.json`, so the consumer keeps the information that a schema rejected the message. The alternative keeps `toA2uiError`'s mapping and accepts `UNKNOWN_ERROR` for every schema rejection.
3. **Data model read.** (recommended) Give `Session.dataModel()` shape (i), a version argument that the session canonicalises to `v0.9.1` or `1.0` before it calls `getRendererDataModel`. It costs the transport one argument it already knows from the message it sends, and the processor already filters per family. The alternatives are (ii) a per-family map and (iii) the acting surface only, which follows the protocol text closest but drops the other surfaces' models.
4. **Function set.** (recommended) Register `V09_SPEC_FUNCTIONS` from `@a2ui/web_core/v0_9`, with the session's `openUrl` swapped in by name as today (`session.ts:177`). For v1.0 (G2), the specification's set is `V10_SPEC_FUNCTION_APIS` or the published catalog's 14, not `BASIC_FUNCTIONS`, which adds `@index` (§5 item 5).
5. **`limits.ts`.** (recommended) Adapt it to 0.18.0. `checkDataUpdate` passes `preserveNull` for pre-1.0 surfaces as `processUpdateDataModelOp` does, and `applyUpdate` ignores a component's `catalogId` below 1.0, as `componentCatalogId` does. Both keep `limits.ts:299` and `:325` true. The alternative accepts a few bytes over `max-data-model-size` per `null` key and the stricter rejection of mixed-catalog chains.
6. **0.18.0 behaviour changes for later rows.** (recommended) Record in AM-001 that `checks` need `valid === true` (G5, G7), that invalid numeric strings render empty with no error (G8), and that nested calls are bounded only by payload depth 50. Each is upstream behaviour that `line-genui` can accept without code.
7. **Size.** (recommended) Record P8's +2,005 B gzipped over 0.16.1 (+9,998 B over 0.14.0) beside R6's +8,000 B, and keep §6.G.1's merge-commit re-run. The spike's +23.7 kB through the `v0_9` barrel argues for keeping the surface on narrow subpaths.
8. **Locators.** (recommended) Re-cite the two moved locators (`data-context.js:410-420`; `basic_components.js:47`, `:299`, `:49-53`) and the `:2204` function-set statement in AM-001, because they are known now. The rest hold at 0.18.0 as written.

## 5. Contradictions and gaps

None of these is R6 round 2's to fix (PROCESS §2).

1. **Phase 2 spec §6.G.1 item 1 vs P2.** "The AM picks between `reportErrorsOnly` with `errorHandler` and dropping one of the session's two paths" (`docs/specs/02-spec-essential-forms.md:2169-2171`). Every option in that set loses a kind of error or miscounts applied messages on 0.18.0 (§2.2). The one shape P2 found without loss, (b′), is outside the set.
2. **`errors.ts` vs 0.15.0+.** "`web_core` errors carry no wire-level JSON Pointer, so the `VALIDATION_FAILED` form is never produced" (`packages/line-genui/src/a2ui/errors.ts:51-53`), and an error "keeps its `web_core` 0.14.0 code" (`:12-13`; Phase 1 spec `:1498`). Since 0.15.0 the reported copy is `VALIDATION_FAILED` with a JSON Pointer `path`, and the session emits it today as `UNKNOWN_ERROR` (P2, P3; `CHANGELOG.md:103`).
3. **`limits.ts` vs `web_core`.** "`DataModel.set` on a copy … gives the model exactly as `web_core` would leave it" (`packages/line-genui/src/a2ui/limits.ts:325`) fails on 0.18.0 for v0.9 `null` writes. "as `MessageProcessor.applyComponentUpdate` applies it" (`:299`) fails since 0.16.0 for a v0.9 component's own `catalogId` (P9). `docs/context/02-g1.md:34` lists the `null` change under fixes, with "`limits.ts` models `DataModel.set`", while P9 shows it breaks the limit check.
4. **Upstream double report of resolution-time expression errors.** One `NodeResolver` reports an expression error twice on 0.14.0 and 0.18.0 (P4). Phase 2 spec §6.G.1's "each rejected message raises exactly one `line-a2ui-error`" does not cover it, because no message is rejected, and no document records it.
5. **Phase 2 spec `:2204` vs P6.** The spec calls the v1.0 `BASIC_FUNCTIONS` "the specification's set". It holds 15 names with `@index` on 0.16.1 and 0.18.0, and the published v1 basic catalog lists 14 (`catalogs/basic/v1/catalog.json` at `36725ee`).
6. **Phase 2 spec §6.G.1 acceptance vs G1's reach.** "In one session with v0.9, v0.9.1 and v1.0 surfaces that send `sendDataModel`, the session's data-model read returns each version's model" (`:2184-2186`). The session rejects `"1.0"` envelopes with `UNSUPPORTED_MESSAGE` (`session.ts:59`; Phase 1 spec `:1486`) until G2, and G2 depends on G1 (`docs/plans/02-tasks-essential-forms.md:65`). G1 can prove the v1.0 part only on a bare processor (P5) or leave it to G2.
7. **Phase 1 spec `:209`.** "seven dependencies" is six on 0.16.0 and later (R1 P1 re-run).
8. **The 0.16.1 drift the context file lists stays live.** Plan `:334` names 0.16.1 as `latest`, and the ledger row G1 (`docs/plans/02-tasks-essential-forms.md:64`) and spec §6.G.1 (`:2161-2187`) name 0.16.1 (`docs/context/02-g1.md`, Spec drift found).
9. **R6 omissions now on record.** R6 §2.6 did not list three 0.16.0-era changes that this round found. `limits.ts` routes by a v0.9 component's own `catalogId` (item 3). `basicCatalog.toJson()` departs from the published v0.9.1 catalog through `List.listStyle` (R1 P6). A `"1.0"` message on a v0.9 catalog throws `CATALOG_ERROR`, not `VALIDATION_ERROR` (R1 P7).
10. **ARCHITECTURE `:1711` inference.** "a bundler drops both … [INFERENCE: unprobed for v1_0]". P11 shows Bun drops Lit for named imports from `@a2ui/web_core/v1_0` and keeps it for `export *`. esbuild stays unprobed, which spec §6.G.2 `:2211-2215` already assigns to G2.

## 6. Open questions for Miguel

1. **Single-report path.** (a), (b), (c), or (b′), the group-level subscription with a silent `catch` (§2.2, §4 item 1)?
2. **Codes.** Whichever path is picked, which codes reach consumers? The 0.14.0 thrown codes (`VALIDATION_ERROR`, `RECURSION_ERROR`, `CATALOG_ERROR`) survive only under (a). Under (b) and (b′) consumers see `RECURSION_LIMIT_EXCEEDED` and `CATALOG_NOT_FOUND`, and for validation either `UNKNOWN_ERROR` or the wire `VALIDATION_FAILED` with `path` (§4 item 2). This re-cites Phase 1 spec `:1498`.
3. **Resolution-time double report.** Accept the upstream double for expression errors, deduplicate it in the session, or report it upstream (§5 item 4)?
4. **`Session.dataModel()`.** Version argument (i), per-family map (ii), or acting surface only (iii) (§2.3)?
5. **v1.0 data-model acceptance.** Does G1 prove the v1.0 part on a bare processor, or does that acceptance move to G2 (§5 item 6)?
6. **`limits.ts`.** Adapt both divergences in G1, or accept them (§4 item 5)?
7. **0.18.0 behaviour for later rows.** Accept strict `valid === true`, silent invalid numeric strings and unbounded call nesting below depth 50 as upstream behaviour (§4 item 6)?
8. **v1.0 function set.** For G2, which list is "the specification's set": `V10_SPEC_FUNCTION_APIS`, the published catalog's 14, or `BASIC_FUNCTIONS` with `@index` (§5 item 5)?
9. **Locators.** Re-cite the moved locators in AM-001, or leave each to its row's first commit (`docs/context/02-g1.md`, Open questions)?

## 7. Sources

All retrieved 2026-12-16.

- `@a2ui/web_core` tarballs 0.14.0, 0.16.1, 0.17.0 and 0.18.0 (`npm pack`), sha256 in the header; 0.18.0 `CHANGELOG.md` sections 0.18.0 (`:1-13`), 0.17.0 (`:15-22`), 0.16.1 (`:24-27`), 0.16.0 (`:29-77`) and 0.15.0 (`:79-120`); `npm view @a2ui/web_core time dist-tags`; `npm view @a2ui/lit dist-tags time` and `@a2ui/lit@0.17.1 dependencies`.
- `@a2ui/web_core` 0.18.0 sources cited by `file:line` in §2: `src/processing/message-processor.js`, `src/processing/message-error-mapper.js`, `src/state/surface-group-model.js`, `src/state/surface-model.js`, `src/state/data-model.js`, `src/resolution/generic-binder.js`, `src/resolution/data-context.js`, `src/validation/payload-validator.js`, `src/validation/integrity-checker.js`, `src/v0_9/basic_catalog/functions/basic_functions.js`, `src/v0_9/basic_catalog/functions/basic_functions_api.js`, `src/common/basic_functions.js`, `src/v0_9/basic_catalog/components/basic_components.js`, `src/v0_9/schema/common-types.js`, `src/v0_9/schema/helpers.js`, `src/v1_0/index.js`, `src/universal/a2ui-lit-element.js`, `src/universal/host.js`, `src/index.js`.
- A2UI repository at `cbaa5ee62c737b50d0695c1e5794d0f648b61dca`: `specification/v0_9_1/json/*` (vendored in `packages/line-genui/__tests__/fixtures/a2ui-v0_9_1/`), `specification/v1_0/json/catalog_definition.json`, `specification/v1_0/json/common_types.json`.
- A2UI repository at `36725eee042da90c526f469f94246f96e16fdc35`: `catalogs/basic/v0_9_1/catalog.json`, `catalogs/basic/v1/catalog.json`, `specification/v0_9_1/docs/a2ui_protocol.md`, `specification/v1_0/docs/a2ui_protocol.md`.
- R2 spike and evidence, `docs/research/assets/01-r2/`.
- `@mdn/browser-compat-data` 8.1.13 (`npm pack`), `api.Element.moveBefore`.
- a2ui-project/a2ui issue #1745: https://github.com/a2ui-project/a2ui/issues/1745
