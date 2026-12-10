---
name: giao-viec
description: Dùng khi một vai (Silva - CEO, Nora - Head of Product, Quinn - Marketing Lead) chuyển việc cho vai khác, khi người dùng hỏi "ai làm việc này", hoặc khi cần viết handoff vào documents/handoffs/.
---

# Giao việc giữa các vai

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
