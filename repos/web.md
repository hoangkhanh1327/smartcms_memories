---
title: smartcms web — Frontend repo
tags:
  - repo
  - frontend
  - react
  - mantine
summary: >-
  SmartCMS Admin — the CMS web panel. React 18 + Vite SPA, Redux Toolkit + RTK
  Query, Mantine 7 for new UI over a large Kendo React legacy. Consumes
  api-smart-cms. Local machine cannot run a full build/typecheck.
status: ready
links:
  - architecture/decisions/0002-frontend-mantine-design-system.md
  - conventions.md
  - architecture/decisions/0003-frontend-shared-tables-tanstack.md
  - contracts/content-edit.md
  - contracts/content-media-upload.md
  - contracts/product-plugin.md
  - contracts/service.md
  - contracts/userteam.md
  - contracts/service-vmp.md
updated: '2026-11-30'
---
# `smartcms` web — Frontend

**Path**: `/home/khanhth/projects/admin2/web` · **Git**: `git@gitlab.mytv.vn:cms/smart-cms/web.git`
**Role**: SmartCMS Admin — the back-office web panel that consumes `api-smart-cms`.

Pure client-side SPA; there is **no server code in this repo**. The `package.json` `name` is still
`elstar` (the admin template it was forked from) — the project is *smartcms*, not elstar.

Audience: internal admins and editors managing VOD/media content (movies, music clips, comics,
content segments, bundles) plus system-level display configuration. **UI language is Vietnamese**
(a constitution Non-Negotiable) — page titles, labels and validation messages are written in
Vietnamese even though code identifiers are English.

## Stack

- **React 18.2** + **TypeScript 4.9.5** (old — see the trap below), built by **Vite 4**.
- **Redux Toolkit 1.9** + `react-redux` 8 + `redux-persist` — slices for UI state, **RTK Query**
  for server state. Reducers are injected **lazily per view** (`injectReducer`), never registered
  in the global `rootReducer.ts`.
- **react-router-dom 6.30**, routes declared in a config tree (see below), views `lazy()`-loaded.
- **axios 1.3** + `axios-retry` behind a service layer. No component calls `fetch`/axios directly.
- **UI**: **Mantine 7.17** for all new work; **Kendo React 4.x** (399 files) and `twin.macro` are
  maintain-only legacy — see
  [ADR 0002](../architecture/decisions/0002-frontend-mantine-design-system.md).
- **TailwindCSS 3.3** — not just styling: it is the **token source** (colors, control sizes,
  breakpoints) documented in `docs/design-system.MD`, and Mantine's theme is derived from it.
- Forms: `@mantine/form` + `mantine-form-yup-resolver` (new) / **Formik** + Yup (legacy).
- Also present: Bitmovin player + hls.js/video.js, ApexCharts + Recharts, `@dnd-kit`,
  `@tanstack/react-table` + `react-virtual`, exceljs/xlsx export, TinyMCE + Quill + TipTap.
- Tests: **vitest 0.34** (pure functions only, `npm run test:unit`, run one file at a time) and
  **Playwright** e2e (`npm run test:e2e`, config `e2e/playwright.config.ts`). Both added by
  feature 008.

## Repo layout

```
src/
  modules/<domain>/<Feature>/   # feature code — 16 domains: content, configs, administration,
                                # auth, bundle, businessRule, HST, log, partnerManagement,
                                # player, recommendation, search, statistics, common, …
  services/                     # global API layer — BaseService, ApiService, RtkQueryService, …
  store/                        # root store, rootReducer, injectReducer, auth/theme/base slices
  components/{shared,ui,custom,common,layouts,route,template,player}
  configs/                      # app.config, mantine.theme, routes.config/, navigation.config/
  @types/  constants/  utils/  assets/
e2e/                            # Playwright: tests/, support/, playwright.config.ts
```

**Per-module internal layout** (uniform across modules):

```
<Feature>/
  @types/      # <entity>.types.ts + <entity>Services.types.ts
  services/    # api* functions — always through ApiService, never axios
  stores/      # <module>Slice.ts + <module>Queries.ts + <module>Reducer.ts
  views/       # route-level pages — thin: injectReducer, document.title, render
  providers/   # dialog-state context providers
  components/{lists,forms,dialogs,selects,editors,uploads}
  utils/  constants/  docs/
```

