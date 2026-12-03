# DeepSeek Harness Tiếng Việt

![DeepSeek Harness](https://img.shields.io/badge/DeepSeek_Harness-%3E%3D0.2.0--rc.2-2f6feb)
![Vietnamese coverage](https://img.shields.io/badge/Vietnamese_coverage-100%25-brightgreen)
![License](https://img.shields.io/badge/license-MIT-green)

**Gói ngôn ngữ Tiếng Việt cho DeepSeek Harness (DSH)** — plugin cộng đồng giúp giao diện DSH hiển thị tiếng Việt bằng API language-pack chính thức của DeepSeek Harness.

## Cài đặt nhanh

```bash
git clone https://github.com/lamnguyen3119/dsh-vietnamese-language-pack ~/dsh-plugins/dsh-vietnamese-language-pack
# rồi khai hàng plugin trong profile (cordis.patch.yml) — xem cordis.patch.yml trong repo
```

Khởi động lại DeepSeek Harness Desktop, sau đó vào **Cài đặt → Chung → Ngôn ngữ** và chọn **Tiếng Việt**.

Gỡ plugin:

```bash
dsh plugin --profile tauri remove dsh-vietnamese-language-pack
```

## Tương thích

| DSH | Trạng thái |
|---|---|
| `>= 0.2.0-rc.2` | Mục tiêu chính; đã audit theo `@deepseek-ai/dsh-client-locale 0.2.0-rc.2` |
| `0.1.x` | Dùng release 0.1.x của language pack; bản 0.2.x khoá theo API/runtime DSH 0.2 |

## Coverage

Bản `0.2.1` được audit theo `@deepseek-ai/dsh-client-locale 0.2.0-rc.2`, commit upstream `639ed015397290b3745d163aafe02ffee4aa3f84`:

- **60 namespace** giao diện (gồm 2 extension `betterSidebar`, `rewind`).
- **3.150 entry** runtime.
- **0 entry thiếu** trong snapshot đã audit.
- **100% coverage** cho snapshot này.

Kiểm lại bằng `npm test` (2 bộ) và `npm run verify` (in số namespace/entry/coverage, thoát mã lỗi nếu thiếu chuỗi).

Plugin chỉ đăng ký locale `vi` và dictionary giao diện; không sửa core DSH, model, MCP, terminal, file, credential hay dữ liệu hội thoại. Khi upstream có key mới ngoài snapshot, DSH fallback sang English.

## Đóng góp

Xem [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT.
