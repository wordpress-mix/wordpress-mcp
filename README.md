# WordPress MCP Server

MCP Server quản trị website **WordPress** qua REST API (`/wp-json/wp/v2`): bài viết, trang tĩnh, media, chuyên mục, thẻ, SEO RankMath — 30 tool `wp_*` kèm bộ lọc phản hồi tiết kiệm token.

## Cài đặt

### 1. Tạo Application Password WordPress

1. Vào **WP Admin → Users (Thành viên) → Profile (Hồ sơ của bạn) → Application Passwords (Mật khẩu ứng dụng)**
2. Nhập tên ứng dụng, bấm **Add New Application Password**
3. Lấy mật khẩu ứng dụng (dạng `xxxx xxxx xxxx xxxx xxxx xxxx`)

### 2. Thêm MCP Server vào client

**Cách 1 — JSON config** (Claude Desktop, Cursor, `.mcp.json` của Claude Code):

```json
{
  "mcpServers": {
    "wordpress": {
      "command": "npx",
      "args": ["-y", "wordpress-mcp-nodejs@latest"],
      "env": {
        "WP_URL": "https://your-wordpress-site.com",
        "WP_USERNAME": "your_username",
        "WP_APP_PASSWORD": "xxxx xxxx xxxx xxxx xxxx xxxx"
      }
    }
  }
}
```

**Cách 2 — Lệnh `claude mcp add`** (Claude Code):

```bash
claude mcp add wordpress \
  -e WP_URL=https://your-wordpress-site.com \
  -e WP_USERNAME=your_username \
  -e WP_APP_PASSWORD="xxxx xxxx xxxx xxxx xxxx xxxx" \
  -- npx -y wordpress-mcp-nodejs@latest
```

## Cài skill hướng dẫn sử dụng (cho AI agent)

Skill tài liệu 30 tool `wp_*` được đóng gói trong package npm. Cài bằng CLI [skills](https://skills.sh):

```bash
# Cài package MCP rồi sync skill từ package vào project
npm install wordpress-mcp-nodejs
npx skills sync
```

CLI sẽ hiện **ô chọn agent** (Claude Code, Codex, Antigravity, Cursor và 75+ agent khác — bấm Space để chọn, Enter để xác nhận) và cài vào đúng thư mục của từng agent trong project hiện tại:

| Agent | Thư mục đích |
|-------|--------------|
| Claude Code | `.claude/skills/wordpress-mcp-tools` (symlink) |
| Codex / Antigravity | `.agents/skills/wordpress-mcp-tools` (symlink tới package) |
| Agent khác | `.<agent>/skills/wordpress-mcp-tools` |

Tùy chọn hữu ích:

```bash
# Chọn agent ngay trên dòng lệnh (bỏ qua ô chọn)
npx skills sync -a claude-code -y

# Cài toàn cục cho mọi project (~/.claude/skills/...)
npx skills sync -g -y

# Xem trước kế hoạch mà không thay đổi gì
npx skills sync --dry-run
```

Skill được symlink trực tiếp từ `node_modules` — khi `npm update` package, skill tự theo phiên bản mới.

## Danh sách công cụ (30 tools)

| Nhóm | Tool | Mô tả |
|------|------|-------|
| Bài viết | `wp_post_list` | Tìm kiếm, lọc trạng thái/chuyên mục/tag/tác giả, phân trang |
| | `wp_post_get` | Chi tiết bài viết (`context=edit` lấy raw Gutenberg blocks) |
| | `wp_post_create` | Tạo bài viết mới (draft/publish, Gutenberg blocks) |
| | `wp_post_update` | Cập nhật tiêu đề, nội dung, trạng thái, chuyên mục, tag |
| | `wp_post_delete` | Xóa (trash/force) |
| | `wp_post_meta_get_image_prompts` | Lấy image prompts meta `_vnhte_image_prompts` |
| | `wp_post_meta_update_image_prompts` | Ghi đè toàn bộ image prompts |
| | `wp_post_meta_add_image_prompt` | Thêm một image prompt (append) |
| Trang tĩnh | `wp_page_list/get/create/update/delete` | Quản lý trang tĩnh |
| Media | `wp_media_list` | Danh sách hình ảnh, video, tệp đính kèm |
| | `wp_media_get` | Chi tiết tệp, URL gốc và các kích thước ảnh |
| | `wp_media_upload` | Tải tệp cục bộ lên thư viện (alt_text, title, caption) |
| | `wp_media_update` | Cập nhật alt_text/title/caption/description |
| | `wp_media_delete` | Xóa vĩnh viễn tệp media |
| | `wp_media_list_missing_alt` | Liệt kê media thiếu alt_text (mặc định ảnh) |
| Chuyên mục | `wp_category_list` | Danh sách chuyên mục (chỉ đọc) |
| | `wp_category_get` | Chi tiết chuyên mục |
| Thẻ | `wp_tag_list/get/create/delete` | Quản lý thẻ bài viết |
| SEO RankMath | `wp_rankmath_get_seo` | Lấy dữ liệu SEO (tiêu đề, mô tả, từ khóa) |
| | `wp_rankmath_update_seo` | Cập nhật toàn diện trong một lần gọi |
| | `wp_rankmath_set_title` | Cập nhật riêng tiêu đề SEO (50–60 ký tự) |
| | `wp_rankmath_set_description` | Cập nhật riêng meta description (120–160 ký tự) |
| | `wp_rankmath_set_keywords` | Set từ khóa: 1 chính + tối đa 4 phụ |
| Hệ thống | `wp_user_me` | Tài khoản đang kết nối, roles, capabilities |
| | `wp_system_info` | Kiểm tra kết nối và xác thực |

## Tiết kiệm token: bộ lọc phản hồi

Mọi tool trả về đều hỗ trợ 2 tham số:

- `fields` — chọn trường kiểu GraphQL, hỗ trợ đường dẫn lồng nhau và suffix mode từng trường:
  `["id", "title.rendered", "content.raw"]`
- `render_mode` — `minimal` (mặc định, chỉ giữ các trường quan trọng, ẩn `raw`/`protected`, bỏ `_links`/`guid`) hoặc `full` (giữ nguyên toàn bộ response gốc)

## Phát triển (nhà phát triển)

```bash
npm install          # Cài dependencies
npm test             # Chạy unit test (Node native test runner)
npm run typecheck    # Kiểm tra kiểu TypeScript
npm run build        # Đóng gói 1 file duy nhất tại dist/index.js
```

Cấu trúc mã nguồn:

```text
├── src/
│   ├── index.ts              # Điểm khởi chạy MCP Server & đăng ký công cụ
│   ├── config.ts             # Quản lý biến môi trường và cấu hình
│   ├── types.ts              # Định nghĩa Types & DTOs
│   ├── client.ts             # HTTP Client gọi WordPress REST API (/wp-json/wp/v2)
│   ├── lib/response-filter.ts # Bộ lọc phản hồi tiết kiệm token
│   └── tools/                # Các nhóm công cụ (post, page, media, taxonomy, rankmath, system)
├── skills/wordpress-mcp-tools/ # Skill hướng dẫn sử dụng cho AI agent
├── test/                     # Unit test tự động
└── dist/                     # Bundle 1 file sau khi build
```

## License

MIT
