---
name: wordpress-mcp-tools
description: Use when gọi, chọn hoặc tham số hóa bất kỳ MCP tool `wp_*` của server wordpress-mcp (quản lý bài viết, trang, media, chuyên mục/tag, SEO RankMath, hệ thống) — tra cứu danh sách tool, tham số, trường trả về và cách dùng fields/render_mode. Triggers: wp_post_*, wp_page_*, wp_media_*, wp_category_*, wp_tag_*, wp_rankmath_*, wp_user_me, wp_system_info, fields, render_mode, image prompts, alt_text, focus keyword.
---

# WordPress MCP Tools Reference

MCP server `wordpress-mcp` (npm: `wordpress-mcp-nodejs`) cung cấp 30 tools `wp_*` chia 6 nhóm. Tài liệu này là nguồn tra cứu duy nhất cần thiết khi gọi tool — không cần đọc code.

**Nguyên tắc dùng:**

1. Tra nhóm tool trong bảng dưới → đọc file reference tương ứng trong `references/` để lấy đầy đủ tham số và trường trả về của từng tool.
2. Mọi tool list/get đều hỗ trợ **`fields`** (chọn trường kiểu GraphQL) và **`render_mode`** (`minimal` | `full`) — xem chi tiết ở `references/response-format.md`.
3. Mặc định mọi response được lọc **minimal** để tiết kiệm token: không có `raw`/`protected`, không có `_links`/`guid`. Muốn dữ liệu gốc WordPress đầy đủ → `render_mode: "full"` hoặc suffix trường `:full`.

## Bảng tra cứu nhanh

| Nhóm | Tools | File reference |
|------|-------|----------------|
| Bài viết (Posts) | `wp_post_list`, `wp_post_get`, `wp_post_create`, `wp_post_update`, `wp_post_delete`, `wp_post_meta_get_image_prompts`, `wp_post_meta_update_image_prompts`, `wp_post_meta_add_image_prompt` | `references/posts.md` |
| Trang tĩnh (Pages) | `wp_page_list`, `wp_page_get`, `wp_page_create`, `wp_page_update`, `wp_page_delete` | `references/pages.md` |
| Media | `wp_media_list`, `wp_media_get`, `wp_media_upload`, `wp_media_update`, `wp_media_delete`, `wp_media_list_missing_alt` | `references/media.md` |
| Chuyên mục & Tag (Taxonomy) | `wp_category_list`, `wp_category_get`, `wp_tag_list`, `wp_tag_get`, `wp_tag_create`, `wp_tag_delete` | `references/taxonomy.md` |
| SEO RankMath | `wp_rankmath_get_seo`, `wp_rankmath_update_seo`, `wp_rankmath_set_title`, `wp_rankmath_set_description`, `wp_rankmath_set_keywords` | `references/rankmath.md` |
| Hệ thống & User | `wp_user_me`, `wp_system_info` | `references/system.md` |
| Định dạng response, `fields`, `render_mode`, whitelist từng resource | — | `references/response-format.md` |

## Quy ước chung

- **Phân trang**: `per_page` (tối đa 100, mặc định 10), `page` (mặc định 1). Response list có `total` và `totalPages`.
- **Xóa**: `force` — post/page mặc định `false` (vào thùng rác trash); tag/media mặc định `true` bắt buộc (media không hỗ trợ trash).
- **`context`** (get chi tiết): `view` (mặc định, HTML đã render) hoặc `edit` (lấy raw Gutenberg HTML blocks).
- **Lỗi**: response luôn dạng `{ status: "error", error_code, message }`; thành công `{ status: "success", data, ... }`.
- **Không có tool nào** để tạo/sửa/xóa chuyên mục (`wp_category_create/update/delete` đã bị gỡ) — chỉ list/get category.

## Ví dụ nhanh

```jsonc
// Lấy chỉ id, tiêu đề rendered, và raw content của bài viết #101
wp_post_get { "id": 101, "fields": ["id", "title.rendered", "content.raw"] }

// Tìm bài viết có tag 5, chuyên mục 2, 10 bài/trang
wp_post_list { "tags": [5], "categories": [2], "per_page": 10 }

// Ảnh thiếu alt_text (mặc định image, 100 file/trang)
wp_media_list_missing_alt {}

// Set SEO keywords: 1 chính + tối đa 4 phụ
wp_rankmath_set_keywords { "post_id": 12, "primary_keyword": "tối ưu SEO", "secondary_keywords": ["seo wordpress", "rankmath", "seo onpage", "meta description"] }
```
