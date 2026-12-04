# RankMath SEO — Tối ưu tiêu đề, mô tả, từ khóa

Quy ước chung của nhóm: tham số `post_id` (number, bắt buộc) và `post_type` (`post` | `page`, mặc định `post`).

## wp_rankmath_get_seo
Lấy dữ liệu SEO RankMath của bài viết/trang: tiêu đề SEO, mô tả SEO, từ khóa 1 chính + 4 phụ.

- Tham số: `post_id` (bắt buộc), `post_type`.
- **Trả về**: `{ status, data: { postId, postType, title, description, primaryKeyword, secondaryKeywords, focusKeywordsRaw, canonicalUrl, robots, metaRaw } }`.
- `focusKeywordsRaw` là chuỗi gốc dạng `"khoa chính, khoa phụ 1, khoa phụ 2"`.

## wp_rankmath_update_seo
Cập nhật toàn diện trong một lần gọi.

| Tham số | Kiểu | Mô tả |
|---------|------|-------|
| `post_id` | number | Bắt buộc |
| `post_type` | `post` \| `page` | Mặc định `post` |
| `title` | string | Tiêu đề SEO (khuyến nghị 50–60 ký tự, chứa Focus Keyword) |
| `description` | string | Meta description (khuyến nghị 120–160 ký tự, chứa CTA) |
| `primary_keyword` | string | Từ khóa chính |
| `secondary_keywords` | string[] (tối đa 4) | Từ khóa phụ (LSI) |
| `canonical_url` | string (URL hợp lệ) | Canonical tùy chỉnh |

- Chỉ truyền trường cần đổi. Nếu chỉ truyền `secondary_keywords`, tool đọc từ khóa chính hiện tại để gộp lại.
- Trả về: `{ status, message, data: { postId, postType, title, description, primaryKeyword, secondaryKeywords, focusKeywordsRaw } }`.

## wp_rankmath_set_title
Cập nhật riêng tiêu đề SEO (`rank_math_title`).

- Tham số: `post_id`, `post_type`, `title` (string, bắt buộc, 1–120 ký tự, khuyến nghị 50–60 có chứa Focus Keyword).

## wp_rankmath_set_description
Cập nhật riêng mô tả SEO (`rank_math_description`).

- Tham số: `post_id`, `post_type`, `description` (string, bắt buộc, 1–320 ký tự, khuyến nghị 120–160, chứa Focus Keyword và CTA).

## wp_rankmath_set_keywords
Cập nhật bộ từ khóa: **đúng 1 chính + tối đa 4 phụ**.

| Tham số | Kiểu | Bắt buộc |
|---------|------|----------|
| `post_id` | number | ✅ |
| `post_type` | `post` \| `page` | — (mặc định `post`) |
| `primary_keyword` | string (≥1 ký tự) | ✅ |
| `secondary_keywords` | string[] (tối đa 4) | — |

- `secondary_keywords` quá 4 phần tử sẽ bị từ chối validation.
- Trả về: `{ status, message, data: { postId, postType, primaryKeyword, secondaryKeywords, focusKeywordsRaw } }`.

> `wp_rankmath_set_title` / `wp_rankmath_set_description` trả về bài viết đã lọc theo whitelist `rankmath` (xem `response-format.md`).
