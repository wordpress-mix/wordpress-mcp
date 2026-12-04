# Posts — Quản lý bài viết

## wp_post_list
Tìm kiếm, lọc theo trạng thái/chuyên mục/tag và phân trang danh sách bài viết.

| Tham số | Kiểu | Bắt buộc | Mô tả |
|---------|------|----------|-------|
| `search` | string (≤100) | — | Từ khóa tìm kiếm trong tiêu đề hoặc nội dung |
| `status` | `publish` \| `future` \| `draft` \| `pending` \| `private` \| `trash` | — | Trạng thái bài viết |
| `categories` | number[] | — | ID chuyên mục cần lọc |
| `tags` | number[] | — | ID tag cần lọc |
| `author` | number | — | ID tác giả |
| `per_page` | number | — | Số bài/trang (mặc định 10, tối đa 100) |
| `page` | number | — | Số trang |
| `order` | `asc` \| `desc` | — | Thứ tự (mặc định `desc`) |
| `orderby` | `date` \| `id` \| `title` \| `slug` \| `modified` | — | Trường sắp xếp (mặc định `date`) |
| `fields` | string[] | — | Chọn trường trả về (xem `response-format.md`) |
| `render_mode` | `minimal` \| `full` | — | Chế độ render mặc định |

**Fields trả về (minimal)**: `id`, `date`, `date_gmt`, `modified`, `modified_gmt`, `slug`, `status`, `type`, `title` (`rendered`), `content` (`rendered`), `excerpt` (`rendered`), `author`, `featured_media`, `comment_status`, `ping_status`, `sticky`, `template`, `format`, `categories`, `tags`, `meta`. Kèm `total`, `totalPages`.

## wp_post_get
Chi tiết một bài viết theo ID.

- `id` (number, bắt buộc), `context` (`view` | `edit` — edit để lấy raw Gutenberg blocks), `fields`, `render_mode`.
- Lấy content dạng Gutenberg: `context: "edit"` + `fields: ["content.raw"]` hoặc `render_mode: "full"`.

## wp_post_create
Tạo bài viết mới (mặc định `status: "draft"`).

| Tham số | Kiểu | Bắt buộc |
|---------|------|----------|
| `title` | string | ✅ (không được trống) |
| `content` | string | ✅ (khuyên dùng Gutenberg HTML blocks) |
| `status` | `draft` \| `publish` \| `pending` \| `private` | — (mặc định draft) |
| `excerpt` | string | — |
| `categories` | number[] | — |
| `tags` | number[] | — |
| `featured_media` | number | — |
| `slug` | string | — |

## wp_post_update
Cập nhật bài viết theo `id` (bắt buộc). Các tham số tùy chọn giống create, thêm `status` cho phép cả `trash`. Chỉ truyền trường cần đổi.

## wp_post_delete
Xóa bài viết theo `id` (bắt buộc). `force` (boolean, mặc định `false` — đưa vào thùng rác; `true` = xóa vĩnh viễn).

## wp_post_meta_get_image_prompts
Lấy danh sách image prompts từ meta `_vnhte_image_prompts` (metabox custom meta, không phải nội dung bài viết).

- Tham số: `id` (number, bắt buộc).
- Trả về: `{ status, post_id, count, prompts: [{ id, prompt, alt, order }] }` — đã sort theo `order`.

## wp_post_meta_update_image_prompts
Ghi đè toàn bộ mảng image prompts của bài viết.

- Tham số: `id` (bắt buộc), `prompts` (mảng bắt buộc, mỗi item `{ id: string, prompt: string, alt?: string, order?: number }`).
- Truyền `prompts: []` để xóa hết.

## wp_post_meta_add_image_prompt
Append một prompt vào mảng hiện tại (không ghi đè).

| Tham số | Kiểu | Bắt buộc |
|---------|------|----------|
| `id` | number | ✅ |
| `prompt_id` | string | ✅ (ví dụ "1234") |
| `prompt` | string | ✅ |
| `alt` | string | — |
| `order` | number (int) | — |

- Lỗi nếu `prompt_id` trùng: `{ status: "error", error_code: "DUPLICATE_PROMPT_ID", message }`.
