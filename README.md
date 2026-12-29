# Anby OS

Một đội agent nhỏ cho người tự làm sản phẩm: **Silva - CEO** hỏi bạn 10 câu về sản
phẩm, viết hồ sơ công ty và mục tiêu tháng. Sau đó **Nora - Head of Product** tra web
viết báo cáo khách hàng và đối thủ, còn **Quinn - Marketing Lead** soạn 3 bài đăng
nháp, và **Rosie - QA Lead** kiểm trước khi việc được coi là xong. Mọi thứ được ghi vào thư
mục `documents/` của bạn.

**Các vai tự duyệt việc của nhau, không dồn về bạn.** Bạn chỉ bị hỏi khi việc tốn tiền,
đụng dữ liệu thật, đưa dữ liệu khách ra ngoài, đổi quyền, hoặc không lùi lại được. Nhắn khách và đăng bài thì bạn cho phép một lần lúc
bắt đầu; chưa cho phép thì đội chỉ để nháp. Ai được chốt gì nằm ở `documents/ai-chot-gi.md`.
Muốn dừng nhắn khách hay đăng bài thì sửa "Có" thành "Chưa" trong `documents/cong-ty.md`.

Phiên bản: 0.2.1 (bản thử).

## Chỉ làm việc trong thư mục công ty

Anby OS chỉ làm việc trong **một thư mục bạn chọn làm thư mục công ty**. Lúc bắt đầu,
nó tạo trong thư mục đó một thư mục nhỏ tên `.anby-os/` để đánh dấu. Ở mọi thư mục
khác, kể cả khi plugin đã cài cho cả máy, các vai và skill của Anby OS không làm gì và
không xen vào việc bạn đang làm.

Muốn Anby OS thôi làm việc ở một thư mục: xoá thư mục `.anby-os/` trong đó.

## Cài trong Claude Code (khuyên dùng)

Cách 1, nhanh nhất: tải file [`dist/anby-os-0.2.1.zip`](dist/anby-os-0.2.1.zip), mở
terminal trong thư mục công ty rồi chạy:

```
claude --plugin-dir <đường dẫn tới>/anby-os-0.2.1.zip
```

Plugin chỉ có trong phiên đó. Lần sau mở lại bằng đúng lệnh này.

Cách 2, cài cố định cho riêng thư mục công ty. Chạy trong thư mục đó:

```
claude plugin marketplace add bravebits-labs/anby-os
claude plugin install anby-os@anby --scope project
```

Rồi mở `claude` trong thư mục đó và gõ `/anby-os:bat-dau`.

Cài cho cả máy (tuỳ chọn): gõ `/plugin install anby-os@anby` trong Claude Code. Plugin
có mặt ở mọi thư mục, nhưng vẫn chỉ làm việc trong thư mục có `.anby-os/`.

## Dựng đội trong Claude Duet

Muốn mỗi vai là một phiên riêng, nói chuyện với đội qua kênh trong Duet: mở
[`SETUP-DUET.md`](SETUP-DUET.md), chép cả file, dán vào Duet rồi trả lời từng câu. Các vai
chạy bằng Claude Code trên máy của bạn, nên máy phải bật.

**File này chưa được chạy thử thật trong Duet.** Gặp bước không giống mô tả thì dừng ở đó và
báo lại giúp. Cách chắc chắn hơn lúc này là cài trong Claude Code như trên.

## Cài trong Claude Desktop

1. Tải file [`dist/anby-os-0.2.1.zip`](dist/anby-os-0.2.1.zip).
2. Mở Claude Desktop. Bản mới đã gộp Chat và Cowork: không còn tab Cowork riêng, cứ gõ ở màn hình chính.
3. Vào **Customize → Plugins → Add → Upload plugin**, chọn file zip vừa tải.
4. Gắn một thư mục trống cho công ty của bạn vào ô nhắn tin (ví dụ `Documents/Cong ty cua toi`).
5. Gõ: **bắt đầu Anby OS**

Claude Desktop không có lựa chọn cài theo thư mục: plugin gắn với cả tài khoản, và tự
có mặt trong Claude Code đăng nhập cùng tài khoản. Anby OS vẫn chỉ làm việc trong thư
mục có `.anby-os/`. Không dùng nữa thì tắt plugin ở **Customize → Plugins**.

Cách cài trong Claude Desktop chưa được thử kỹ. Gặp vướng thì báo lại giúp.

## Bên trong

| Phần | Việc |
|---|---|
| `agents/silva-ceo.md` | CEO: mục tiêu, chia việc, quyết khi bất đồng |
| `agents/nora-head-of-product.md` | Khách hàng, đối thủ, nên làm gì trước; duyệt ý tưởng, dựng bản mẫu |
| `agents/quinn-marketing-lead.md` | Thông điệp, bài đăng |
| `agents/rosie-qa-lead.md` | Kiểm kết quả, cho đạt hay chưa đạt |
| `skills/khoi-tao-cong-ty` | 10 câu khởi tạo, đánh dấu thư mục công ty, viết hồ sơ và mục tiêu |
| `skills/giao-viec` | Chuyển việc giữa các vai qua `documents/handoffs/`, và bảng ai được chốt gì |
| `skills/bao-cao` | Mẫu báo cáo, mục tiêu, cách đặt tên file |
| `skills/kaizen` | Bạn sửa một lần, agent ghi thành luật cho lần sau |
| `SETUP-DUET.md` | File dán vào Claude Duet để dựng bốn phiên, ba kênh và lịch gom quyết định (chưa chạy thử thật trong Duet) |
| `hooks/hooks.json` | Đầu mỗi phiên, cho agent biết thư mục này có phải thư mục công ty không |
