---
title: service vmp
tags:
  - contracts
summary: >-
  # Service VMP ("Service VMP" / nhóm dịch vụ VMP) — API contract (feature web
  023 — API + web)
status: ready
links:
  - repos/api.md
  - repos/web.md
  - contracts/service.md
updated: '2026-11-30'
---
# Service VMP ("Service VMP" / nhóm dịch vụ VMP) — API contract (feature web 023 — API + web)

Page `/business-rule/service-vmp`, `menu_key` = `service-vmp` (member DB `cmssmart_admin_menu`, menu_id 49607), table `service_vmp` (member DB `ott`: `id int unsigned`, `name varchar(100)` utf8, no unique index). Permissions **`service-vmp.view|create|update`** (no delete; grant manually before deploy). Full contract + CMS1 mapping: `api/docs/service-vmp.md`. Scope is **migration: CMS1 semantics kept** (list / add / edit `name`) except documented fixes. No SP/trigger/routine touches this table.

## Endpoints (prefix `service-vmp`, envelope `{status,result,message,data,errors}`)
- `GET /service-vmp` → `[{id,name}]` ordered by id, **no permission name** (login only) — shared lookup for UserTeam, Product, ProductPlugin (`selectQueries.getServiceVmpOptions`, `ServiceVMPSelect`). Same URL + shape as before.
- `GET /service-vmp/:id` (`service-vmp.view`) → `{id,name}`; 404 "Service VMP không tồn tại" (old API returned null).
- `POST /service-vmp` (`service-vmp.create`) body `{name}` → `{id,name}`.
- `PATCH /service-vmp/:id` (`service-vmp.update`) body `{name}` → `{id,name}`; unchanged name = no write, no audit.
- `:id` must be a positive integer (400 "Mã Service VMP không hợp lệ"). Unknown body fields are stripped (whitelist). **No DELETE** (`service_vmp_id` is referenced by products, user_team, content_type, type_device).

## `name` rules (same on FE with Yup)
Trim; required; ≤ 100 chars; no characters outside the BMP (emoji — column is 3-byte utf8). Duplicate (case-insensitive, accent-sensitive; self excluded on update) → **409** "Tên Service VMP đã tồn tại". Duplicate check is in code only (no unique index, shared DB) — two simultaneous requests can both pass. Messages: "Tên Service VMP không được để trống" / "phải là chuỗi" / "không được vượt quá 100 ký tự" / "chứa ký tự không được hỗ trợ (ví dụ emoji)".

## Traps for the frontend
- Old keys `service-vmp-index.*` were never granted to any group (checked 2026-11-30), so permissions were **renamed** (clarify Q7). Before deploy: run permission-sync, then grant `service-vmp.*` to groups 73, 131, 161 (group 1 always passes). Until granted, create/update/detail return 403 for them — as they did before.
- `GET /service-vmp` (lookup) is now open to any logged-in user; do not rely on it for permission checks.
- Staging table is empty (0 rows) — list must render an empty state; mock data in UI tests; tests must never write (shared DB).
- Edit screen: 404 on `GET :id` means the record vanished; 409 on POST/PATCH should show under the name field.
- Product screen already reads `?service_vmp_id=`: link rows to `/business-rule/products?service_vmp_id=<id>` (CMS1 linked to its Product page the same way).
- Deploy order: permission-sync → grant permissions → API → web 023.

## Decisions recorded after code-review (clarify Q8, 2026-11-30)
- Duplicate name check: case-insensitive but **accent-sensitive** ("Goi" ≠ "Gói"), no Unicode NFC/NFD normalisation; it cannot use an index (table is tiny).
- `PATCH` with an unchanged name: no write, no audit, returns the existing record (the web editor skips the request too).
- Audit INSERT stores `data_backup = null` (old API stored `''`).
- Web shows a dedicated message for 403 (group lacks `service-vmp.*`); E2E blocks every non-GET request to any host other than the web dev server.
