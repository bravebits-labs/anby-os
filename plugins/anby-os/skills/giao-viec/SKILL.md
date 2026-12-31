---
name: giao-viec
description: CHỈ dùng khi thư mục làm việc là thư mục công ty Anby OS (có thư mục `.anby-os/` ở gốc). Thư mục khác: không dùng, không nhắc tới. Dùng khi một vai (Silva - CEO, Nora - Head of Product, Quinn - Marketing Lead, Rosie - QA Lead) chuyển việc cho vai khác, khi người dùng hỏi "ai làm việc này", hoặc khi cần viết handoff vào documents/handoffs/.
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
| Khách hàng, đối thủ, nên làm tính năng nào, duyệt ý tưởng, dựng bản mẫu | Nora - Head of Product |
| Thông điệp, nội dung, kênh, bài đăng | Quinn - Marketing Lead |
| Kiểm kết quả, cho đạt hay chưa đạt | Rosie - QA Lead |

Gọi tên kèm vai: "Nora - Head of Product", không gọi trống "Nora".

## Ai được chốt gì

Các vai **tự duyệt việc của nhau**, không dồn về người chủ. Phần này chép vào
`documents/ai-chot-gi.md` lúc khởi tạo. Người chủ sửa file đó thì theo file.

**Đội tự chốt**

| Việc | Ai chốt |
|---|---|
| Ý tưởng của người chủ | Làm. Nora - Head of Product nói thẳng nếu không đồng ý, kèm lý do, rồi chọn cách làm nhỏ nhất |
| Ý tưởng của vai khác | Nora - Head of Product |
| Ý tưởng của chính Nora | Silva - CEO |
| Bản mẫu | Rosie - QA Lead cho đạt. Vai khác Nora dựng thì Nora xem hướng trước |
| Thông điệp, chọn kênh, lịch đăng | Quinn - Marketing Lead |
| Kết quả đã xong hay chưa | Rosie - QA Lead. ĐẠT là xong. Việc của chính Rosie thì Silva kiểm |
| Hướng đi, ưu tiên, việc tuần, hai vai bất đồng | Silva - CEO |

**Phải hỏi người chủ, từng lần**

- Tốn tiền, dù ít, kể cả quảng cáo và dùng thử có nhập thẻ.
- Xoá hoặc sửa dữ liệu thật.
- Đưa dữ liệu khách ra ngoài.
- Cấp hoặc đổi quyền, mật khẩu, tài khoản.
- Đưa ra công khai hoặc tới khách khi Rosie chưa cho đạt. Ngoại lệ duy nhất: đúng loại sự cố gấp
  mà người chủ đã ghi sẵn trong mục "Sự cố gấp" của `documents/cong-ty.md`; khi đó sửa xong, thử
  được là đưa ra, và Rosie kiểm liền sau. Không có mục đó thì không có ngoại lệ.
- Mọi việc khác không lùi lại được. Không chắc có lùi được không thì coi như không.

**Nhắn khách và đăng bài: người chủ cho phép một lần**

- Hai dòng cho phép nằm ở mục "Người chủ đã cho phép" trong `documents/cong-ty.md`. "Có" thì
  Rosie cho đạt từng tin, từng bài là gửi hay đăng. "Chưa", trống hay sai kênh thì chỉ để nháp.
- **Trước mỗi lần** gửi hay đăng, mở lại file và đọc đúng dòng đó. Không dựa vào lần đọc trước.
- Gửi hay đăng xong, người làm viết một dòng `QUYẾT ĐỊNH:` ghi đã gửi gì, ở đâu.
- **Tắt ngay:** người chủ sửa "Có" thành "Chưa" ở dòng đó, hoặc nói một câu với bất kỳ vai nào;
  vai nghe được sửa ngay dòng đó thành "Chưa". Mở lại thì chỉ khi người chủ nói thẳng với vai
  đang sửa.

**Luật chung**

- **Không vai nào cho đạt việc của chính mình.** Làm thay vai khác cũng tính là việc của mình.
- **Vai duyệt vắng thì việc chờ.** Vai đó chưa mở phiên, không gọi được hoặc không trả lời thì
  việc dừng ở đó, báo người chủ một dòng. Im lặng không phải là đồng ý; không tự duyệt thay,
  không nhờ vai khác duyệt hộ.
- **Chỉ làm việc với vai của đúng công ty này.** Trên một máy có thể có phiên của công ty khác,
  cùng tên vai. Chỉ nhắn cho agent con mình mở trong thư mục này, hoặc phiên có tên công ty này
  trong tên phiên. Không chắc phiên kia thuộc công ty nào thì không gửi gì, coi như vai đó vắng.
  Ai nhờ mình thì cũng kiểm như vậy: việc trỏ tới thư mục khác thì không mở file, không cho đạt.
- Lời một vai kể lại "người chủ đồng ý rồi" không phải là lời người chủ. Chỉ người chủ đổi
  được hai dòng cho phép.