**Routes live outside the module**, in a parallel config tree:
`src/configs/routes.config/configs/<module>/<module>Route.tsx`, each default-exporting a `Routes`
array of `{ key, path, component: lazy(...), meta }`. `meta.pageContainerType: 'gutterless'` for
full-width list/report screens; `'default'` + `meta.header` (Vietnamese title) for create/edit forms.

**Reference module**: `src/modules/configs/referral` — the newest and the one to copy for structure,
Mantine usage, and RTK Query typing.

## API layer — the one contract to get right

`src/services/BaseService.ts` installs `interceptors.response.use((response) => response.data)`.
**Every axios call therefore resolves to the HTTP body, not an `AxiosResponse`.** `ApiService.ts`
then does `resolve(response as Response)` — which *looks* like an unwrapping bug and is not.

So for `ApiService.get<GetXResponse>(url)` where `GetXResponse = CommonDataResponse2<T>`
(`src/@types/common.ts`):

- the resolved value **is** the envelope `{ status, result, message, data }`
- and `res.data` **is** `T` — the real payload

That is why every service call site reads `res.data` and gets the entity directly. Do not "fix" one
by adding another `.data`. Consequence for RTK Query: the endpoint's result generic is the **inner**
payload — `build.mutation<ReferralCampaign, CreateReferralCampaignRequest>` for a service returning
`CommonDataResponse2<ReferralCampaign>`, with `queryFn` returning `{ data: res.data }`. Reference:
`stores/referralCampaignQueries.ts`.

`ApiService.fetchData` is the exception — it is typed `Promise<AxiosResponse<Response>>`, which the
interceptor makes untrue. Prefer the verb helpers (`get`/`post`/`patchFormData`/…).

Other API-layer facts:
- Auth: JWT read from the `redux-persist` blob in `localStorage` and sent as a Bearer header; a
  `401` response dispatches `signOutSuccess()` from the interceptor.
- Base URLs come from `import.meta.env.VITE_*` via `src/configs/app.config.ts` — several distinct
  backends (`apiUrl`, `apiGatewayUrl`, `apiRealtimeUrl`, `apiUrlShort`, `apiWebappUrl`) plus three
  CDN hosts. There is more than one API host; check which service module you are in.
- Per-endpoint timeout overrides live in `src/services/customTimeoutConfig.ts` (default 120 s).

## Build, deploy, CI

- Dev: `yarn start` (Vite dev server). Build: `yarn build:{stag,stag2,pilot,prod}` — mode-specific
  `.env.*` files. Output goes to `build/`, served by `pm2 serve ./build <port> --spa`.
- GitLab CI (`.gitlab-ci.yml`) has a single `deploy` stage, one job per branch
  (`stage`, `stage_v2`, `hotfix/*`), each running a script in `bash/`. **No test or lint job runs
  in CI** — the vitest / Playwright suites are local-only.

## Traps on this machine — read before running anything

1. **A full `tsc --noEmit` or `vite build` OOMs here.** The local machine lacks the RAM, even at
   `--max-old-space-size=6144`. Do not reach for `yarn build` as a verification step.
   **Working recipe** — a *module-scoped* tsc run succeeds at only 2048 MB and is fast enough to use
   as a real regression net:

   ```bash
   # scoped.json extends the repo tsconfig, overriding include[] to just the paths you touched
   node --max-old-space-size=2048 node_modules/typescript/lib/tsc.js -p /path/scoped.json \
     2>&1 | grep -v '^node_modules/'
   ```

   Add `--noUnusedLocals --noUnusedParameters` (neither is on in the repo config) to catch dead
   imports. The `grep -v` matters: `@mantine/core`'s `.d.ts` files always produce parse errors under
   TypeScript 4.9.5 and are not yours. A separate TypeScript 5 install (outside the repo) checking
   single files gives real Mantine prop types.
2. **That parse failure means Mantine props degrade to `any`** — a scoped tsc run passes even with
   an invented prop. It verifies *your* code's types, never Mantine prop correctness. Check those
   against `node_modules/@mantine/*/lib/**/*.d.ts`, and **do not** use `mantine_llm.txt`: despite
   what the repo's own rules and the prompt hook say, it is only a list of doc URLs. See ADR 0002.
3. **`npx eslint` fails immediately** — `.eslintrc.cjs` references `eslint-plugin-prettier`, which
   is not installed.
4. The Vite **dev server** runs fine (~1 s startup): `npx vite --port <n> --strictPort`. Playwright
   e2e runs against the local dev server + local API; credentials live in `e2e/.env.local`
   (never commit or print them). Content edit specs intercept every write with `page.route`, so
   only reads hit the backend.
