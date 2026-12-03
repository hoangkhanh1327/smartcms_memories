---
title: seo url redirect
tags:
  - contracts
summary: >-
  # SEO Redirect (Config WebApp → SEO Redirect) — API contract (feature
  021-seo-url-redirect, API + web)
status: ready
links:
  - repos/api.md
  - repos/web.md
  - contracts/config-seo.md
updated: '2026-12-03'
---
# SEO Redirect (Config WebApp → SEO Redirect) — API contract (feature 021-seo-url-redirect, API + web)

Page `/configs/config-webapp/seo-redirect`, `menu_key` = `config-seo-redirect` (member DB `cmssmart_admin_menu`, level-3 row created by SQL, parent `config-webapp` id 3433), table `seo__url_redirect` (content DB `content_ott`, 42 rows on 2026-12-03). Full contract: `api/docs/config-seo-redirect.md`. Permissions **`config-seo-redirect.view|create|update|delete`**.

## Table
PK is composite `(id, url_from)`, **no unique on `url_from`** (API enforces it). `id` int unsigned auto_increment; `url_from`/`url_to` varchar(255); `type` decimal (301|302, default 301, DB returns a string → API returns a number); `created_username` varchar(255) null; `created_date`/`update_date` datetime null (legacy rows may be null); `public` binary(1): on = the character '1' (0x31), off = the byte 0x00 (real data 2026-12-03: 38 rows '1', 4 rows 0x00, none '0'); API returns a boolean, only '1' is true; writes true → '1', false → 0x00. No "updated by" column.

## Endpoints (prefix `config-seo-redirect`, envelope `{status,result,message,data,errors}`, messages are Vietnamese)
- `GET /config-seo-redirect` (`view`) → `data: {items,total}`. Query (optional, empty = no filter): `url_from`, `url_to` (contains), `type` (301|302), `public` (true|false|1|0; **false is a real filter**, matches every value other than '1', 0x00 included), `page` (>=1), `limit` (1..200). Paginates **only when both page and limit are sent**. Order `id` desc.
- `GET /config-seo-redirect/:id` (`view`) → record; 404 "Cấu hình SEO redirect không tồn tại". `:id` not a positive integer → 400.
- `POST /config-seo-redirect` (`create`) JSON → `data` = saved record. `PUT /config-seo-redirect/:id` (`update`) JSON → `data` = saved record. `DELETE /config-seo-redirect/:id` (`delete`, **hard delete**) → `data: []`. No separate status endpoint: toggle `public` through PUT. No import/export.
- Record JSON: `id` (number), `url_from`, `url_to`, `type` (number), `public` (boolean), `created_username`, `created_date`, `update_date`.

## Request body (POST/PUT)
`url_from`, `url_to` required, <= 255. Normalized: trim, strip every leading/trailing `/`, case and query string preserved. **Relative paths only**: absolute URLs (`http:`, `https:`, `//host`, `javascript:`...) rejected; a lone `/` becomes empty → rejected (no redirect from/to the home page). `type`: 301|302 (numeric string accepted), missing/empty → 301. `public`: boolean (also 'true'/'false'/'1'/'0'), missing/empty → true. Server ignores `id`, `created_*`, `update_date` from the client; `created_username` comes from the token; dates set by server (update only changes `update_date`).

## Business rules / errors
- 409 "URL nguồn đã tồn tại": `url_from` equals another row's (case-insensitive, MySQL collation); on update the row itself is excluded; `url_from` may be edited.
- 400: `url_from` == `url_to` (case-insensitive); A→B→A loop (any length); chain longer than 10 hops or entering an existing loop. Loop check only walks **enabled** (`public=true`) rows; a new disabled row is not loop-checked; on update the row's own old edge is excluded.
- 404 when the id does not exist.
- Legacy rows (e.g. `url_from` starting with `/` or `http…`) may be rejected when edited — the FE must show the API message; data is not auto-fixed.
- Accepted risk: duplicate/loop checks are check-then-write (no DB constraint) → race if two people write at once.

## Audit
`LogActionService`, `module = menu = 'CONFIG_SEO_REDIRECT'`, written synchronously before the response (INSERT after; UPDATE before+after; DELETE before). A logging failure is logged and does not fail the operation.

## Deploy
`permission-sync` adds only level-4 permission rows (not the level-3 menu row, not `admin_group.permissions`). Two SQL files in `config-seo-redirect/migration/` (member DB `ott`, written but **never auto-run**, idempotent): `261203_config_seo_redirect_menu.sql` (level-3 menu row; alternative: create it by hand in the Menu config screen) and `261203_config_seo_redirect_permissions.sql` (menu token ← groups with `config-seo`; `.view` ← `config-seo.view` or `.list`; `.create|.update|.delete` ← same-named `config-seo` key; 12 groups today). Syntax verified with `EXPLAIN` only. **Order:** run both SQL files together with the API deploy, then permission-sync, then deploy web. Before that, every non-Administration group gets 403.

## Not verified
Consumer of the table (public web) and whether it caches are unknown (no repo in ~/projects reads it); the feature does not invalidate any cache — ask the public-web owner before release. Insert/update/delete were never run against the shared DB (mocks only); GET list/filters are smoke-tested in T11.

## Cập nhật 2026-12-03 — url_from là danh sách nhiều URL (Q11)
- `url_from` có thể chứa nhiều URL nguồn ngăn bằng ',' cùng chuyển về một `url_to` (dữ liệu cũ id 26–29). Mọi quy tắc chạy theo từng phần tử.
- Lưu: tách theo ',', chuẩn hóa từng phần tử (trim, bỏ / đầu-cuối), bỏ rỗng và trùng không phân biệt hoa/thường, ghép lại bằng ',' không khoảng trắng; tối đa 255 ký tự trên chuỗi lưu. `url_to` luôn một URL.
- 409 khi một phần tử đã nằm trong url_from của dòng khác (FIND_IN_SET): "URL nguồn \"x\" đã tồn tại (cấu hình #id)". 400 khi một phần tử == url_to; vòng lặp khi chuỗi từ url_to quay lại bất kỳ phần tử nào.
- Web: ô nhập mỗi URL một dòng (cũng nhận dấu phẩy); danh sách hiển thị mỗi URL một dòng.
- Còn mở: bên đọc bảng có tách theo ',' như giả định không (Q8).