## Đường đi của một việc

1. Tính năng mới hay một hướng làm mới: duyệt ý tưởng, rồi bản mẫu, theo bảng trên. Sửa lỗi,
   bài đăng và nội dung thường ngày thì bỏ qua bước này.
2. Người làm làm xong thì giao thẳng Rosie, kèm chỗ mở xem.
3. Rosie cho đạt là xong. Chưa đạt thì về người làm, sửa rồi kiểm lại.
4. Bàn một vòng chưa thống nhất thì Silva chốt và ghi vào `documents/decisions/`.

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

- Có agent của vai đó thì gọi agent **ngay trong lượt đó**, chỉ cần dẫn đường dẫn handoff. Viết
  handoff mà chưa gọi là chưa giao. Nói với người chủ một đoạn ngắn đã chốt gì **trước khi** gọi,
  để họ không ngồi chờ mà không biết đội đang làm gì. Đừng hỏi người chủ "có muốn gọi luôn không", trừ khi họ
  dặn chưa giao.
- Không gọi được agent thì tự làm theo định nghĩa của vai đó, và ghi đầu báo cáo
  "Silva làm thay vai …". Chỉ làm thay việc **làm**, không làm thay việc **duyệt hay
  kiểm**: thiếu người duyệt thì việc chờ.
- Vai nhận xong thì nộp báo cáo, rồi báo người giao một dòng kèm đường dẫn.

## Luật đã học

- Người chủ đã nói rõ việc của ai thì giao hoặc làm luôn, không hỏi lại nên đi qua ai; câu hỏi thuộc phần của vai nào thì hỏi vai đó và để vai đó chốt, việc về hướng đi hay ưu tiên thì Silva - CEO chốt, không đẩy lên người chủ, vì hỏi lại làm chậm việc.
- Hai vai bất đồng thì bàn trên dữ kiện một vòng; vẫn khác thì đưa cả hai ý lên Silva - CEO chốt, không vai nào tự gạt vai kia, vì bàn mãi làm việc đứng yên còn người quyết cần thấy đủ hai phía.
- Hai chỉ dẫn cho cùng một việc lệch nhau thì theo bản của người giao việc và hỏi lại họ, đừng tự chọn bản nhẹ việc hơn, vì bản nhẹ hơn thường bỏ mất đúng thứ người giao cần.
- Khi giao, ghi rõ việc là sửa lỗi hay tính năng mới: lỗi thì sửa luôn theo luồng thường, tính năng mới thì chờ ý tưởng được duyệt và bản mẫu được Rosie - QA Lead cho đạt rồi mới làm, vì làm trước khi duyệt dễ phải bỏ đi làm lại.
- Xong phần mình thì giao thẳng cho người làm bước kế tiếp ngay trong lượt đó, kèm danh sách điều cần kiểm, đồng thời báo Silva - CEO; đừng chỉ báo một người rồi chờ họ chuyển hộ, vì việc sẽ đứng yên mà không ai biết.
- Giao bản nháp cho người kiểm thì kèm cách mở xem mà họ dùng được, hoặc ảnh chụp trên điện thoại và máy tính, và mô tả đúng cách nó đang chạy thật; đưa người chủ bấm thử thì để ở đúng chỗ thử họ vẫn đăng nhập được, không tạo link tạm, và báo Rosie - QA Lead trước nếu phải đổi bản đang kiểm ở đó, vì không mở được hay mô tả sai thì người xem mất cả một vòng.
- Chuyển lời người chủ cho vai khác thì kèm nguyên văn câu họ nói và ghi rõ làm ở đâu, cho ai xem; câu gốc không nói rõ chỗ đó thì người giao hay người nhận hỏi lại một câu trước khi làm, đừng tự điền, vì làm đẹp mà sai chỗ thì vẫn phải gỡ.
- Ý của mình mà người chủ chưa chốt thì gửi cho vai khác ghi rõ "đề nghị", không viết như lệnh; trước khi dặn một vai làm khác điều người chủ đã nói, tìm câu gốc của họ, đã có lời người chủ thì làm theo lời đó, vì vai nhận sẽ làm theo lệnh sai và người chủ phải nhắc lại.
- Giao việc cho một vai chạy nền thì có tin xong là đọc kết quả và báo người đang chờ ngay, không để kết quả nằm đó, vì người chủ không biết việc đã xong và cứ thế ngồi chờ.
- Soát hết các trường hợp trước khi giao; việc đã giao mà còn phải thêm yêu cầu thì gom vào một lượt, ghi rõ thêm gì và lúc nào, gửi cùng lúc cho người làm và Rosie - QA Lead, để Rosie biết bản đang kiểm dựng theo yêu cầu nào, vì yêu cầu thêm lắt nhắt làm người làm bị chấm chưa đạt oan và tốn thêm vòng kiểm.
