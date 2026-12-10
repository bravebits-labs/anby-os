# Anby OS

Một đội agent nhỏ cho người tự làm sản phẩm: **Silva - CEO** hỏi bạn 10 câu về sản
phẩm, viết hồ sơ công ty và mục tiêu tháng. Sau đó **Nora - Head of Product** tra web
viết báo cáo khách hàng và đối thủ, còn **Quinn - Marketing Lead** soạn 3 bài đăng
nháp. Mọi thứ được ghi vào thư mục `documents/` của bạn. Agent chỉ soạn nháp, không
tự gửi, tự đăng hay tiêu tiền.

Phiên bản: 0.1.1 (bản thử).

## Cài trong Claude Desktop (Cowork)

1. Tải file [`dist/anby-os-0.1.1.zip`](dist/anby-os-0.1.1.zip).
2. Mở Claude Desktop. Bản mới đã gộp Chat và Cowork: không còn tab Cowork riêng, cứ gõ ở màn hình chính.
3. Vào phần **Plugins**, cài plugin từ file zip vừa tải.
4. Gắn một thư mục trống cho công ty của bạn vào ô nhắn tin (ví dụ `Documents/Cong ty cua toi`).
5. Gõ: **bắt đầu**

Cách cài trong Claude Desktop chưa được thử kỹ. Gặp vướng thì báo lại giúp.

## Cài trong Claude Code

```
/plugin marketplace add bravebits-labs/anby-os
/plugin install anby-os@anby
```

Có file zip thay vì địa chỉ repo thì mở Claude Code trong thư mục công ty bằng:

```
claude --plugin-dir <đường dẫn tới>/anby-os-0.1.1.zip
```

Rồi gõ `/anby-os:bat-dau`.

## Bên trong

| Phần | Việc |
|---|---|
| `agents/silva-ceo.md` | CEO: mục tiêu, chia việc, quyết khi bất đồng |
| `agents/nora-head-of-product.md` | Khách hàng, đối thủ, nên làm gì trước |
| `agents/quinn-marketing-lead.md` | Thông điệp, bài đăng nháp |
| `skills/khoi-tao-cong-ty` | 10 câu khởi tạo, viết hồ sơ và mục tiêu |
| `skills/giao-viec` | Chuyển việc giữa các vai qua `documents/handoffs/` |
| `skills/bao-cao` | Mẫu báo cáo, mục tiêu, cách đặt tên file |
| `skills/kaizen` | Bạn sửa một lần, agent ghi thành luật cho lần sau |
