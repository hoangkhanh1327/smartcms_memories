---
title: config seo
tags:
  - contracts
status: ready
summary: >-
  # Config SEO (Config WebApp → SEO) — API contract (feature web 024 — API +
  web)
links:
  - repos/api.md
  - repos/web.md
updated: '2026-12-02'
---
# Config SEO (Config WebApp → SEO) — API contract (feature web 024 — API + web)

Page `/configs/config-webapp/seo`, `menu_key` = `config-seo` (member DB `cmssmart_admin_menu`, menu_id 32051), table `config_seo` (content DB: only PK `id`, no unique index; `absolute_url` 510, `title`/`seo_title`/`seo_keyword`/`seo_canonical`/`key`/`image` 255, `seo_description` text, `key` NOT NULL). Full contract + differences from the old API: `api/docs/config-seo.md`. Permissions **`config-seo.view|create|update|delete`** (`view` replaces the old shared `config-seo.list`).

## Endpoints (prefix `config-seo`, envelope `{status,result,message,data,errors}`, same URLs as before)
- `GET /config-seo` (`view`) → `data: {items,total}`. Query (all optional, empty = no filter): `url,title,seo_title,seo_keyword,seo_description` (contains), `seo_no_index,status,use_thumbnail` (0|1, **0 is a real filter now**), `page` (>=1), `limit` (1..200). Paginates **only when both page and limit are sent**. Order: UPDATED_AT desc, ID desc. Unknown params are stripped.
- `GET /config-seo/:id` (`view`) → record; **404** "Cấu hình SEO không tồn tại" (old API: 422).
- `POST /config-seo` (`create`) multipart; `PUT /config-seo/:id` (`update`) multipart; `PUT /config-seo/status/:id` (`update`) toggles 1<->0; `DELETE /config-seo/:id` (`delete`). All four return `data: []` (like the old API) with messages "Thêm cấu hình thành công" / "Chỉnh sửa cấu hình thành công" / "Cập nhật trạng thái cấu hình thành công" / "Xóa cấu hình thành công". 404 when the id does not exist.
- Record shape (unchanged, `ID` is a number): `ID, URL, TITLE, SEO_TITLE, SEO_CANONICAL, SEO_KEYWORD, SEO_DESCRIPTION, SEO_NO_INDEX, STATUS, CREATED_USERNAME, CREATED_AT, UPDATED_AT, IMAGE, USE_THUMBNAIL, KEY`.
- `:id` must be a positive integer (400 "Mã cấu hình SEO không hợp lệ").

## Write body (multipart fields + optional file `IMAGE`)
Required (trimmed, non-empty): `URL` (<=510), `TITLE` (<=255), `KEY` (<=255). Optional: `SEO_TITLE`, `SEO_CANONICAL`, `SEO_KEYWORD` (<=255), `SEO_DESCRIPTION` (<=65535), `STATUS`/`SEO_NO_INDEX`/`USE_THUMBNAIL` (0|1, strings '0'/'1' accepted; default 0 on create). `IMAGE`: a new file, or the existing path string (<=255) to keep the image. Update writes only the fields that are sent; ID/CREATED_* from the client are stripped. Validation messages are Vietnamese ("URL không được để trống", "… không được vượt quá N ký tự", "… chỉ nhận 0 hoặc 1") -> 400.

## Traps for the frontend
- **Permissions renamed.** The old list+detail key `config-seo.list` is replaced by `config-seo.view`. `permission-sync` only adds menu rows, it does NOT touch `admin_group.permissions`, so a SQL migration (`config-seo/migration/261202_config_seo_permissions.sql`, append-only, idempotent) adds `view` to every group that has `list` (12 groups on 2026-12-02: 1, 6, 46, 73, 85, 97, 102, 131, 137, 140, 146, 161). Deploy order: permission-sync -> run the SQL -> API -> web 024. Before the SQL runs, every non-Administration group gets 403 on list/detail — show a dedicated message for 403.
- Create/update/status/delete return `data: []` (truthy) — do not expect the saved record; refetch (invalidate the list tag).
- Status filter: `status=0` returns only hidden rows now (stage: 18 hidden, 104 active, 122 total). The old API ignored 0.
- `seo_canonical` is NOT a filter (the old DTO declared it but never applied it).
- Upload folder is fixed at API start-up (year/month); CDN sync failure still saves the record without the new image (warning in API log only).
- Staging data is shared: tests must never write; mock `GET /config-seo` in UI tests.

## Audit
`LogActionService`, `module = menu = 'CONFIG_SEO'` for INSERT / UPDATE / UPDATE_STATUS / DELETE (the old status toggle logged `WEBAPP_SUB_MENU` by mistake).
