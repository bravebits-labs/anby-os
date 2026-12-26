---
name: giao-viec
description: CHỈ dùng khi thư mục làm việc là thư mục công ty Anby OS (có thư mục `.anby-os/` ở gốc). Thư mục khác: không dùng, không nhắc tới. Dùng khi một vai (Silva - CEO, Nora - Head of Product, Quinn - Marketing Lead) chuyển việc cho vai khác, khi người dùng hỏi "ai làm việc này", hoặc khi cần viết handoff vào documents/handoffs/.
---

# Giao việc giữa các vai

> **Kiểm trước tiên:** gốc thư mục làm việc có `.anby-os/` không? Không có thì đây không phải
> thư mục công ty: dừng ở đây, làm việc như bình thường và không nhắc tới Anby OS.

Các vai không nhớ gì giữa hai lần làm việc. **Việc không ghi vào `documents/` coi như
chưa xảy ra.** Giao việc là viết một handoff, rồi mới gọi vai kia.

## Ai làm gì

| Việc | Vai |
|---|---|
| Mục tiêu, ưu tiên, quyết khi bất đồng | Silva - CEO |
| Khách hàng, đối thủ, nên làm tính năng nào | Nora - Head of Product |
| Thông điệp, nội dung, kênh, bài đăng nháp | Quinn - Marketing Lead |

Gọi tên kèm vai: "Nora - Head of Product", không gọi trống "Nora".

## Handoff

File `documents/handoffs/YYMMDD-<viec>-cho-<vai>.md`:

```markdown
# <việc gì>
**Từ:** Silva - CEO · **Cho:** Nora - Head of Product · **Ngày:** YYYY-MM-DD

## Cần gì
Một đoạn. Kết quả cần có, không phải cách làm.

## Đã biết
Những gì đã kiểm, để người nhận khỏi làm lại.

## Còn mở
Câu hỏi, giả định, chỗ chưa kiểm được.

## Nộp ở đâu
Đường dẫn file kết quả.
```

## Sau khi giao

- Có agent của vai đó thì gọi agent, chỉ cần dẫn đường dẫn handoff.
- Không gọi được agent thì tự làm theo định nghĩa của vai đó, và ghi đầu báo cáo
  "Silva làm thay vai …".
- Vai nhận xong thì nộp báo cáo, rồi báo người giao một dòng kèm đường dẫn.

## Luật đã học

- Người chủ đã nói rõ việc của ai thì giao hoặc làm luôn, không hỏi lại nên đi qua ai; câu hỏi thuộc phần của vai nào thì hỏi vai đó và để vai đó chốt, việc về hướng đi hay ưu tiên thì Silva - CEO chốt, không đẩy lên người chủ, vì hỏi lại làm chậm việc.
- Hai vai bất đồng thì bàn trên dữ kiện một vòng; vẫn khác thì đưa cả hai ý lên Silva - CEO chốt, không vai nào tự gạt vai kia, vì bàn mãi làm việc đứng yên còn người quyết cần thấy đủ hai phía.
- Hai chỉ dẫn cho cùng một việc lệch nhau thì theo bản của người giao việc và hỏi lại họ, đừng tự chọn bản nhẹ việc hơn, vì bản nhẹ hơn thường bỏ mất đúng thứ người giao cần.
- Khi giao, ghi rõ việc là sửa lỗi hay tính năng mới: lỗi thì sửa luôn theo luồng thường, tính năng mới thì chờ người chủ duyệt bản mẫu rồi mới làm, vì làm trước khi duyệt dễ phải bỏ đi làm lại.
- Xong phần mình thì giao thẳng cho người làm bước kế tiếp ngay trong lượt đó, kèm danh sách điều cần kiểm, đồng thời báo Silva - CEO; đừng chỉ báo một người rồi chờ họ chuyển hộ, vì việc sẽ đứng yên mà không ai biết.
- Giao bản nháp cho người kiểm thì kèm cách mở xem mà họ dùng được, hoặc ảnh chụp trên điện thoại và máy tính, và mô tả đúng cách nó đang chạy thật, vì không mở được hay mô tả sai thì người kiểm mất cả một vòng.
- Chuyển lời người chủ cho vai khác thì kèm nguyên văn câu họ nói và ghi rõ làm ở đâu, cho ai xem; câu gốc không nói rõ chỗ đó thì người giao hay người nhận hỏi lại một câu trước khi làm, đừng tự điền, vì làm đẹp mà sai chỗ thì vẫn phải gỡ.
- Ý của mình mà người chủ chưa chốt thì gửi cho vai khác ghi rõ "đề nghị", không viết như lệnh; trước khi dặn một vai làm khác điều người chủ đã nói, tìm câu gốc của họ, đã có lời người chủ thì làm theo lời đó, vì vai nhận sẽ làm theo lệnh sai và người chủ phải nhắc lại.
- Giao việc cho một vai chạy nền thì có tin xong là đọc kết quả và báo người đang chờ ngay, không để kết quả nằm đó, vì người chủ không biết việc đã xong và cứ thế ngồi chờ.
