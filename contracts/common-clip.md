---
title: common clip
tags:
  - contracts
summary: '# Common Clip (`/ceeshow/common_clip`)'
status: draft
updated: '2026-12-03'
---
# Common Clip (`/ceeshow/common_clip`)

Bảng `COMMON_CLIP` (DB_CONTENT). `products.clip_id` trỏ vào `COMMON_CLIP.ID`. Màn web: `/configs/common/common-video` (feature 025).

## Endpoint và quyền (`menu_key = config-common-video`)

| Method + path | Quyền | Ghi chú |
|---|---|---|
| `GET /ceeshow/common_clip` | `config-common-video.list` | `page`, `limit` (mặc định 30), lọc `title`, `type`, `content_type_id`; trả `{ items, total }` |
| `GET /ceeshow/common_clip/:id` | `config-common-video.detail` | |
| `POST /ceeshow/common_clip` | `config-common-video.create` | multipart: `TITLE`, `PATH`, `TYPE`, `CONTENT_TYPE`, `CLIP_VER_POSTER_FILE`, `CLIP_HOR_POSTER_FILE` |
| `PUT /ceeshow/common_clip/:id` | `config-common-video.update` | cùng body; đổi `PATH` đặt lại `SYN_CDN` và gửi lại CDN |
| `DELETE /ceeshow/common_clip/:id` | **`config-common-video.delete` (mới)** | trước đây không có khoá |
| `PUT /ceeshow/common_clip/synCDN/:id` | **`config-common-video.resend` (mới)** | body `TITLE`, `PATH`; trước đây không có khoá |
| `GET /ceeshow/common_clip/all` | (không khoá) | giữ nguyên |
| `GET /ceeshow/common_clip/getLinkPlay` | (không khoá) | **bị `GET :id` che, không bao giờ tới handler**; `CeeShow/.../MovieSeriesTable.tsx` còn gọi. Lỗi sẵn có, ngoài phạm vi feature 025 |

Tên quyền bất biến sau khi đã cấp (ADR 0004 R4): 4 tên cũ giữ nguyên; `delete`/`resend` là mới. Định nghĩa ở `src/modules/content/ceeshow/common-clip-permissions.ts`, khoá bằng spec `common-clip-permissions.contract.spec.ts`.

## Dữ liệu

- `SYN_CDN`: 0 chưa gửi, 1 đã gửi CDN, 2 đã đồng bộ, 3 lỗi. `TYPE`: 1 Giới thiệu gói cước, 2 Clip quảng cáo, 3 Clip quốc hội.
- `PROFILES` là **chiều cao điểm ảnh giảm dần** (vd `"1080,720,480,360,240,144"`), không phải mã chất lượng 1–8 của Movie/VOD; có thể `null`.

## Migrate quyền (chưa chạy)

`src/modules/content/ceeshow/migration/261203_common_clip_permissions.sql` — thêm `delete` và `resend` cho nhóm đang có `update` (idempotent, chỉ thêm, không xoá khoá nào). `permission-sync` không đụng `admin_group.permissions`.

**Thứ tự deploy:** chạy SQL cùng lúc deploy API mới. Nhóm chưa migrate (trừ Administration, group_id 1) sẽ bị **403 ở Xóa / Gửi lại CDN**; list/detail/create/update không đổi.
