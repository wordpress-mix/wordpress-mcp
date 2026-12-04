# Media — Thư viện hình ảnh / tệp

## wp_media_list
Xem danh sách hình ảnh, video, tệp đính kèm.

| Tham số | Kiểu | Bắt buộc | Mô tả |
|---------|------|----------|-------|
| `search` | string (≤100) | — | Từ khóa tìm kiếm |
| `media_type` | `image` \| `video` \| `audio` \| `application` | — | Loại tệp |
| `mime_type` | string | — | Ví dụ `image/webp`, `image/jpeg` |
| `parent` | number | — | ID bài viết cha đính kèm |
| `per_page` | number | — | Mặc định 10, tối đa 100 |
| `page` | number | — | Số trang |
| `fields` | string[] | — | Chọn trường (xem `response-format.md`) |
| `render_mode` | `minimal` \| `full` | — | Chế độ render |

**Fields trả về (minimal)**: `id`, `date`, `date_gmt`, `modified`, `modified_gmt`, `slug`, `status`, `type`, `title`, `author`, `description`, `caption`, `alt_text`, `media_type`, `mime_type`, `media_details`, `post`, `source_url`, `filename`, `filesize`, `exif_orientation`, `image_output_format`, `image_save_progressive`, `image_quality`, `missing_image_sizes`. Kèm `total`, `totalPages`.

## wp_media_get
Chi tiết tệp media: URL gốc (`source_url`) và các kích thước ảnh sinh tự động (`media_details.sizes`).

- Tham số: `id` (bắt buộc), `context` (`view` | `edit`), `fields`, `render_mode`.
- Ví dụ chọn size: `fields: ["id", "source_url", "media_details.sizes"]`.

## wp_media_upload
Tải tệp cục bộ lên thư viện Media; tự gắn `alt_text`, `title`, `caption` và liên kết bài viết.

| Tham số | Kiểu | Bắt buộc |
|---------|------|----------|
| `file_path` | string (đường dẫn cục bộ) | ✅ |
| `title` | string | — |
| `alt_text` | string | — (tối ưu SEO) |
| `caption` | string | — |
| `description` | string | — |
| `post` | number | — (ID bài viết đính kèm) |

- Lỗi đọc tệp: `{ status: "error", error_code: "LOCAL_FILE_READ_ERROR", message }`.

## wp_media_update
Cập nhật thông tin tệp media theo `id` (bắt buộc): `alt_text`, `title`, `caption`, `description`, `post`.
Phải truyền ít nhất 1 trường, nếu không lỗi `MISSING_UPDATE_FIELDS`.

## wp_media_delete
Xóa media theo `id` (bắt buộc). `force` **mặc định `true` bắt buộc** — media không hỗ trợ thùng rác, xóa vĩnh viễn ngay.

## wp_media_list_missing_alt
Liệt kê tệp media (mặc định ảnh) thiếu alt_text, để kiểm tra và bổ sung SEO/accessibility.

| Tham số | Kiểu | Mặc định |
|---------|------|----------|
| `media_type` | `image` \| `video` \| `audio` \| `application` | `image` |
| `mime_type` | string | — |
| `per_page` | number (≤100) | 100 |
| `page` | number | 1 |

**Trả về**: `{ status, media_type, page, per_page, total, total_pages, scanned_count, missing_alt_count, items: [{ id, title, source_url, alt_text, suggested_alt }] }` — `suggested_alt` gợi ý từ tiêu đề file.
