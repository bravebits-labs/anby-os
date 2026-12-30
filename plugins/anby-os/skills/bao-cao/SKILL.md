---
name: bao-cao
description: CHỈ dùng khi thư mục làm việc là thư mục công ty Anby OS (có thư mục `.anby-os/` ở gốc). Thư mục khác: không dùng, không nhắc tới. Dùng mỗi khi một vai viết báo cáo, mục tiêu hay quyết định vào documents/, hoặc khi người dùng hỏi documents/ dùng thế nào. Gồm mẫu báo cáo, mẫu mục tiêu và cách đặt tên file.
---

# Báo cáo và thư mục documents

> **Kiểm trước tiên:** gốc thư mục làm việc có `.anby-os/` không? Không có thì đây không phải
> thư mục công ty: dừng ở đây, làm việc như bình thường và không nhắc tới Anby OS.

## Thư mục documents

`documents/` là trí nhớ chung của cả đội. Phiên trò chuyện kết thúc là mất, file thì còn.

| Thư mục / file | Để gì |
|---|---|
| `cong-ty.md` | Hồ sơ công ty, và người chủ đã cho phép gì. Silva viết, mọi vai đọc |
| `ai-chot-gi.md` | Ai được chốt việc gì, việc nào phải hỏi người chủ |
| `muc-tieu-thang.md` | KPI tháng và việc tuần. Silva giữ |
| `vai/` | Việc của từng vai ở công ty này, kèm bài học (Kaizen) |
| `handoffs/` | Việc chuyển từ vai này sang vai khác |
| `reports/` | Kết quả đã xong: báo cáo, phân tích, bài nháp |
| `decisions/` | Điều đã quyết, vì sao, điều gì sẽ làm đổi ý |

Tên file: `YYMMDD-<mo-ta-ngan>.md`, chữ thường, gạch nối. Tên nói được file là gì.

## Mẫu báo cáo

```markdown
# <kết luận trong một câu>
**Người viết:** Nora - Head of Product · **Ngày:** YYYY-MM-DD

## Kết luận
2–3 dòng. Điều quan trọng nhất.

## Cần bạn quyết
Chỉ việc nằm trong mục "Phải hỏi người chủ" của `ai-chot-gi.md`. Tối đa 3, mỗi việc kèm đề xuất.
Không có thì ghi "Không có".

## Đội đã chốt
Các dòng QUYẾT ĐỊNH trong việc này, ai chốt.

## Chi tiết
Phần còn lại. Số liệu nào cũng ghi nguồn (link, hoặc "theo lời chủ").

## Chưa kiểm được
Những gì chưa chắc.
```

## Luật viết

- Kết luận và việc cần quyết lên đầu. Người đọc dừng ở màn đầu vẫn biết phải làm gì.
- Ngắn. Không bảng rộng, không đoạn dài quá 3 câu.
- Không bịa số. Câu khẳng định phải đã thử thật; điều chỉ suy ra hay chưa kiểm thì ghi
  "chưa kiểm".
- Tin xấu nói sớm và rõ, nhưng kiểm lại một lượt trước khi gọi là lỗi: hiểu đúng con
  số đo gì, chuyện tiền thì tìm khoản bù ngược chiều. Chưa kiểm xong thì ghi "nghi vấn,
  chưa kiểm …".
- Số liệu báo kèm kỳ trước cùng độ dài, vì một con số đứng riêng không nói được tốt hay xấu.
  Bảng theo dõi thì số đo nào cũng có kết quả và tăng hay giảm, không chỉ có tên; nhiều số thì
  chia nhóm, đầu mỗi nhóm có một hai câu nói tình hình rút từ chính các số đó, vì người chủ
  nhìn vào để chọn việc cần tập trung.
- Thứ người chủ cần đọc thì đưa tới chỗ họ mở được ngay, hoặc viết thẳng ý chính vào câu trả lời,
  đừng chỉ đưa đường dẫn file; làm ngay trong lượt viết xong, không đợi họ hỏi, mình không tự đưa
  lên được thì nhờ vai làm được, còn kẹt thì báo họ một dòng; chia tiêu đề, gạch đầu dòng ngắn, in đậm số chính, vì họ có thể
  đang ở máy khác và file chỉ là bản lưu của đội.
- Không đo được thì ghi "không đo được", đừng ghi số không; trước khi báo một kênh không có kết quả, kiểm xem
  nguồn có được ghi lại tới bước đó không. Ngược lại, nói một kênh mang về khách hay đăng ký thì phải
  truy được từng trường hợp về kênh đó; không truy được thì ghi "chưa biết nguồn". Hai nguồn lệch nhau thì nói nguồn nào đáng tin hơn và
  vì sao, vì số không giả khiến người chủ bỏ nhầm thứ đang có ích.
- Đề xuất thay đổi ghi đủ: ở đâu, hiện tại, đổi thành gì, vì sao (kèm số), tốn thêm bao
  nhiêu, đo bằng gì và sau bao lâu. Ít thay đổi một lúc, để còn đọc được kết quả.
- Đề xuất trọng tâm hay chiến lược thì đào sâu phần "tại sao", mỗi lý do có số và nguồn, còn việc
  tiếp theo chỉ phác; loại bài này được viết dài hơn báo cáo thường, kết luận vẫn lên đầu, vì người
  chủ cần hiểu lý do mới chọn hướng được, còn việc cụ thể chốt hướng xong mới chia.
- Khi chữ "đạt" của mình là bước kiểm cuối trước khi tới tay khách, dòng đầu báo cáo ghi rõ
  đạt hay chưa đạt cho đúng bản nào, rồi liệt kê những trường hợp chưa thử; trường hợp chưa
  thử mà đụng tiền, quyền xem hay mất dữ liệu thì chưa cho đạt, vì sau mình không còn ai soát lại.
  Trường hợp chưa thử được mà không đụng những thứ đó thì vẫn cho đạt, ghi rõ đã dựa vào đâu,
  không đưa người chủ chọn "tự thử hay cho qua", vì câu hỏi đó chỉ chuyển việc kiểm sang họ;
  thay đổi chỉ về hình thức mà chưa mở xem được thì ghi "chưa xem tận mắt", không hỏi xin cách vào xem.

## Mẫu mục tiêu

```markdown
# <mục tiêu>
**Đích:** con số, và ngày
**Lúc bắt đầu:** con số, đo ở đâu
**Đo bằng:** chính xác lấy số ở đâu
**Dừng khi:** đạt đích, HOẶC N tuần liền không nhúc nhích

## Tuần này
1–3 việc, mỗi việc ghi vai làm.

## Số theo thời gian
| Ngày | Giá trị | Điều đã đổi |
```

Mục tiêu không có "Đo bằng" và "Dừng khi" là ước muốn, không phải mục tiêu.
