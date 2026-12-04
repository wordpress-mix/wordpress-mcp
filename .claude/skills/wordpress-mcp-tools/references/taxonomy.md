# Taxonomy — Chuyên mục (Categories) & Thẻ (Tags)

> **Lưu ý quan trọng**: KHÔNG có tool tạo/sửa/xóa chuyên mục (`wp_category_create/update/delete` đã bị gỡ khỏi server). Category chỉ đọc được; cần thao tác ghi trên category phải làm trực tiếp trong WordPress admin. Tag thì có `create` + `delete`.

## Categories — chỉ đọc

### wp_category_list
Lấy danh sách chuyên mục.

| Tham số | Kiểu | Mô tả |
|---------|------|-------|
| `search` | string (≤100) | Từ khóa tìm kiếm |
| `parent` | number | ID chuyên mục cha để lọc |
| `per_page` | number | Mặc định 10, tối đa 100 |
| `page` | number | Số trang |
| `fields` | string[] | Chọn trường (xem `response-format.md`) |
| `render_mode` | `minimal` \| `full` | Chế độ render |

**Fields trả về (minimal)**: `id`, `count`, `description`, `name`, `slug`, `taxonomy`, `parent`. Kèm `total`, `totalPages`.

### wp_category_get
Chi tiết chuyên mục theo `id` (bắt buộc). `fields`, `render_mode` tùy chọn.

## Tags

### wp_tag_list
Lấy danh sách tag. Tham số: `search`, `per_page` (≤100), `page`, `fields`, `render_mode`.
**Fields (minimal)**: `id`, `count`, `description`, `name`, `slug`, `taxonomy` (không có `parent`).

### wp_tag_get
Chi tiết tag theo `id` (bắt buộc). `fields`, `render_mode` tùy chọn.

### wp_tag_create
Tạo tag mới.

| Tham số | Kiểu | Bắt buộc |
|---------|------|----------|
| `name` | string | ✅ |
| `slug` | string | — |
| `description` | string | — |

### wp_tag_delete
Xóa tag theo `id` (bắt buộc). `force` mặc định `true` bắt buộc — xóa vĩnh viễn.