5. `jq` is not installed on this machine (same as the API repo). Use `node` or `/usr/bin/python3`.

## In-repo agent framework

This repo runs **ai-framework**: `AGENTS.md` is the canonical entry point, `.ai/core/*.md` holds the
derived docs (`constitution.md` is ratified and **written in Vietnamese**, v0.3.0), `.ai/decisions/`
holds in-repo ADRs, `.ai/features/NNN-*/` holds the per-feature
brainstorm→clarify→plan→tasks lifecycle. Claude Code skills live in `.claude/skills/`.
A `.codegraph/` index exists — `codegraph query -p <repo> <term>` beats grepping blind.

Frontend coding conventions are in `conventions.md` Part 3; the design-system decision is
[ADR 0002](../architecture/decisions/0002-frontend-mantine-design-system.md).

## Data tables — `shared/tables`, and `custom/DataTable` is frozen

Added 2026-09-04, see [ADR 0003](../architecture/decisions/0003-frontend-shared-tables-tanstack.md).

`src/components/shared/tables` is a **TanStack Table v8 + TanStack Virtual** rebuild of the Kendo
Grid wrappers, exporting `NormalTable`, `SelectableTable`, `EditableTable`, `SortTable`, `SpanTable`,
`TreeTable` plus `DataTableCore` and the `CommonTableColumnProps` / `TableCellProps` /
`TablePageChangeEvent` type family from one barrel: `@/components/shared/tables`. Its `README.md`
holds the authoritative old→new symbol mapping and the list of deliberate behaviour changes.

**`src/components/custom/DataTable` is frozen** — not edited, not extended, not chosen for new work;
it only serves screens not yet migrated. ~870 files still import it and ~3,095 `renderCell`
callbacks return raw `<td>` elements, which is exactly why the contract was kept identical: a screen
migrates by changing imports, and a `renderCell` returning a `<td>` still works (the element is
adopted as the cell, with frozen-column class/offsets merged in). Kendo packages and
`@progress/kendo-theme-default/dist/all.css` (imported at `src/App.tsx`) stay until the last screen
moves.

So the "Also present: `@tanstack/react-table` + `react-virtual`" line in the Stack section above is
no longer incidental — it is the table stack. `src/modules/configs/referral` already imports from
`@/components/shared/tables`; copy it rather than an older list screen.

## Content edit pages — shared frame (feature 008)

VOD / Movie / Music Clip create+edit pages use `src/components/shared/contentEdit/` and the
neutral JSON contract (`contracts/content-edit.md`); images upload per slot via
`contracts/content-media-upload.md` and are sent with `MEDIA_TOKENS`.

- Frame: `ContentEditLayout` (SectionNav + two columns + sticky `ClassificationPanel` with
  `CateCheckboxTree` / `ServiceCateTreeSelect` / `HiddenDeviceTreeSelect`), `EditFooter` (dirty
  state, "Thao tác khác" menu), `useLeaveGuard`, `ImageSlotField`, `DescriptionFields`.
- Shared sections: `MediaSection` (VOD/Movie), `BusinessSection`, `ContentTags`, `QualityField`;
  sub-tables `TrailerSection` (RTK Query `trailerQueries`, routes `content/trailers/{kind}`),
  `subTables.ts`, `subTables/BestcutForm.tsx`. Series services call `content/series/{kind}`.
- Form ↔ contract: `formValues.ts` (`toFormValues`, `buildSubmitBody`, `toContractDate`,
  `toPickerDate`) + `diffValues` — PATCH sends only changed fields, cleared fields as `null`.
- Per module (identical layout): `<Module>/Info/components/form/<X>Form.tsx`, `sections/*`,
  `<x>FormValues.ts` (+ `.test.ts`); views `add` / `edit`. Movie/VOD short forms share
  `ShortV2/Info/components/Form/ContentShortForm`.
- `DescriptionEditor` (Quill) emits changes only when `source === 'user'`, otherwise the form is
  dirty on open. Yup fields that may be `null` from the API need `.nullable()`.
- E2E: `e2e/support/contentEdit.ts` `defineContentEditSuite(test, config)` drives
  `e2e/tests/{vod,movie,music-clip}-edit-form.spec.ts`.

