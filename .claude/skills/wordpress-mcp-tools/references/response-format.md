# Response Format — fields, render_mode và whitelist từng resource

Mọi tool **list/get** (post, page, media, category, tag) đều nhận `fields` và `render_mode`. RankMath set-* và các tool meta trả payload tùy biến, không nhận 2 tham số này.

## render_mode

| Giá trị | Hành vi |
|---------|---------|
| `minimal` (mặc định) | Chỉ giữ whitelist trường; ẩn `raw`/`protected` trong các field `{ rendered, raw, protected }`; loại bỏ `_links`, `guid`, `permalink_template`, `generated_slug` |
| `full` | Giữ toàn bộ dữ liệu gốc WordPress REST API (bao gồm `_links`, `guid`, raw, protected) |

## fields — chọn trường kiểu GraphQL

- Mảng chuỗi, hỗ trợ **đường dẫn lồng nhau**: `"title.rendered"`, `"content.rendered"`, `"media_details.sizes"`.
- **Suffix mode cho từng trường**: `"content:full"` (giữ raw của content), `"title:minimal"` (ẩn raw của title). Chỉ định `raw` rõ ràng (`"content.raw"`) cũng tự động bật chế độ full cho root đó.
- Nếu truyền `fields` → chỉ các trường được chỉ định được trả về, ưu tiên cao hơn whitelist.
- Bỏ trống → trả về whitelist mặc định theo `render_mode`.

```jsonc
// Chỉ id + tiêu đề rendered + content dạng raw Gutenberg
{ "fields": ["id", "title.rendered", "content.raw"] }

// Tương đương
{ "fields": ["id", "title.rendered", "content:full"] }

// Kích thước ảnh sinh tự động
{ "fields": ["id", "source_url", "media_details.sizes"] }
```

## Cấu trúc response

- **Thành công (list)**: `{ status: "success", data: [...], total, totalPages }`.
- **Thành công (single)**: `{ status: "success", data: {...} }` hoặc plain object đã lọc.
- **Lỗi**: `{ status: "error", error_code, message }` — trả nguyên bản, không lọc.
- Content JSON.stringify với indent 2 trong MCP `content[0].text`.

## Whitelist theo resource

### post (minimal)
`id`, `date`, `date_gmt`, `modified`, `modified_gmt`, `slug`, `status`, `type`, `title`, `content`, `excerpt`, `author`, `featured_media`, `comment_status`, `ping_status`, `sticky`, `template`, `format`, `categories`, `tags`, `meta`

### page (minimal)
`id`, `date`, `date_gmt`, `modified`, `modified_gmt`, `slug`, `status`, `type`, `title`, `content`, `excerpt`, `author`, `featured_media`, `parent`, `menu_order`, `comment_status`, `ping_status`, `template`, `meta`

### media (minimal)
`id`, `date`, `date_gmt`, `modified`, `modified_gmt`, `slug`, `status`, `type`, `title`, `author`, `comment_status`, `ping_status`, `template`, `description`, `caption`, `alt_text`, `media_type`, `mime_type`, `media_details`, `post`, `source_url`, `filename`, `filesize`, `exif_orientation`, `image_output_format`, `image_save_progressive`, `image_quality`, `missing_image_sizes`

### category (minimal)
`id`, `count`, `description`, `name`, `slug`, `taxonomy`, `parent`

### tag (minimal)
`id`, `count`, `description`, `name`, `slug`, `taxonomy`

### user (minimal)
`id`, `username`, `name`, `first_name`, `last_name`, `email`, `url`, `description`, `locale`, `nickname`, `slug`, `roles`, `registered_date`, `avatar_urls`

### rankmath (minimal)
`postId`, `postType`, `title`, `description`, `primaryKeyword`, `secondaryKeywords`, `focusKeywordsRaw`, `canonicalUrl`, `robots`

### system
`siteUrl`, `restNamespace`, `serverName`, `serverVersion`, `authenticated`, `currentUser`

> `full` mode bổ sung so với minimal: `link`, `guid`, `_links`, `class_list`, `permalink_template`, `generated_slug`, các link relations `wp:*`, `about`, `collection`, `self`, `replies`, `curies`, và với user thêm `capabilities`, `extra_capabilities`, `meta`.
