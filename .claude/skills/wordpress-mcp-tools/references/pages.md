# Pages — Quản lý trang tĩnh

## wp_page_list
Tìm kiếm, lọc theo trạng thái và phân trang danh sách trang tĩnh.

| Tham số | Kiểu | Bắt buộc | Mô tả |
|---------|------|----------|-------|
| `search` | string (≤100) | — | Từ khóa tìm kiếm |
| `status` | `publish` \| `future` \| `draft` \| `pending` \| `private` \| `trash` | — | Trạng thái |
| `parent` | number | — | ID trang cha để lọc trang con |
| `per_page` | number | — | Mặc định 10, tối đa 100 |
| `page` | number | — | Số trang |
| `fields` | string[] | — | Chọn trường (xem `response-format.md`) |
| `render_mode` | `minimal` \| `full` | — | Chế độ render |

**Fields trả về (minimal)**: `id`, `date`, `date_gmt`, `modified`, `modified_gmt`, `slug`, `status`, `type`, `title` (`rendered`), `content` (`rendered`), `excerpt` (`rendered`), `author`, `featured_media`, `parent`, `menu_order`, `comment_status`, `ping_status`, `template`, `meta`. Kèm `total`, `totalPages`.

## wp_page_get
Chi tiết trang tĩnh theo `id` (bắt buộc). `context` (`view` | `edit` — edit lấy raw Gutenberg blocks), `fields`, `render_mode`.

## wp_page_create
Tạo trang mới.

| Tham số | Kiểu | Bắt buộc |
|---------|------|----------|
| `title` | string | ✅ |
| `content` | string | ✅ (Gutenberg HTML blocks) |
| `status` | `draft` \| `publish` \| `pending` \| `private` | — (mặc định draft) |
| `slug` | string | — |
| `parent` | number | — |
| `menu_order` | number | — |

## wp_page_update
Cập nhật trang theo `id` (bắt buộc). Tùy chọn: `title`, `content`, `status` (cho phép cả `trash`), `slug`, `parent`, `menu_order`.

## wp_page_delete
Xóa trang theo `id` (bắt buộc). `force` (boolean, mặc định `false` — vào thùng rác; `true` = xóa vĩnh viễn).