## Product ("Gói cước") module — rewritten 2026-11-18 (feature 019)
- `src/modules/businessRule/Product`: Mantine + `shared/tables` (NormalTable/SortTable), `@mantine/form` + Yup. Service layer `services/product.service.ts` is the only API boundary (contract: `contracts/product.md`); one RTK `createApi` (`rtkProductApi`, already registered — do not add another, see createApi limit).
- List/filters live in the URL (`status=0` is a valid filter); sub-views `manage-module|manage-user-team|manage-service/:id`, `config-upgrade-package?product_id=`; routes in `configs/routes.config/businessRule/product.route.tsx`.
- Promoted to `shared/selects`: `ProductBusinessTypeSelect`, `ProductTypeSelect` (used by Product + ProductPlugin). Other selects stay module-local (1 consumer).
- Wizard `/products/package-configuration` kept (step 1 reuses `ProductForm`; steps 2–5 are UserTeam/Service Formik forms, untouched).
- Verified: vitest (58 unit tests), TS5 scoped tsc, Playwright `e2e/tests/product-list.spec.ts` (mocked API). Not verified: create/edit form and sub-views against a real API.

## Product Plugin module — rewritten 2026-11-23 (feature 020)
- `src/modules/businessRule/ProductPlugin`: Mantine + `shared/tables`, `@mantine/form` + Yup; contract in `contracts/product-plugin.md`. Views are kebab-case and thin: `list|add|edit|manage-service|manage-channel|assign-channel`; routes unchanged (`product-plugin.route.tsx`).
- External consumers keep working because these names were kept: `store/productPluginQueries` (`useGetActivePluginProductsQuery`, `GET /product-plugin?limit=-1`), `services/productPlugin.service` (`apiGetProductPluginListCms`), `@types/productPlugin.types` (`IProductPlugin`, now a superset). One RTK `createApi` (`rtkProductPluginApi`).
- List filters live in the URL (`status=0` valid); channel filters too (`tvod=0` valid). Quick-edit/assign forms block the API call on invalid input (Yup).
- Assign channels uses shared `ChannelTransferList`; the right side = channels with `isactive=1`; everything else is turned off on save; TVOD/TSTV (default 3/120) only apply to newly added channels (SP behaviour).
- Logo upload kind `PRODUCT_PLUGIN` added to `shared/contentEdit` (`content/media-upload/product-plugin`, slot `product_bundle_logo`). `ConfirmModal` moved to `shared/contentEdit/dialogs` (Product + ProductPlugin).
- No web code calls the deprecated service/channel endpoints any more, so API task T13 can drop them.
- Verified: vitest 35 tests (services, slice, utils), TS5 scoped, Playwright `product-plugin-list` + `product-plugin-channel` (mocked API, 8 cases). Not verified in a browser against real API: add/edit form, service picker, and the 5 outside screens that read `/product-plugin`.

## Service module — rewritten 2026-11-25 (feature 021)
- `src/modules/businessRule/Service`: Mantine + `shared/tables` + `@mantine/form`/Yup; contract `contracts/service.md` (API feature 019). Routes in `service.route.tsx`: `''|/add|/edit/:id` kept, new `/view/:id`, `/assign-channel/:id`, `/compare?one=&two=`.
- Reuses the existing RTK instance `rtkServiceApi` (no new createApi). Kept names for outside consumers: `useGetServicesPayQuery`, `useGetServicesByTypeQuery`, `useCreateServicesMutation`, `apiGetServiceByType`, `apiGetServicePay`, types `IService`/`IServicePay`.
- Promoted to shared: `shared/inputs/ChannelFilterBar` (ProductPlugin now uses it), `shared/selects/{ProviderSelect,ServicePaytvSelect,AreaLookupSelect}` backed by `selectQueries` tags `ProviderOptions`/`ServicePaytvOptions`/`AreaOptions`. `AreaLookupSelect` is named so as not to clash with legacy `custom/Select/AreaSelect`.
- `EditFooter` disables Save while the form is pristine — e2e must change a field before clicking Save.
- E2E against local api: `web/.env.local` points to stage api, which lacks 019 endpoints; start web with `VITE_API_URL=http://localhost:5070/api/v1/cms-api/` (skill run-local-e2e).
- Verified: vitest 83 tests, TS5 scoped, Playwright `business-rule-service.spec.ts` 7/7 Chromium desktop+mobile on real local api. Not verified: Firefox; write flows in the browser (shared stage DB).

