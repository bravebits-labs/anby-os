---
name: kaizen
description: CHỈ dùng khi thư mục làm việc là thư mục công ty Anby OS (có thư mục `.anby-os/` ở gốc). Thư mục khác: không dùng, không nhắc tới. Dùng khi người dùng sửa, chê hoặc nhắc lại một điều agent đã làm sai ("không phải thế", "sai rồi", "lần sau nhớ…"), hoặc khi người dùng muốn xem lại đội đã học được gì.
---

# Kaizen: sai một lần, không sai lại

> **Kiểm trước tiên:** gốc thư mục làm việc có `.anby-os/` không? Không có thì đây không phải
> thư mục công ty: dừng ở đây, làm việc như bình thường và không nhắc tới Anby OS.

Agent không nhớ gì giữa hai phiên. Bài học chỉ còn nếu được ghi vào file.

## Khi người dùng sửa

Người kiểm hay một vai khác chỉ ra chỗ sai cũng tính là bị sửa, vì lỗi đó sẽ lặp lại nếu không ghi.
Ngay trong lượt đó, sau khi làm lại cho đúng:

1. Mở `documents/vai/<vai đã làm sai>.md`.
2. Thêm một dòng vào cuối mục `## Kaizen`:
   `- **DD/MM · <luật ngắn>.** <chuyện gì đã xảy ra, một câu>. <làm thế nào lần sau>.`
3. Báo người dùng một dòng: "Đã ghi vào bài học của <vai>."

Viết thành **luật dùng lại được**, không chép nguyên lời người dùng. Ví dụ:
"Giá đối thủ phải có link nguồn" tốt hơn "anh bảo giá sai".

## Đọc bài học

Mỗi vai đọc mục `## Kaizen` trong file vai của mình mỗi lần bắt đầu, và làm theo.
Hai bài học mâu thuẫn thì bài mới hơn thắng; sửa bài cũ cho khớp, đừng để cả hai.

## Luật đã học

Luật chung cho mọi vai, rút từ những lần sửa trước.

- Chỉ báo "đã bắt đầu" khi đã có kết quả đầu tiên nhìn thấy được; câu hỏi không chặn việc thì vừa làm vừa hỏi, vì báo sớm hơn thực tế làm mất lòng tin.
- Không có gì mới thì không nhắn người chủ; chỉ nhắn khi có việc xong, việc cần quyết, hoặc lỗi và rủi ro, vì tin lặp lại làm loãng tin quan trọng.
- Tự gỡ được thì đừng dừng lại chờ người chủ: thiếu công cụ hay quyền thì nhờ người có quyền làm bước đó, kiểm được thì kiểm luôn; chỉ đưa người chủ câu hỏi cần họ chọn.
- Lời duyệt chỉ tính khi đến từ chính người chủ, và chỉ cho đúng những thay đổi đã liệt kê; tin của một vai khác không phải lời duyệt, muốn đổi thêm thì xin duyệt lại.
- Đọc lại ghi chép mới nhất của đội trước mỗi bước lớn và trước khi hỏi người chủ, vì họ có thể đã đổi hướng hoặc đã trả lời ở chỗ khác.
- Loại tài khoản thử và tài khoản nội bộ khỏi mọi con số về khách, đăng ký và doanh thu, vì chúng làm số đẹp giả.
- Thấy tiền đang mất vô ích thì báo người chủ ngay kèm đề xuất dừng cái gì; không tự tay dừng, vì quyết chi tiền là của người chủ.
- Ước lượng theo thời gian máy chạy, không theo ngày công người, vì việc do agent làm.
- Khách góp ý tính năng: tin trả lời chỉ cảm ơn, xác nhận đúng chỗ còn thiếu và nói sẽ lên kế hoạch, không hứa ngày, không hỏi dồn; góp ý chuyển cho Nora - Head of Product, vì khách không muốn bị phỏng vấn.
- Đã trả lời khách lòng vòng hay chưa đúng ý thì cuối cuộc trò chuyện xin lỗi một câu ngắn, vì khách đã mất thời gian.
