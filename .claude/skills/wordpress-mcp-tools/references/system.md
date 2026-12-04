# System & User — Kiểm tra hệ thống và tài khoản

## wp_user_me
Lấy thông tin tài khoản WordPress đang kết nối: quyền hạn (Capabilities) và vai trò (Roles).

- Tham số: `context` (`view` | `edit` — mặc định `edit` để lấy đầy đủ quyền hạn).
- **Fields trả về (minimal)**: `id`, `username`, `name`, `first_name`, `last_name`, `email`, `url`, `description`, `locale`, `nickname`, `slug`, `roles`, `registered_date`, `avatar_urls`.
- Ở chế độ `full`/`render_mode: "full"` thêm: `link`, `capabilities`, `extra_capabilities`, `meta`, `_links`.

## wp_system_info
Kiểm tra trạng thái kết nối tới WordPress REST API — không cần tham số.

**Trả về**: `{ status: "success", data: { siteUrl, restNamespace, serverName, serverVersion, authenticated, currentUser } }`.

| Trường | Ý nghĩa |
|--------|---------|
| `siteUrl` | URL website WordPress đang kết nối |
| `restNamespace` | Luôn là `wp/v2` |
| `serverName` / `serverVersion` | Tên và version của MCP server |
| `authenticated` | `true` nếu credentials (user + app password) hợp lệ |
| `currentUser` | Tên người dùng + ID, ví dụ `Quốc Hùng (ID: 1)`; `undefined` nếu không cấu hình credentials |