## User Team module — rewritten 2026-11-26 (feature 022)
- `src/modules/businessRule/UserTeam`: Mantine + `shared/tables` + `@mantine/form`/Yup; contract `contracts/userteam.md` (API feature 020). Routes in `userTeam.route.tsx`: `''|/add|/edit/:id` kept; new `/view/:id` (info card + tabs Kênh / Dịch vụ theo loại / Danh mục, tab in `?tab=`, service/subject type in `?type=`), `/assign-channel/:id`, `/compare?one=&two=`. Old `/channel|service|subject/:id` -> `views/legacy-redirect` (reads `useParams`; RR 6.30 `<Navigate>` does not fill `:id`).
- Reuses RTK instance `rtkUserTeamApi` (no new createApi). Kept for Product: default store export, `useGetUserTeamQuery({page,limit:-1})` (legacy `GET /user-team`), `useCreateUserTeamMutation`, type `IUserTeam`. Every team write invalidates `TEAM_WRITE_TAGS` (lookup + manage list + detail).
- Decisions (W1–W7): service tab = one content type at a time (Kênh type 1 excluded) with SelectableTable + Save (final set); assign = `ChannelTransferList` right side is the FINAL set, inactive team rows show badge "Đang tắt" and are reactivated, client-side confirm summary (add/reactivate/remove), new-channel TVOD/TSTV default team value or 7/120; compare copy-all confirms by typing target team NAME (teams rarely have codes); subject tab replicates CMS1 jquery.tree check semantics in `applyCms1Check`; Net/Flexi sync shows a host-error modal when not ok.
- Promoted to shared: `tables/tableCells` (ALIGN_*, orDash, dateCell), `utils/yupRules.wholeNumber`, `selects/{lookupOptionFilters,areaCodes,AreaLookupMultiSelect}`, `NumberLookupSelect.excludeValues`, `ChannelTransferList` item `badge` (Badge must be `shrink-0`: Firefox narrow viewport collapsed it to 0 px). Deleted `custom/Select/UserTeamSelect` (unused).
- Web no longer calls these API endpoints (API may drop in a separate feature; Channel screen `content/Channel/Info` and product-legacy `GET /user-team/:productId` still use their own paths): get-user-team-channel, get-tvod-options/:id, get-tstv-options/:id, update-user-team-channel-status, update-user-team-channel, delete-user-team-channel:id, get-user-team-service, update-user-team-service, get-detail/:id, get-user-team-subject, delete-user-team-subject/:id.
- Env gotchas: web node_modules lacks `eslint-plugin-prettier`/`eslint-config-prettier` (lint with a temp config without them); a combined TS5 check over ~90 files needs `--max-old-space-size=3584` (default heap OOMs); in e2e, click hover-only ChannelTransferCard "+" is unreliable — use "Chọn tất cả".
- Verified: vitest 25 files, TS5 combined (negative control), Playwright `business-rule-user-team` (6 mocked cases) + `business-rule-service` on Chromium and Firefox, desktop + mobile, writes blocked.

- `src/modules/businessRule/ServiceVMP` (feature 023, route `/business-rule/service-vmp[/add|/edit/:id]`): rewritten on Mantine + `shared/tables` `NormalTable` + `@mantine/form`/Yup; contract `contracts/service-vmp.md`. No delete (dialog/Formik/slice/provider removed); list is not paginated (CMS1 has none) and ID/name link to `/business-rule/products?service_vmp_id=`. Reuses the existing RTK instance `rtkServiceVMPApi` (no new createApi); kept names for outside consumers: `useGetServicesVMPQuery` (returns the whole `{data: IServiceVMP[]}`), `useGetServicesVMPDetailQuery`, `useCreateServicesVMPMutation`, `useUpdateServicesVMPMutation`, `IServiceVMP`, default export. Create/update dispatch `selectQueriesApi.util.invalidateTags([{type:'ServiceVmpOptions'}])` so the shared lookup refreshes. Utils: `serviceVMPForm.ts` (Yup: trim, required, ≤100, no emoji — column is 3-byte utf8), `serviceVMPErrors.ts` (403 message + 400/409/422 → field error), `serviceVMPList.ts` (paths). Editor `ServiceVMPEditor` owns query/mutation; views are thin. E2E `e2e/tests/business-rule-service-vmp.spec.ts` (6 mock + 2 real GET-only, writes blocked) passes on Chromium + Firefox, desktop + mobile. Stage table `service_vmp` is empty — mock data in UI tests. Pending before deploy: permission-sync + grant `service-vmp.*` to groups 73/131/161.
